# Montaje y puesta en marcha

[[← Inicio|Home]]

## Requisitos

| Elemento | Para qué | Obligatorio |
|---|---|---|
| PC con **JDK 11 o superior** | Ejecutar el receptor y el panel (`java tools/Receiver.java`, sin compilar) | Sí |
| Navegador | Ver el panel en `http://localhost:8080` | Sí |
| **PlatformIO** (`platform = espressif32@6.10.0`, `framework = espidf`) | Compilar y cargar el firmware en el ESP32 | Solo con placa |
| Placa **ESP32 DevKit** (`esp32dev`) con 4 MB de flash, 3 termistores NTC de 10 kΩ y 3 resistencias de 10 kΩ | El montaje real | Solo con placa |
| **gcc** (MinGW en Windows) | Pruebas unitarias y simulador del dispositivo | Solo sin placa |

## Montaje del circuito

Cada termistor se alimenta desde un pin de la placa y se lee en un pin del **ADC1**. Una resistencia fija de 10 kΩ lo conecta a masa y forma el divisor de tensión:

```
GPIO de alimentación ──► NTC 10 kΩ ──┬──► GPIO de lectura (ADC1)
                                     │
                                  10 kΩ
                                     │
                                    GND
```

| Sensor | Alimentación | Lectura (ADC1) |
|---|---|---|
| 1 | `GPIO15` | `GPIO35` |
| 2 | `GPIO14` | `GPIO34` |
| 3 | `GPIO19` | `GPIO32` |

> **Importante:** los pines de lectura deben ser del **ADC1** (`GPIO32` a `GPIO39`). El ADC2 (por ejemplo `GPIO25` y `GPIO26`) lo comparte el controlador Wi-Fi y sus lecturas fallan con la red activa. Los pines se cambian en `include/config.h`. El sensor se alimenta solo durante la lectura para reducir el autocalentamiento.

<p align="center">
  <img src="https://raw.githubusercontent.com/i32crexs/stf-Practica2/main/docs/fuente/img/montaje_lateral.jpg" alt="Vista lateral del montaje" width="48%">
  <img src="https://raw.githubusercontent.com/i32crexs/stf-Practica2/main/docs/fuente/img/montaje_superior.jpg" alt="Vista superior del montaje" width="48%">
</p>

El LED de estado es el azul de la placa (`GPIO2`): fijo en `ONLINE`, parpadeo rápido en `SYNC`, lento en `OFFLINE` y doble destello en `ERROR`.

## Entornos de PlatformIO

| Entorno | Sensores | Wi-Fi |
|---|---|---|
| `esp32dev` | 3 termistores reales | Punto de acceso `ESPEPE` |
| `esp32dev_sim` | Simulados | Punto de acceso `ESPEPE` |
| `esp32dev_sim_fault` | Simulados; el sensor 3 se desvía a ratos (aviso del TMR) | Punto de acceso `ESPEPE` |
| `esp32dev_sta_sim` | Simulados | Estación: copiar `include/secrets.example.h` a `include/secrets.h` |

Los entornos `sim` no necesitan termistores conectados.

## Puesta en marcha con la placa

1. **Cargar el firmware** con la placa conectada por USB, desde la raíz del repositorio:

   ```
   pio run -e esp32dev -t upload
   pio device monitor
   ```

2. **Unir el PC a la red Wi-Fi `ESPEPE`**, que crea el propio ESP32 (clave `ESPESPESP`, definida en `WIFI_AP_PASS` de `config.h`). El receptor suele quedar en `192.168.4.2`; si el PC no obtiene IP por DHCP, configúrala a mano con máscara `255.255.255.0` y puerta de enlace `192.168.4.1`.

3. **Permitir los puertos TCP 5000 y 8080** en el cortafuegos de Windows. Sin esto el ESP32 se une al Wi-Fi pero se queda en `OFFLINE`.

4. **Arrancar el receptor** desde la raíz del repositorio:

   ```
   java tools/Receiver.java
   ```

   Muestra la IP del equipo y el panel queda en <http://localhost:8080>. En pocos segundos aparece el dispositivo `esp32-stf` conectado.

![Panel con el ESP32 real conectado](https://raw.githubusercontent.com/i32crexs/stf-Practica2/main/docs/fuente/img/real_1_conectado.png)

### Modo estación (con un router)

Con el entorno `esp32dev_sta_sim` el ESP32 se une a un router en lugar de crear su propia red. Copia `include/secrets.example.h` a `include/secrets.h` (no se sube a git), rellena el SSID, la clave y `SERVER_IP` (la IP del PC, que muestra el receptor al arrancar).

## Sin hardware: simulador en el PC

El simulador ejecuta **el mismo núcleo** que el firmware (`flashlog.c`, `fwd.c`, `protocol.c`…) y se conecta por TCP real al receptor. La flash se emula con un fichero.

```
# Terminal 1: receptor
java tools/Receiver.java

# Terminal 2: compilar y ejecutar el simulador (Windows con gcc)
host\build.bat sim
host\sim_device.exe --flash host\flash_sim.bin --reset-flash
```

| Opción del simulador | Efecto |
|---|---|
| `--period 500` | Milisegundos entre muestras |
| `--duration 60` | Segundos hasta terminar |
| `--crash-after 15` | Simula un **corte de alimentación** tras 15 eventos; al relanzar sin `--reset-flash` recupera el log desde el fichero |
| `--host`, `--port` | Dirección del receptor (por defecto `127.0.0.1:5000`) |

Los dos escenarios de demostración completos (A y B) se lanzan con `bash host/run_demo.sh` y generan las evidencias de `docs/evidence/`.

---
Anterior: [[Protocolo y APIs|Protocolo-y-APIs]] · Siguiente: [[Demo y resolución de problemas|Demo-y-Resolucion-de-Problemas]]
