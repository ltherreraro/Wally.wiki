# Wally
## Integrantes
* Lisseth Tatiana Herrera
* Maicol Fontecha 
* Brayan David Quintero
* Juan Camilo Sierra 
## Descripción breve del proyecto
### Brochure
![](https://github.com/ltherreraro/Wally/blob/main/Brochure%20Wally_page-0001%20(1).jpg)
### Wally
Recolector de basura espacios cerrados usando esp32
Es un dispositivo robótico con capacidad de navegación por espacios abiertos y cerrados, reconocimiento y transmisión de imagen y video, con la finalidad de ver e identificar objetos del entorno y disponer de ellos (levantarlos, recogerlos y llevarlos a un sitio específico). Inicialmente pensado para labores de aseo, puede ser fácilmente utilizado en otros entornos que por sus condiciones representen un riesgo para la vida humana y animal (recintos con riesgos biológicos, edificios al borde del colapso, entre otros), que se puede validar a través de una aplicación

###ALCANCE
Durante la primera iteración, estamos trabajando para que Wally pueda recorrer un espacio cerrado relativamente pequeño (por ejemplo, un salón) evitando obstáculos y la identificación de objetos a través de la cámara de manera limitada.

### DIAGRAMA CAJA NEGRA
El módulo ESP32-CAM  será el modulo principal tiene algunas características técnicas como son:

- Conectividad: WiFi 802.11b/g/n + Bluetooth 4.2 con BLE. Soporta carga de imagen por Wifi.
- Conexiones: UART, SPI, I2C, y PWM. Tiene 9 pines GPIO.
- Frecuencia de reloj: hasta 160Mhz.
- Potencia de cómputo del microcontrolador: hasta 600 DMIPS.
- Memoria: 520KB de SRAM +  4MB de PSRAM + SD slot para tarjetas
- Extras: tiene múltiples modos de reposo, firmware actualizable por OTA, y LED para uso de memoria flash built-in.
- Cámara: soporta cámaras OV2640 que pueden venir en el pack o comprarse independientemente. Este tipo de cámaras tienen:
- 2 MP en su sensor
- Tamaño de arreglo UXGA de 1622×1200 px
- Formato de salida YUV422, YUV420, RGB565, RGB555 y compresión de datos de 8-bit.
- Puede transferir imagen entre 15 y 60 FPS.

Adicionalmente se usara un modulo secundario ESP8266 para el control de los motores y **modulo ultrasonido**, el sistema en general tiene diferentes módulos como:
* Modulo de alimentación: Consta de la batería y el sistema de regulación
* Modulo de movimiento: Inicialmente se plantea que se requiere un puente H de dos canales y dos motores.
* Modulo de movimiento detección: Consta de un servomotor de 360 grados para rotar la cámara 360
* Modulo de movimiento recolección: Inicialmente se plantea como dos servomotores
* Modulo de detección: Consta de una cámara para reconocer basura y ultrasonido para detectar obstáculos también la cercanía de los objetos
* Modulo de Indicadores y botones: Consta de leds para notificar al usuario conexión con el servidor, encendido, falla y botones de encendido también de reset.
 Modulo SD: Que se encargara de guardar las imágenes para ser enviadas en caso de perdida de conexión.

A continuación se muestra un diagrama general

![](https://github.com/ltherreraro/Wally/blob/main/Imagenes/Diagrama%20RP2040%20embebidos-Page-1.jpg)

![](https://github.com/ltherreraro/Wally/blob/main/Imagenes/diag2.PNG))

### REQUERIMENTOS FUNCIONALES
Recepción y transmisión de imágenes, streaming video, detección de imágenes vía imagen y sensor ultrasonido, capacidad de navegación, recolección del objeto, conectividad inalámbrica (Wi-Fi, Bluetooth).
###REQUERIMENTOS NO FUNCIONALES
Estabilidad, fiabilidad, precisión el el reconocimiento y recolección de objeto, facilidad de uso.
### 
| Equipo | Corriente (in)| Voltaje (in)  |
| ------------- | ------------- |------------  |
| ESP32CAM | 500mA  |  3.3V -5V |
| NODEMCU  | 300mA  |  3,3V - 5V |
| SERVOR  | 400mA  |   5V |
| MOTOR  | 400mA  | 6V-9V |
| ULTRASONIO  | 15mA  |  5V  |
| L9110(PUENTE H)  | 0.5mA  | 2.5V-12V |
| MORSUN  | 800mA  |4.5v-36v  |

MORSUN: Salida 2000mA a 5V o 3,3V

La documentación de funciones se encuentra en https://ltherreraro.github.io/Wally/