# Protocolo y APIs

[[← Inicio|Home]]

## Protocolo de comunicación

El ESP32 actúa como **cliente TCP** y el PC como **servidor** (puerto 5000). Las tramas son de texto, una por línea, y terminan en un CRC-32 en hexadecimal calculado sobre todo el texto anterior al asterisco:

```
<TIPO>,<campo1>,<campo2>,...*<CRC32 en 8 dígitos hex>\n

LOG,41,3,125040,2,1,2531,0*8A1F03C2
```

| Sentido | Trama | Significado |
|---|---|---|
| ESP32 → PC | `HELLO,<id>,<boot>,<uptime_ms>,<next_seq>,<pendientes>` | Saludo al conectar |
| ESP32 → PC | `LOG,<seq>,<boot>,<ts_ms>,<tipo>,<src>,<valor>,<aux>` | Un evento |
| ESP32 → PC | `PING,<uptime_ms>` | Mantener vivo el enlace si no hay tráfico |
| PC → ESP32 | `READY,<última_seq_almacenada>` | Respuesta a `HELLO` |
| PC → ESP32 | `ACK,<seq>` | Confirmación acumulativa |
| PC → ESP32 | `NAK,<seq>` | CRC erróneo: reenviar la ventana |
| PC → ESP32 | `PONG,<uptime_ms>` | Respuesta a `PING` |

