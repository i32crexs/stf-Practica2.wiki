# Máquina de estados y tolerancia a fallos

[[← Inicio|Home]]

## Máquina de estados

El estado del sistema describe el **enlace con el receptor**. Está implementada con el marco de `system.h` y los estados se cambian de forma segura desde las tareas con `SWITCH_ST_FROM_TASK()`.

![Máquina de estados](https://raw.githubusercontent.com/i32crexs/stf-Practica2/main/docs/fuente/img/diag_estados.png)

| Estado | Comportamiento de los eventos | Modo del motor | LED azul (`GPIO2`) |
|---|---|---|---|
| `INIT` | Arranque: NVS, Wi-Fi y tareas. `COMMS` abre el log en flash y pasa a `OFFLINE` | — | Apagado |
| `OFFLINE` | Sin enlace: cada evento se guarda en la flash. Se intenta conectar con espera exponencial (1 → 8 s) | `FWD_OFFLINE` | Parpadeo lento (1 Hz) |
| `SYNC` | Enlace recuperado: se vuelca la flash al receptor en orden. Los eventos nuevos se siguen guardando en la flash para no desordenar | `FWD_SYNC` | Parpadeo rápido (~5 Hz) |
| `ONLINE` | Enlace correcto y sin atrasos: cada evento se envía directamente y espera su ACK | `FWD_ONLINE` | Fijo |
| `ERROR` | Flash inutilizable o discrepancia crítica entre los tres sensores: se detienen las tareas y se reinicia a los 10 s | — | Doble destello |

### Transiciones

| Transición | Condición |
|---|---|
| `INIT → OFFLINE` | El log en flash se abre correctamente |
| `OFFLINE → SYNC` | Wi-Fi y TCP conectados, handshake `HELLO` / `READY` completado y registros pendientes en la flash. Si no hay pendientes se pasa directamente a `ONLINE` |
| `SYNC → ONLINE` | Flash vaciada y todo confirmado |
| `ONLINE / SYNC → OFFLINE` | Enlace perdido: error de envío o recepción, ACK sin llegar en 3 s, silencio de 9 s o Wi-Fi caído. Lo enviado y no confirmado vuelve a la flash |
| `cualquiera → ERROR` | 3 fallos de escritura seguidos en la flash, o discrepancia crítica entre los tres sensores |
| `ERROR → INIT` | `esp_restart()` a los 10 s |

### Decisiones de diseño

- **En `ONLINE` no se escribe en la flash**, lo que evita desgaste innecesario. Si el enlace cae, los registros enviados y todavía sin confirmar (la ventana) se vuelcan entonces a la flash, de modo que no se pierde ninguno.
- **En `SYNC` los eventos nuevos van a la flash** y no directamente a la red: así el receptor recibe siempre los registros en orden de secuencia. Solo cuando la flash queda vacía y todo está confirmado se pasa a `ONLINE`.
- Cada cambio de estado queda anotado como un registro del log (tipo `STATE`), de modo que el receptor puede reconstruir el historial de desconexiones del dispositivo.

## Tolerancia a fallos

Para cada fallo previsible se decide cómo se **detecta** y cómo se **recupera o enmascara**. Se emplean técnicas vistas en la asignatura:

- **Redundancia modular triple (TMR)** en los sensores, con voto mayoritario y diagnóstico.
- **Redundancia temporal**: reintentos y retransmisión.
- **Redundancia de información**: CRC-32 en tramas y registros.
- **Redundancia de almacenamiento**: la flash actúa como réplica temporal de los datos aún no entregados.
- **Degradación controlada**: el modo `OFFLINE` mantiene el servicio sin enlace.
- **Recuperación con puntos de control**: el último ACK se persiste en NVS.

### Matriz de fallos

| Fallo | Detección | Recuperación |
|---|---|---|
| Wi-Fi caído o router apagado | Evento `STA_DISCONNECTED` y errores de socket | Pasa a `OFFLINE`; los eventos van a la flash; el Wi-Fi se reasocia solo cada segundo |
| Receptor caído o inaccesible | `connect()` rechazado o tiempo agotado (3 s); sin `READY` en 2 s | Reintentos con espera exponencial 1, 2, 4 y 8 s |
| Enlace *half-open* (conectado pero mudo) | ACK que no llega en 3 s; sin recibir nada en 9 s (`PING`/`PONG`); keep-alive TCP | Se declara caído; la ventana sin confirmar se vuelca a la flash |
| Trama dañada | CRC-32 en cada trama | El receptor responde `NAK` y el ESP32 reenvía la ventana |
| ACK perdido o reenvío | Número de secuencia por registro | El receptor deduplica y vuelve a confirmar (entrega *al menos una vez*, efecto de *exactamente una*) |
| Corte de alimentación escribiendo en flash | CRC por registro al arrancar | El registro a medias se descarta y se salta ese hueco |
| Reinicio del ESP32 con datos pendientes | Escaneo de la flash y metadatos en NVS | Se recuperan los pendientes y la numeración continúa sin repetir números |
| Flash llena | La cabeza del anillo alcanza el sector más antiguo | Se sobrescribe lo más antiguo, se cuentan los perdidos y se anotan con un registro `OVERFLOW` |
| Fallo de escritura en flash | Verificación leyendo de vuelta cada registro | Se reintenta en otro hueco; tres fallos seguidos llevan a `ERROR` y reinicio controlado |
| Tarea bloqueada | Watchdog por software en el sensor (periodo + 20 %) y parada controlada con `system_task_stop` | Aviso y, en `ERROR`, parada ordenada de las tareas |
| Un termistor defectuoso | Votador TMR con máscara: un sensor discrepa de los otros dos | El valor central de los tres enmascara el fallo; se registra un evento `FALLO` con el sensor afectado |
| Los tres termistores discrepan | Votador TMR: ningún par coincide | Estado `ERROR`: parada ordenada de las tareas y reinicio |

---
Anterior: [[Arquitectura y evolución|Arquitectura-y-Evolucion]] · Siguiente: [[Almacenamiento en flash|Almacenamiento-en-Flash]]
