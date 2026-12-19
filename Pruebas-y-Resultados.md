# Pruebas y resultados

[[← Inicio|Home]]

La verificación se hizo en tres niveles: primero la lógica en el PC con el **mismo núcleo** que ejecuta el ESP32, después la compilación de todo el firmware y, por último, la ejecución en la **placa real**.

| Nivel | Qué se comprueba | Resultado |
|---|---|---|
| Unitario (PC) | 56 comprobaciones del núcleo, con fallos inyectados | 56 correctas, 0 fallidas |
| Compilación | 16 ficheros del firmware con la toolchain de ESP-IDF 5.5 | Sin errores |
| Integración (PC) | Escenarios A y B con el receptor Java y el simulador | Sin pérdidas ni duplicados |
| Placa real | ESP32 con tres termistores, cortes del enlace y un reinicio | 71 eventos, 0 errores de CRC, 0 duplicados, 0 huecos por pérdida |

## Pruebas unitarias del núcleo

Se ejecutan 56 comprobaciones con una flash simulada con inyección de fallos (corte de luz a mitad de escritura y bit alterado) y un enlace simulado (cae, vuelve, calla y corrompe tramas). Código en `host/test_core.c`.

| Grupo | Comprobaciones | Resultado |
|---|---|---|
| CRC-32 y protocolo | 7 | Correctas |
| `flashlog`: escritura, lectura y confirmación | 7 | Correctas |
| `flashlog`: recuperación tras reinicio y corte de luz | 11 | Correctas |
| `flashlog`: anillo lleno y contabilidad de perdidos | 4 | Correctas |
| `fwd`: caída y recuperación del enlace (error de envío, silencio, NAK) | 16 | Correctas |
| `fwd`: reinicio durante la desconexión | 4 | Correctas |
| `fwd`: ACK perdido, deduplicación y READY | 3 | Correctas |
| `fwd`, `sensor_model`: TMR simulado, valor central y detector de cambios | 4 | Correctas |
| **Total** | **56** | **56 correctas, 0 fallidas** |

Para ejecutarlas:

```
gcc -std=gnu11 -Wall -Wextra -O1 -Iinclude -Ihost -o host/test_core.exe host/test_core.c host/hal_file.c src/crc32.c src/flashlog.c src/protocol.c src/fwd.c src/sensor_model.c -lm
host/test_core.exe
```

