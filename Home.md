# STF · Práctica 2 — Registro de cambios por Wi-Fi con respaldo en flash

Wiki técnica de la **Práctica 2 de Sistemas Tolerantes a Fallos** (Grado en Ingeniería Informática, Universidad de Córdoba).

Sistema embebido sobre **ESP32** (`ESP-IDF` + `PlatformIO`) que registra los cambios de un **TMR de temperatura** (tres termistores NTC y votador mayoritario) y los envía por Wi-Fi (TCP) a un receptor en el PC. Si la comunicación se corta, el ESP32 **guarda el log en su memoria flash** y, al restablecerse el enlace, **vuelca todo lo acumulado** al receptor, en orden y sin duplicados, sin interrumpir el muestreo (*store and forward*: almacenar y reenviar).

<p align="center">
  <img src="https://raw.githubusercontent.com/i32crexs/stf-Practica2/main/docs/fuente/img/montaje_superior.jpg" alt="Montaje real con el ESP32 y los tres termistores" width="46%">
  <img src="https://raw.githubusercontent.com/i32crexs/stf-Practica2/main/docs/fuente/img/real_6_final.png" alt="Panel del receptor tras la prueba en la placa real" width="50%">
</p>

## Requisitos y cómo se cumplen

| Requisito | Solución implementada | Página |
|---|---|---|
| Enviar por Wi-Fi un log de los cambios a un dispositivo | Cliente TCP del ESP32 hacia el receptor del PC, con tramas de texto protegidas con CRC-32 | [[Protocolo y APIs|Protocolo-y-APIs]] |
| Si se desconecta la comunicación, guardar la información en la flash | Log circular tolerante a fallos en la partición propia `logstore` (256 KiB) | [[Almacenamiento en flash|Almacenamiento-en-Flash]] |
| Esperar a que se restablezca la conexión | Detección de caída y reintentos con espera exponencial (1 s a 8 s) | [[Protocolo y APIs|Protocolo-y-APIs]] |
| Expulsar todo el log guardado al dispositivo | Estado `SYNC`: vaciado ordenado de la flash con confirmación (`ACK`) de cada registro | [[Máquina de estados y tolerancia a fallos|Maquina-de-Estados-y-Tolerancia-a-Fallos]] · [[Protocolo y APIs|Protocolo-y-APIs]] |
| Continuar el trabajo | Las tareas de muestreo (`TASK_SENSOR`) y de comunicaciones (`TASK_COMMS`) son independientes: el muestreo no se interrumpe | [[Arquitectura y evolución|Arquitectura-y-Evolucion]] |

## Qué se registra

Para reducir el tráfico y ampliar la autonomía durante una desconexión, no se envían muestras continuas sino **cambios** (eventos):

* Variación de al menos **0,50 °C** (`|ΔT| ≥ 0,50 °C`) en la temperatura votada por el TMR respecto al último valor notificado.
* Cambio en el diagnóstico del TMR (un sensor pasa a discrepar o se recupera).
* Cambio de estado del sistema (`OFFLINE`, `SYNC`, `ONLINE`).
* Arranque del ESP32 (`EVT_BOOT` / `BOOT`).
* Aviso de pérdida de registros por flash llena (`EVT_OVERFLOW` / `OVERFLOW`).

![Arquitectura del sistema](https://raw.githubusercontent.com/i32crexs/stf-Practica2/main/docs/fuente/img/diag_arquitectura.png)

## Mapa de la Wiki

* **Diseño e ingeniería**
  * [[Arquitectura y evolución|Arquitectura-y-Evolucion]] — núcleo portable vs. ESP-IDF, tareas FreeRTOS, `RingBuffer`, estructura del repositorio y evolución desde la Práctica 1.
  * [[Máquina de estados y tolerancia a fallos|Maquina-de-Estados-y-Tolerancia-a-Fallos]] — estados, transiciones, LED azul (`GPIO2`), decisiones de diseño y matriz completa de fallos.
  * [[Almacenamiento en flash|Almacenamiento-en-Flash]] — partición `logstore`, formato de 32 B, metadatos NVS, recuperación y desgaste.
  * [[Protocolo y APIs|Protocolo-y-APIs]] — tramas con CRC-32, temporizadores, cálculo de hora real, APIs en C, CSV y API HTTP del receptor.
* **Uso y demostración**
  * [[Montaje y puesta en marcha|Montaje-y-Puesta-en-Marcha]] — requisitos, cableado ADC1, entornos de PlatformIO, receptor Java y simulador en PC.
  * [[Demo y resolución de problemas|Demo-y-Resolucion-de-Problemas]] — lectura del panel web, pruebas con inyección de fallos y solución de incidencias.
* **Verificación**
  * [[Pruebas y resultados|Pruebas-y-Resultados]] — 56 pruebas unitarias, compilación del firmware, escenarios A/B y prueba en placa real.
  * [[Limitaciones y trabajo futuro|Limitaciones-y-Trabajo-Futuro]] — conclusiones, limitaciones conocidas, mejoras propuestas y referencias.

## Enlaces al repositorio

* [README del repositorio](https://github.com/i32crexs/stf-Practica2/blob/main/README.md)
* [Memoria completa (PDF)](https://github.com/i32crexs/stf-Practica2/blob/main/docs/Memoria%20Pr%C3%A1ctica%202%20-%20STF.pdf) · [Word (`.docx`)](https://github.com/i32crexs/stf-Practica2/blob/main/docs/Memoria%20Pr%C3%A1ctica%202%20-%20STF.docx)
* [Documentación técnica (`docs/DOCUMENTACION_TECNICA.md`)](https://github.com/i32crexs/stf-Practica2/blob/main/docs/DOCUMENTACION_TECNICA.md)
* [Tutorial de uso (`docs/TUTORIAL.md`)](https://github.com/i32crexs/stf-Practica2/blob/main/docs/TUTORIAL.md)
* [Evidencias de simulación (`docs/evidence/`)](https://github.com/i32crexs/stf-Practica2/tree/main/docs/evidence)
* [Diagramas en PNG (`docs/fuente/img/`)](https://github.com/i32crexs/stf-Practica2/tree/main/docs/fuente/img) y [fuentes SVG (`docs/fuente/diagrams/`)](https://github.com/i32crexs/stf-Practica2/tree/main/docs/fuente/diagrams)

## Autores y créditos

* **Autores:** Francisco Jesús Gálvez Ruz ([Fran1102](https://github.com/Fran1102)) · Sergio Cruz Exposito ([i32crexs](https://github.com/i32crexs)) · Manuel Paniagua Toro ([MaDuck27](https://github.com/MaDuck27))
* **Infraestructura base:** `include/system.h` y `src/system.c` (marco de tareas con máquina de estados y parada controlada) y la base de la Práctica 1 son del **Dr. Fernando León**, Universidad de Córdoba (**GPL v3**).