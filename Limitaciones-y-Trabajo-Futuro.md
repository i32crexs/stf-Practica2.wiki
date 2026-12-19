# Limitaciones y trabajo futuro

[[← Inicio|Home]]

## Conclusiones

Se ha diseñado e implementado un sistema que cumple el objetivo planteado: **registra cambios y los envía por Wi-Fi; ante una caída guarda el log en la flash; y al restablecerse el enlace lo vuelca completo, en orden y sin duplicados, sin interrumpir el muestreo**.

Se han aplicado técnicas de la asignatura (detección por tiempos de espera, redundancia temporal y de información, redundancia modular triple, degradación controlada y recuperación con puntos de control) y se ha reutilizado la infraestructura de la práctica 1 (`system.h`, tareas, buffers y termistor).

Las pruebas en el PC con el mismo núcleo que ejecuta el ESP32 muestran el comportamiento previsto ante corte de enlace, enlace mudo, trama corrupta, ACK perdido, reinicio y corte de alimentación a mitad de escritura. La prueba en la placa real lo confirma con el hardware: el ESP32 guarda en su flash mientras no hay enlace y, al restablecerse, entrega todo en orden y sin duplicados (71 eventos, 23 recuperados de la flash, sin errores de CRC ni huecos por pérdida).

## Limitaciones conocidas

1. **Duración de la prueba real.** Se hizo con un único ESP32 y durante unos minutos: no se ha probado un funcionamiento prolongado ni el llenado completo de la flash en la placa (esto último sí se prueba en el PC).
2. **Sin cifrado ni autenticación.** La transferencia sobre TCP en claro es suficiente para el alcance académico, pero en un entorno real convendría TLS.
3. **Tiempos sin medición sistemática.** Los tiempos son estimaciones de diseño; en la placa solo se han observado, no medido de forma sistemática.
4. **Un único dispositivo en el panel.** El receptor admite varios dispositivos, pero el panel muestra el primero.
5. **Sin hora absoluta en el ESP32.** El dispositivo no tiene reloj de pared; la hora real de cada evento la estima el receptor a partir del `uptime` del `HELLO`. Si el receptor no conoce el reloj de un arranque anterior (por ejemplo, porque se reinició), los datos de ese arranque se dibujan agrupados.

## Trabajo futuro

- **Sincronizar el reloj con SNTP** para tener hora absoluta en el ESP32.
- **Comprimir lotes** en la fase `SYNC` para vaciar la flash más rápido.
- **Cifrar con TLS** la comunicación.
- **Medir latencias y consumo** de forma sistemática.
- **Registrar también las tres lecturas crudas del TMR** en el log, para poder reconstruir el diagnóstico.
- **Soportar varios dispositivos** en el panel.

## Referencias

- Documentación de ESP-IDF: API de particiones (`esp_partition`), NVS, Wi-Fi (`esp_wifi`), sockets lwIP y FreeRTOS.
- Material de la asignatura Sistemas Tolerantes a Fallos: temas de redundancia de la información, redes y software tolerantes a fallos.
- IEEE 802.3, CRC-32 (el mismo polinomio que `zlib`).
- Código de la práctica 1 y `system.h`: Dr. Fernando León, Universidad de Córdoba (GPL v3).

## Autores

Francisco Jesús Gálvez Ruz ([Fran1102](https://github.com/Fran1102)) · Sergio Cruz Exposito ([i32crexs](https://github.com/i32crexs)) · Manuel Paniagua Toro ([MaDuck27](https://github.com/MaDuck27))

---
Anterior: [[Pruebas y resultados|Pruebas-y-Resultados]] · [[Volver al inicio|Home]]
