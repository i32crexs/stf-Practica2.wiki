# Almacenamiento en flash

[[← Inicio|Home]]

El log de cambios se guarda en una partición propia de la flash, organizada como un **anillo de registros de tamaño fijo**, con CRC por registro para sobrevivir a cortes de alimentación.

![Partición, anillo y registro](https://raw.githubusercontent.com/i32crexs/stf-Practica2/main/docs/fuente/img/diag_flash.png)

## Por qué una partición propia

Se reserva en `partitions.csv` una partición de datos `logstore` de 256 KiB (64 sectores de 4 KiB). Se prefirió el acceso directo con `esp_partition` a un sistema de ficheros por tres razones:

1. No añade dependencias externas.
2. Permite un CRC por registro con recuperación determinista tras un corte de luz.
3. El desgaste queda repartido uniformemente al escribir en anillo.

Los metadatos, que cambian poco, van en **NVS**, que ya incorpora nivelado de desgaste.

```
nvs       data  nvs      0x9000    0x6000
phy_init  data  phy      0xf000    0x1000
factory   app   factory  0x10000   0x180000
logstore  data  0x40     0x190000  0x40000    <- log circular (256 KiB)
```

## Formato del registro (`log_record_t`, 32 bytes)

| Campo | Tipo | Bytes | Contenido |
|---|---|---|---|
| `seq` | `uint32` | 4 | Número de secuencia global, estrictamente creciente (≥ 1) |
| `boot` | `uint32` | 4 | Contador de arranques en el momento del evento |
| `ts_ms` | `uint32` | 4 | Milisegundos desde el arranque (reloj monótono) |
| `type` | `uint8` | 1 | Tipo de evento |
| `src` | `uint8` | 1 | Identificador del sensor u origen |
| `value` | `int16` | 2 | Dato principal |
| `aux` | `int32` | 4 | Dato auxiliar |
| `rsv` | `uint8[8]` | 8 | Reservado (a cero) |
| `crc` | `uint32` | 4 | CRC-32 de los 28 bytes anteriores |

Caben 128 registros por sector.

### Tipos de evento

| `type` | Nombre | `value` | `aux` |
|---|---|---|---|
| 1 | `EVT_BOOT` | — | Motivo del reinicio |
| 2 | `EVT_TEMP` | Temperatura en centésimas de °C | — |
| 3 | `EVT_STATE` | Estado nuevo | Estado anterior |
| 4 | `EVT_OVERFLOW` | — | Registros perdidos por flash llena |
| 5 | `EVT_FAULT` | Sensor discrepante (0 = ninguno) | Salud del TMR (0 ok, 1 aviso, 2 crítico) |

### Metadatos persistentes (`fl_meta_t`, en NVS)

| Campo | Significado |
|---|---|
| `reserved` | Límite superior de números de secuencia ya reservados (bloques de 64) |
| `acked` | Último número confirmado por el receptor |
| `boot` | Contador de arranques |

## Funcionamiento del log circular

- **Escritura secuencial.** Al entrar en un sector se comprueba si está en blanco y, si no, se borra. Un hueco vacío son 32 bytes `0xFF`.
- **Verificación.** Cada registro se lee de vuelta tras escribirlo; si falla, el hueco se marca como malo y se reintenta en el siguiente.
- **Anillo lleno.** Se sobrescribe el sector más antiguo (política *drop-oldest*). Los registros pendientes que se pierden se cuentan y se anotan en el propio log con un registro `OVERFLOW`.
- **Arranque.** Se escanea toda la partición. Un hueco no vacío con CRC incorrecto es una escritura interrumpida y se ignora. Se recuperan la cabeza (`head`), el cursor de lectura (`rd`) y el número de pendientes.
- **Confirmación.** El ACK avanza el cursor. El último ACK se guarda en NVS cada 64 confirmaciones y al terminar la sincronización: es el punto de control.

## Numeración que nunca se repite

Los números de secuencia se reservan **por bloques de 64** en NVS (una escritura cada 64 eventos, no una por evento). Tras cualquier reinicio, la siguiente secuencia es el máximo de tres valores: la reserva, la última secuencia encontrada en flash más uno y el último ACK más uno.

Nunca se reutiliza un número, lo que permite al receptor deduplicar. Tras un reinicio aparece un **salto en la numeración** (se pierde el resto del bloque reservado): es normal y el receptor lo distingue de una pérdida real por el campo `boot`.

## Capacidad y desgaste

| Magnitud | Valor | Cálculo |
|---|---|---|
| Registros totales | 8192 | 256 KiB / 32 B |
| Registros útiles | 8064 | Se reserva un sector de trabajo (128 registros) |
| Autonomía a 1 evento/s | 2,2 h | 8064 / 3600 |
| Autonomía a 1 evento cada 3 s | 6,7 h | 8064 × 3 / 3600 |
| Ciclos de borrado por sector | 1 cada 64 sectores escritos | Escritura en anillo uniforme |
| Vida útil con 100 000 ciclos de borrado y 1 evento/s continuo | Unos 25 años | 100 000 × 8064 / (3600 × 24 × 365) |

Son estimaciones teóricas: 100 000 ciclos es un valor típico de las memorias NOR SPI. Además, en funcionamiento normal (`ONLINE`) no se escribe nada en la flash, por lo que el desgaste real es mucho menor.

---
Anterior: [[Máquina de estados y tolerancia a fallos|Maquina-de-Estados-y-Tolerancia-a-Fallos]] · Siguiente: [[Protocolo y APIs|Protocolo-y-APIs]]
