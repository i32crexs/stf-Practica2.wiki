# Demo y resolución de problemas

[[← Inicio|Home]]

## Cómo leer el panel

El panel web (<http://localhost:8080>) se actualiza solo y tiene cuatro zonas:

| Zona | Qué muestra |
|---|---|
| Tarjetas superiores | Eventos recibidos, **recuperados de la flash**, duplicados descartados, huecos por pérdida y último dato |
| Gráfica | Temperatura por **hora real del evento**. Verde: llegó en directo. Magenta: recuperado de la flash del ESP32. Banda roja: periodo sin enlace |
| Últimos eventos | Número de secuencia, hora del evento, tipo (`TEMP`, `STATE`, `BOOT`, `FALLO`), detalle, retraso y llegada |
| Inyección de fallos | Botones para provocar fallos del enlace durante las demostraciones |

![Panel del receptor](https://raw.githubusercontent.com/i32crexs/stf-Practica2/main/docs/fuente/img/real_3_primer_corte.png)

## Demostración guiada: provocar un fallo

Con el dispositivo en `ONLINE`:

1. **Cortar el enlace.** Pulsa *Cortar enlace 20 s* (o *60 s*). El receptor cierra la conexión y rechaza las reconexiones, como si se hubiera caído el router. En el monitor serie el ESP32 pasa a `OFFLINE` y muestra `GUARDADO EN FLASH` en cada cambio; sigue midiendo sin perder nada. El LED parpadea despacio.
2. **Esperar.** Mientras dure el corte, los eventos se acumulan en la flash y en el panel aparece la banda roja de «sin enlace».
3. **Recuperación.** Al terminar el corte el ESP32 reconecta, envía `HELLO` y recibe `READY`; pasa a `SYNC` y **vuelca la flash en orden**; cuando está vacía, vuelve a `ONLINE`. Los datos del periodo sin enlace aparecen en magenta (*recuperado de la flash*) con **su hora original**, no con la de llegada.

### Otras pruebas

| Prueba | Cómo | Qué debe ocurrir |
|---|---|---|
| **Silencio** (enlace semiabierto) | Botón *Silenciar 15 s* | La conexión sigue abierta pero el receptor no contesta; el ESP32 lo detecta por el tiempo de espera del ACK (3 s) y pasa a `OFFLINE` |
| **Retirar fallos** | Botón *Retirar fallos* | Termina el corte o el silencio antes de tiempo |
| **Reinicio del ESP32** | Botón `EN` de la placa o desconectar la alimentación | El log persistente conserva lo pendiente: el panel muestra un nuevo evento `BOOT` y la numeración continúa sin huecos por pérdida |
| **Fallo de un sensor** | Calentar un termistor con la mano (o usar el entorno `esp32dev_sim_fault`) | El votador enmascara el sensor discrepante y se registra un evento `FALLO` |
| **Corte de alimentación en el simulador** | `sim_device.exe --crash-after 15` y relanzar | Se recuperan los registros de la flash y se entregan al receptor |

### Resultado esperado

Tras varios cortes y un reinicio, el panel debe mostrar **cero errores de CRC, cero duplicados y cero huecos por pérdida**. Los saltos «por reinicio» son normales: tras arrancar, el ESP32 continúa desde el final del bloque de números reservado y el receptor los distingue de una pérdida real por el campo `boot`.

![Estado final tras la prueba en la placa real](https://raw.githubusercontent.com/i32crexs/stf-Practica2/main/docs/fuente/img/real_6_final.png)

## Resolución de problemas

| Síntoma | Causa probable y solución |
|---|---|
| El ESP32 se une al Wi-Fi pero se queda en `OFFLINE` | El cortafuegos del PC bloquea el puerto TCP 5000 (y el 8080 del panel): crea una regla de entrada que lo permita. Fue la incidencia real de la puesta en marcha |
| El PC no obtiene IP en la red `ESPEPE` | Se asigna por DHCP; si no, configura a mano `192.168.4.2`, máscara `255.255.255.0`, puerta de enlace `192.168.4.1` |
| El PC tiene Wi-Fi pero el ESP32 no conecta | El PC debe estar unido a `ESPEPE`, no a otra red (por ejemplo, la de la universidad) |
| `localhost:8080` no carga | Ejecuta `java tools/Receiver.java` desde la raíz del repositorio y comprueba que el JDK es 11 o superior |
| La placa se reinicia o falla al leer los sensores | Usa pines del **ADC1** para los termistores: el ADC2 entra en conflicto con el Wi-Fi |
| Los eventos del receptor tras reflashear se descartan como duplicados | Se borró la NVS del ESP32 y su numeración empezó de nuevo. El ESP32 lo corrige solo al recibir `READY`: avanza su numeración más allá de la del receptor |
| Se quiere usar un router en vez de la red `ESPEPE` | Entorno `esp32dev_sta_sim`: copia `include/secrets.example.h` a `include/secrets.h` y rellena la red y la IP del PC |

---
Anterior: [[Montaje y puesta en marcha|Montaje-y-Puesta-en-Marcha]] · Siguiente: [[Pruebas y resultados|Pruebas-y-Resultados]]