![Pruebas unitarias](https://raw.githubusercontent.com/i32crexs/stf-Practica2/main/docs/fuente/img/cap_tests_1.png)

## Compilación del firmware

Todos los ficheros del firmware se compilan con la toolchain `xtensa-esp-elf-gcc` 14.2 y las cabeceras de ESP-IDF 5.5, con `-Wall -Wextra` (`bash host/check_firmware.sh`). Los 16 ficheros compilan **sin errores**; el único aviso es la deprecación de `ADC_ATTEN_DB_11` en `therm.c`, fichero de la práctica 1 que se mantiene sin cambios. Esta comprobación valida el uso de las APIs; después el firmware se grabó en la placa y se probó en funcionamiento.

## Escenario A: corte del enlace y enlace mudo

Se ejecuta el simulador del dispositivo (mismo núcleo, flash en fichero y TCP real) contra el receptor. Se corta el enlace 25 s desde el panel y después se silencia al receptor 12 s.

![El enlace cae y los cambios se guardan en la flash](https://raw.githubusercontent.com/i32crexs/stf-Practica2/main/docs/fuente/img/cap_A_dispositivo_corte.png)

![Panel tras la recuperación](https://raw.githubusercontent.com/i32crexs/stf-Practica2/main/docs/evidence/dash_A3_recuperado.png)

| Comprobación | Resultado |
|---|---|
| Eventos generados y recibidos | 46 de 46, sin huecos por pérdida |
| Eventos recuperados de la flash | 18, en orden y con su hora original |
| Duplicados | 0 |
| Detección del corte inyectado | Inmediata (conexión cerrada por el receptor) |
| Detección del enlace mudo | Por silencio (unos 8 s sin tráfico), según el diseño |
| Vuelta a `ONLINE` tras restablecerse | En segundos (depende de la espera de reintento, máximo 8 s) |

## Escenario B: corte de alimentación con datos en flash

Con el receptor apagado, el dispositivo acumula 16 registros en la flash y se simula un corte de alimentación. Al relanzarlo, recupera los registros de la flash y, al aparecer el receptor, los envía.

![Tras el reinicio: recupera 16 registros y la secuencia continúa en 65](https://raw.githubusercontent.com/i32crexs/stf-Practica2/main/docs/fuente/img/cap_B_dispositivo_arranque.png)

El salto de numeración (de la 16 a la 65) es el esperado por la reserva de bloques de 64, y el receptor lo clasifica como salto por reinicio, no como pérdida. Los logs completos están en [`docs/evidence`](https://github.com/i32crexs/stf-Practica2/tree/main/docs/evidence).

## Prueba en la placa real

El firmware se grabó en el ESP32 DevKit del montaje, con los tres termistores reales, y se ejecutó contra el receptor del PC, que se unió a la red `ESPEPE` creada por la propia placa.

**Incidencia durante la puesta en marcha.** Al principio el ESP32 se unía al Wi-Fi pero se quedaba en `OFFLINE`: el cortafuegos de Windows del PC receptor rechazaba las conexiones entrantes al puerto 5000. El sistema se comportó como está diseñado: siguió midiendo y guardó los cambios de los primeros arranques en la flash, sin perder nada. Al permitir el puerto, el ESP32 completó el `HELLO` / `READY`, pasó a `SYNC` y entregó todo lo acumulado.

![Eventos recibidos al establecerse el enlace](https://raw.githubusercontent.com/i32crexs/stf-Practica2/main/docs/fuente/img/real_2_tabla_eventos.png)

Los registros de los arranques 1 a 4 llegan en orden y marcados como recuperados de la flash. Después se provocaron varios cortes del enlace. En el primero, el ESP32 pasa a `OFFLINE` a las 13:46:05, guarda los cambios en la flash y, al volver el receptor, sincroniza y vuelve a `ONLINE` a las 13:46:20:

![Primer corte del enlace](https://raw.githubusercontent.com/i32crexs/stf-Practica2/main/docs/fuente/img/real_3_primer_corte.png)

![Varios cortes del enlace](https://raw.githubusercontent.com/i32crexs/stf-Practica2/main/docs/fuente/img/real_4_varios_cortes.png)

Durante un corte, los eventos generados llegan después con un retraso de entre 4,6 y 17,5 s, marcados como recuperados de la flash y con su hora original. Entre ellos están los avisos del TMR (`sensor 1 discrepante`, `sensor 2 discrepante`), que prueban que el votador trabaja con sensores reales.

![Recuperación tras un corte](https://raw.githubusercontent.com/i32crexs/stf-Practica2/main/docs/fuente/img/real_5_recuperacion.png)

Al final el ESP32 también se reinició (arranque nº 5) y la numeración continuó sin pérdidas:

![Estado final del panel](https://raw.githubusercontent.com/i32crexs/stf-Practica2/main/docs/fuente/img/real_6_final.png)

| Comprobación | Resultado observado |
|---|---|
| Conexión Wi-Fi y TCP con el receptor | Dispositivo `esp32-stf` conectado; `HELLO` / `READY` y paso `OFFLINE`, `SYNC` y `ONLINE` |
| Entrega de lo guardado antes de tener enlace | Registros de los 4 primeros arranques recibidos en orden, marcados como recuperados de la flash |
| Cortes del enlace | `OFFLINE` con guardado en flash; al volver, `SYNC` y `ONLINE` con los eventos recibidos con su hora original |
| Reinicio del ESP32 | Arranque nº 5 y numeración continuada, sin huecos por pérdida |
| Sensores reales y TMR | Temperaturas medidas y eventos `FALLO` de sensor discrepante registrados y entregados |
| Integridad al final | **71 eventos, 23 recuperados, 0 tramas con CRC erróneo, 0 duplicados, 0 huecos por pérdida** |

---
Anterior: [[Demo y resolución de problemas|Demo-y-Resolucion-de-Problemas]] · Siguiente: [[Limitaciones y trabajo futuro|Limitaciones-y-Trabajo-Futuro]]