![Secuencia del protocolo](https://raw.githubusercontent.com/i32crexs/stf-Practica2/main/docs/fuente/img/diag_secuencia.png)

### Entrega fiable y deduplicación

Se usa una **ventana deslizante de 8 registros**: se pueden enviar hasta 8 sin confirmar. Cada registro lleva un número de secuencia global estrictamente creciente que no se reutiliza nunca. El receptor confirma cada registro con su `ACK`, **también cuando es un duplicado**. Así, si un ACK se pierde en un corte, el reenvío es inocuo: el receptor lo descarta por número de secuencia. El resultado es entrega *al menos una vez* con efecto de *exactamente una*.

En `READY` el receptor informa de la última secuencia que tiene. El ESP32 no recorta su flash por ese dato (por prudencia), pero si el receptor va por delante —por ejemplo, tras borrar la NVS al reflashear— **avanza su numeración** para que los nuevos eventos no se descarten como duplicados.

### Detección de fallos del enlace

| Parámetro | Valor | Misión |
|---|---|---|
| Tiempo de `connect()` | 3 s | Evitar esperas indefinidas |
| Espera de `READY` | 2 s | Detectar un receptor que acepta pero no responde |
| Espera de ACK (`FWD_ACK_TIMEOUT_MS`) | 3 s | Detectar un enlace roto con datos en vuelo |
| `PING` si no hay tráfico (`FWD_PING_MS`) | 5 s | Latido cuando el sensor no genera cambios |
| Silencio máximo (`FWD_DEAD_MS`) | 9 s | Detectar un enlace *half-open* sin datos en vuelo |
| Reintento de conexión | 1, 2, 4, 8 s (tope 8 s) | Espera exponencial para no saturar |
| Ventana (`FWD_WINDOW`) | 8 registros | Registros en vuelo sin confirmar |
| Punto de control (`FWD_COMMIT_EVERY`) | 64 | El ACK se guarda en NVS cada N confirmaciones |

Además se activa el keep-alive de TCP del sistema operativo (5 s de inactividad, 2 s entre sondas, 3 sondas) como segunda red de seguridad, y se consulta directamente si el Wi-Fi sigue asociado, lo que permite declarar la caída de inmediato cuando se apaga el router.

### Hora real de los eventos

El ESP32 no tiene reloj de pared. Cada registro lleva el instante de generación en milisegundos desde el arranque, y en el `HELLO` el ESP32 envía su `uptime`. El receptor calcula el desfase de cada arranque:

```
hora real del evento = (hora de recepción del HELLO − uptime del HELLO) + ts_ms del evento
```

Así, los datos que llegan tarde desde la flash aparecen con su hora **original** y no con la de llegada.

## APIs en C

Las funciones públicas están declaradas y documentadas en `include/`.

### Log en flash (`flashlog.h`)

| Función | Qué hace |
|---|---|
| `flashlog_init(fl, hal)` | Abre el log: escanea el anillo, descarta registros corruptos y recupera cabeza, cursor, secuencia y pendientes |
| `flashlog_alloc_seq(fl)` | Entrega el siguiente número de secuencia (reservado por bloques en NVS) |
| `flashlog_append(fl, rec)` | Añade un registro calculando su CRC y verificando la escritura |
| `flashlog_peek_after(fl, seq, out)` | Devuelve, sin consumirlo, el primer registro pendiente con secuencia mayor que `seq` |
| `flashlog_ack(fl, seq)` | Confirma todos los registros hasta `seq` (ACK acumulativo) |
| `flashlog_commit(fl)` | Guarda en NVS el último ACK y la reserva de secuencias |
| `flashlog_bump_seq(fl, min)` | Adelanta la numeración si el receptor va por delante |
| `flashlog_take_dropped(fl)` | Devuelve y pone a cero los registros perdidos por sobrescritura |

La capa de hardware se inyecta con `flash_hal_t` (`read`, `write`, `erase`, `meta_load`, `meta_store`): en el ESP32 la implementa `flash_hal_esp_open()` y en el PC `hal_file_make()`.

### Motor *store and forward* (`fwd.h`)

| Función | Qué hace |
|---|---|
| `fwd_init(f, log, io)` | Prepara el motor con el log y las funciones de entrada y salida (`fwd_io_t`: enviar, recibir línea, reloj, dormir, aviso de cambio de modo) |
| `fwd_push(f, tipo, src, valor, aux)` | Genera un evento con la marca de tiempo actual y lo encamina según el modo |
| `fwd_push_ts(f, ts, ...)` | Igual, con marca de tiempo propia |
| `fwd_link_up(f, ultima_seq_receptor)` | El enlace y el handshake están listos: pasa a `SYNC` u `ONLINE` |
| `fwd_link_down(f)` | El enlace ha caído: vuelca la ventana a la flash y pasa a `OFFLINE` |
| `fwd_poll(f)` | Debe llamarse cada 20–50 ms: procesa ACK, NAK y PONG, vigila los tiempos y vacía la flash en `SYNC` |

### Protocolo y otros módulos

- `protocol.h`: `proto_encode_log()`, `proto_encode_hello()`, `proto_encode_u32()` (ACK, NAK, PING, PONG, READY) y `proto_parse()`, que valida el CRC y devuelve 0, −1 (formato) o −2 (CRC).
- `crc32.h`: `crc32_calc()`.
- `sensor_model.h`: `chg_update()`, `sim_temp_centi()`, `sim_lsb_from_centi()` y `median3_u16()`.
- `link.h`: `link_*` para el socket TCP no bloqueante.
- `wifi.h`: `wifi_up()`, `wifi_stations()` y `wifi_rssi()`.
- `therm.h`: `therm_config()`, `therm_read_t()` y `therm_read_lsb()`.

## Receptor: fichero CSV y API HTTP

El receptor (`tools/Receiver.java`) guarda cada evento en `tools/logs/<dispositivo>.csv`:

`seq, boot, ts_ms, type, src, value, aux, wall, recv_wall, delay_s, recovered`

`wall` es la hora real estimada, `recv_wall` la hora de llegada, `delay_s` la diferencia y `recovered` vale 1 si el evento salió de la flash del ESP32 (llegó con más de 3 s de retraso o de un arranque cuyo reloj ya no se conoce).

Sirve el panel y una pequeña API en el puerto 8080:

| Ruta | Respuesta |
|---|---|
| `GET /` | Página del panel |
| `GET /api/state` | Estado completo en JSON: dispositivos, últimos 600 eventos, huecos de numeración, contadores y eventos de enlace |
| `GET /api/cut?s=N` | Corta el enlace `N` segundos (por defecto 20): cierra la conexión y rechaza reconexiones |
| `GET /api/mute?s=N` | El receptor deja de contestar `N` segundos (por defecto 15): enlace semiabierto |
| `GET /api/heal` | Retira los fallos inyectados |

Opciones de arranque: `--port 5000`, `--http 8080`, `--dir <carpeta de logs>` y `--no-color`.

---
Anterior: [[Almacenamiento en flash|Almacenamiento-en-Flash]] · Siguiente: [[Montaje y puesta en marcha|Montaje-y-Puesta-en-Marcha]]
