# Arquitectura y evolución

[[← Inicio|Home]]

El firmware se organiza con las mismas piezas de la práctica 1: una máquina de estados en `app_main` y tareas de FreeRTOS creadas con `system_task_start_in_core`. El flujo de datos es: **sensor → votador → monitor** (que detecta los cambios) **→ comunicaciones** (que los envía o los guarda en la flash) y, de vuelta, el estado del enlace hacia el monitor.

![Arquitectura general](https://raw.githubusercontent.com/i32crexs/stf-Practica2/main/docs/fuente/img/diag_arquitectura.png)

## Tareas de FreeRTOS

| Tarea | Núcleo | Prioridad | Pila | Función |
|---|---|---|---|---|
| `TASK_SENSOR` | 0 | 0 | 4096 B | Lee los tres termistores (o los simula) una vez por segundo |
| `TASK_VOTADOR` | 0 | 0 | 4096 B | Voto mayoritario con máscara, valor central y diagnóstico (OK, aviso o crítico) |
| `TASK_WIFI` | 0 | 0 | 4096 B | Levanta el punto de acceso o la estación y mantiene el indicador de enlace |
| `TASK_MONITOR` | 1 | 0 | 4096 B | Detecta cambios en la temperatura votada y en la salud del TMR, genera los eventos del log, imprime un resumen cada 2 s y gobierna el LED |
| `TASK_COMMS` | 1 | 1 | 6144 B | Supervisa el enlace, gestiona la flash y ejecuta el motor de reenvío |

El muestreo (`TASK_SENSOR`) y las comunicaciones (`TASK_COMMS`) son **independientes y están en núcleos distintos**: un corte del enlace no interrumpe la medición.

## Comunicación entre tareas

Se usan cuatro `RingBuffer` de 2048 B en modo `NOSPLIT`:

| Buffer | Sentido | Mensaje |
|---|---|---|
| `rbuf_votador` | Sensor → Votador | `votador_msg_t`: tres lecturas crudas del ADC |
| `rbuf_monitor` | Votador → Monitor | `monitor_msg_t`: valor votado, sensor discrepante y salud |
| `rbuf_events` | Monitor → Comunicaciones | `event_msg_t`: evento a registrar (unos 100 de capacidad) |
| `rbuf_status` | Comunicaciones → Monitor | `status_msg_t`: modo del enlace, pendientes y estadísticas |

Ninguna tarea productora se bloquea: si un buffer estuviera lleno, el dato se descarta y se cuenta.

## Núcleo portable y capa de hardware

Para probar la lógica sin la placa, el código se separó en un **núcleo portable**, que no depende de ESP-IDF y se compila con `gcc` en el PC, y una capa fina dependiente del hardware. Las dependencias de hardware se inyectan mediante dos interfaces: `flash_hal_t` (flash y metadatos) y `fwd_io_t` (red y reloj). Así el simulador del PC y el ESP32 ejecutan **exactamente el mismo código**.

| Módulo | Tipo | Responsabilidad |
|---|---|---|
| `crc32.c` | Portable | CRC-32 IEEE (idéntico a `zlib.crc32` y `java.util.zip.CRC32`) |
| `flashlog.c` | Portable | Log circular en flash con CRC por registro, recuperación y metadatos |
| `protocol.c` | Portable | Codificación y decodificación de tramas con CRC |
| `fwd.c` | Portable | Motor de almacenar y reenviar: modos, ventana, ACK y temporizadores |
| `sensor_model.c` | Portable | Detector de cambios, temperatura simulada y mediana de tres |
| `flash_hal_esp.c` | ESP32 | Acceso a la flash con `esp_partition` y a los metadatos con NVS |
| `wifi.c` | ESP32 | Punto de acceso `ESPEPE` o estación, e indicador `wifi_up()` |
| `link.c` | ESP32 | Sockets TCP no bloqueantes con keep-alive |
| `therm.c` | ESP32 | Lectura de los termistores sobre el ADC1 |
| `task_*.c`, `main.c` | ESP32 | Máquina de estados y tareas de FreeRTOS |
| `tools/Receiver.java` | PC | Receptor TCP y panel web |
| `host/` | PC | Pruebas unitarias, simulador del dispositivo y escenarios |

## Evolución respecto a la práctica 1

| Módulo | En la práctica 1 | En la práctica 2 |
|---|---|---|
| `task_sensor.c` | Lectura de tres termistores | Pines en `config.h` y modo simulado (`SENSOR_SIMULATED`) para probar sin sensores |
| `task_votador.c` | Voto con máscara y diagnóstico cada N periodos | Ya no cambia el estado del sistema salvo en el caso crítico (pasa a `ERROR`); envía además el valor central y la salud del TMR |
| `wifi.c` | Punto de acceso `ESPEPE` | Se conserva y se añade el modo estación y el indicador de enlace `wifi_up()` |
| `task_monitor.c` | Conversión a °C y mensajes por consola | Detector de cambios que alimenta el log, estado del enlace y LED |
| `flashlog`, `fwd`, `protocol`, `crc32`, `link`, `flash_hal_esp`, `task_comms` | No existían | Núcleo de almacenar y reenviar, probado en el PC |
| `tools/Receiver.java`, `host/` | No existían | Receptor con panel, simulador del dispositivo y pruebas |

`system.h` y `system.c` son del Dr. Fernando León (UCO) y se usan sin modificar.

Para conservar un único flujo de estados se decidió que la máquina de `system.h` describa el **enlace con el receptor** (`INIT`, `OFFLINE`, `SYNC`, `ONLINE` y `ERROR`). La salud de los sensores no es un estado del sistema, sino un dato que el votador envía al monitor, que lo registra como evento (`FALLO`). Del TMR de la práctica 1 se mantiene el criterio completo: un sensor discrepante es un aviso que el valor central enmascara, y la discrepancia entre los tres es crítica y lleva a `ERROR`.

## Estructura del repositorio

![Estructura del repositorio](https://raw.githubusercontent.com/i32crexs/stf-Practica2/main/docs/fuente/img/cap_estructura.png)

| Ruta | Contenido |
|---|---|
| `src/`, `include/` | Firmware ESP-IDF (C). `config.h` agrupa estados, pines, Wi-Fi y mensajes |
| `partitions.csv`, `sdkconfig.esp32dev` | Tabla de particiones con `logstore` (256 KiB) y flash de 4 MB |
| `tools/` | Receptor Java y panel web |
| `host/` | Pruebas unitarias, simulador y escenarios de demostración |
| `docs/` | Memoria, documentación técnica, tutorial, evidencias y fuentes |

---
Siguiente: [[Máquina de estados y tolerancia a fallos|Maquina-de-Estados-y-Tolerancia-a-Fallos]]
