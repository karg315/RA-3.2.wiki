# Actividad de Refuerzo 3.2
## Proyecto: 2-Layer Controller Design and Implementation and IoT Ecosystem Integration
**Códigos, pruebas y demostración en hardware real del diseño**
### Kevin Rodriguez

---

## Índice
- [Descripción General](#descripción-general)
- [Objetivos del Proyecto](#objetivos-del-proyecto)
- [Arquitectura de la Solución](#arquitectura-de-la-solución)
- [Task 0 – Diseño del sistema](#task-0--diseño-del-sistema)
- [Task 1 – Códigos y conexiones de los microcontroladores](#task-1--códigos-y-conexiones-de-los-microcontroladores)
- [Task 2 – Configuración de la cuenta de ThingSpeak](#task-2--configuración-de-la-cuenta-de-thingspeak)
- [Task 3 – Pruebas](#task-3--pruebas)
- [Task 4 - Documentación en wiki](#task-4--documentación-en-wiki)
- [Task 5 – Video Demostrativo](#task-5--video-demostrativo)
- [Materiales de Hardware](#materiales-de-hardware)
- [Conclusiones y Aprendizajes](#conclusiones-y-aprendizajes)
- [Referencias](#referencias)

---

## Descripción General
Este proyecto implementa un sistema distribuido de monitoreo de temperatura utilizando una arquitectura maestro–esclavo basada en microcontroladores Arduino y comunicación I2C.
El Arduino Nano funciona como nodo periférico (esclavo), encargado de adquirir continuamente datos de temperatura mediante un sensor LM35, procesarlos y enviarlos periódicamente al Arduino Uno, que actúa como controlador maestro.

El controlador central (Arduino Uno) recibe los datos del sensor a través del protocolo I2C, además, los muestra en una pantalla OLED 0.96" y activa un LED de alerta cuando la temperatura supera los 30 °C.
Por último, la información recolectada se transmite mediante un programa en Python a la plataforma ThingSpeak, donde los datos se almacenan y visualizan en tiempo real a través de un dashboard que incluye:

- Temperatura actual.
- Indicador de alerta por alta temperatura.
- Gráfica histórica de las variables.

---

## Objetivos del Proyecto
### Objetivo general

Diseñar e implementar un sistema de monitoreo de temperatura distribuido con comunicación I2C entre microcontroladores Arduino y transmisión de datos a la nube mediante Python y ThingSpeak.

### Objetivos específicos

- Configurar la comunicación I2C entre un Arduino Uno (maestro) y un Arduino Nano (esclavo).
- Programar el Arduino Nano para la lectura periódica de temperatura usando el sensor LM35.
- Implementar en el Arduino Uno la recepción de datos, visualización en una pantalla OLED y activación de una alarma LED por una medida de temperatura alta(> 30 °C).
- Desarrollar un script en Python para leer los datos del puerto serial y transmitirlos a la plataforma ThingSpeak.
- Diseñar un dashboard en ThingSpeak que muestre la temperatura actual, alertas y una gráfica histórica de datos.
- Validar el funcionamiento integral del sistema, asegurando una comunicación confiable entre los módulos físicos y el servicio en la nube.

---

## Arquitectura de la Solución
La arquitectura del sistema se basa en tres niveles (si se cuenta como capa adicional el programa de Python + la plataforma de ThingSpeak) y que representan las capas clásicas de un sistema IoT:  
1. Capa 1: Sensor y nodo periférico (Nodo Esclavo – Arduino Nano)
- Componente principal: Arduino Nano
- Sensor: LM35 (sensor analógico de temperatura).  

Funciones:
* Leer la señal analógica del LM35 cada segundo.  
* Convertir la lectura ADC en grados Celsius.  
* Enviar el dato al maestro a través de I2C.  

2. Capa 2: Procesamiento y control local (Nodo Maestro – Arduino Uno)
* Componente principal: Arduino Uno
* Periféricos conectados:
* * Pantalla OLED 0.96” (I2C, dirección 0x3C) para mostrar la temperatura.
* * LED indicador en pin digital 7 para señal de alerta.  

Funciones:
* Solicitar al esclavo el dato de temperatura mediante Wire.requestFrom().
* Mostrar la lectura en pantalla.
* Activar el LED si la temperatura supera los 30 °C.
* Enviar el valor al computador vía Serial para su publicación.  

3. Capa 3: Conectividad y nube (Python + ThingSpeak)
* Entorno: PC con script en Python.  

Funciones:
* Leer las líneas del puerto serial del Arduino Uno.
* Procesar y extraer el valor numérico de temperatura.
* Cada 15 s, enviar los datos a ThingSpeak usando una solicitud HTTP GET.  

Campos en ThingSpeak:
- field1: temperatura
- field2: alerta (1 si T > 30 °C, 0 en caso contrario)  

Dentro de ThingSpeak:
- Visualización en tiempo real del valor actual.
- Registro histórico y gráfico de la variable.
- Alertas configurables según el umbral establecido.


---

## Task 0 – Diseño del sistema
### Descripción
De acuerdo con los recursos disponibles (y los no disponibles) se diseño el siguiente sistema para cumplir con los requerimientos de la actividad de refuerzo:
- 1. Un sensor LM35 captura la señal de temperatura.  
- 2. La señal del LM35 la recibe un microcontrolador periférico Arduino Nano, donde cada segundo interpreta el valor de mV recibido desde el sensor en un dato numérico que representa la temperatura en °C.
- 3. Desde el Arduino Nano se manda por I2C a un Arduino Uno R3 que actúa como el microcontrolador controlador, desde donde se envía la señal recibida a 3 dispositivos distintos, el primero es una pantalla OLED de 0.96" donde se mostrará el valor de la temperatura en tiempo real (actualización de 1 seg) y el estado del sistema, con dos posibles estados, normal y en alerta por alta temperatura (> 30°C). El segundo dispositivo es un led, que al igual que la pantalla, muestra el estado de alerta del sistema por alta temperatura encendiéndose en caso tal. Por último, el tercer dispositivo es un computador, al cual se llega desde comunicación Serial por medio de un cable USB, y desde donde se corre un script de Python que muestra por consola cada segundo la temperatura recibida y si hay alerta o no, y cada 15 segundos se mandan a ThingSpeak estos dos parámetros.
- 4. En ThingSpeak se crea un canal con dos campos para poder recibir el valor de la temperatura y si existe actualmente un estado de alerta en el sistema.

A continuación se presenta el diagrama de actividades del sistema:
<p align="center">
<img width="100%" height="auto" alt="diagrama actividades" src="https://github.com/user-attachments/assets/e902fc1d-a264-49d6-a978-b2897fc5d07e" />
</p>
<p align="center">  
<em>Imagen 1. Diagrama de actividades del sistema.</em>
</p>  

### Se recomienda dar click derecho sobre la imagen, abrirla en una nueva pestaña y hacer zoom.

---

## Task 1 – Códigos y conexiones de los microcontroladores
### Descripción
Se diseñaron 3 códigos para los 3 dispositivos requeridos en el sistema, uno para Arduino Uno, uno para Arduino Nano y otro para Python. 
#### Códigos documentados exhaustivamente con ayuda de IA 
 
### -Arduino Nano:  
```
#include <Wire.h>

#define SLAVE_ADDR 0x08  // Dirección I2C del esclavo (configurable)
#define SENSOR_PIN A0    // Pin analógico para el sensor LM35

float temperature = 0;  // Variable global para almacenar la temperatura (°C)

void setup() {
  Wire.begin(SLAVE_ADDR);       // Inicializar I2C como esclavo con dirección 0x08
  Wire.onRequest(sendTemperature);  // Registrar callback para envíos solicitados
}

void loop() {
  int sensorValue = analogRead(SENSOR_PIN);  // Leer valor ADC (0-1023)
  
  // Cálculo de temperatura para LM35: 10mV/°C, referencia 5V, ADC 10 bits
  // Fórmula: (ADC * Vref * 1000 / 1024) / 10 = (ADC * 5.0 * 100.0) / 1024.0
  temperature = (sensorValue * 5.0 * 100.0) / 1024.0;
  
  delay(1000);  // Esperar 1 segundo para muestreo periódico
}

void sendTemperature() {
  char buffer[8];  // Buffer para string de 8 bytes (suficiente para "XXX.X\0")
  dtostrf(temperature, 5, 1, buffer);  // Convertir float a string: 5 chars total, 1 decimal
  Wire.write(buffer);  // Enviar buffer via I2C al maestro
}
```
Conexión de pines del Arduino Nano:  

| Pin | Conexión | Descripción |
|-----|----------|-------------|
| A0 | Entrada del LM35 | Lectura analógica de voltaje de temperatura (10 mV/°C). |
| A4 (SDA) | Bus I2C (SDA -> A4 maestro) | Línea de datos I2C. |
| A5 (SCL) | Bus I2C (SCL -> A5 maestro) | Línea de reloj I2C. |
| 5V | Alimentación VCC | Fuente de 5V regulada. |
| GND | GND LM35 y bus I2C | Tierra común. |

### -Arduino Uno R3:
```
#include <Wire.h>                    // Librería para comunicación I2C
#include <Adafruit_GFX.h>            // Librería gráfica para OLED (base)
#include <Adafruit_SSD1306.h>        // Librería específica para SSD1306 OLED

#define SLAVE_ADDR 0x08                 // Dirección I2C del esclavo (Nano)
#define LED_PIN 7                       // Pin digital para LED actuador

#define SCREEN_WIDTH 128                // Ancho de pantalla OLED (píxeles)
#define SCREEN_HEIGHT 64                // Alto de pantalla OLED (píxeles)
#define OLED_ADDR 0x3C                  // Dirección I2C del OLED

// Inicializar objeto display con I2C (Wire), sin pin de reset (-1)
Adafruit_SSD1306 display(SCREEN_WIDTH, SCREEN_HEIGHT, &Wire, -1);

float temperature = 0.0;             // Variable global para temperatura (°C)

void setup() {
  Serial.begin(9600);                // Inicializar comunicación serial a 9600 baud
  Wire.begin();                      // Inicializar I2C como maestro

  pinMode(LED_PIN, OUTPUT);          // Configurar pin LED como salida
  digitalWrite(LED_PIN, LOW);        // Apagar LED inicialmente

  // Inicializar OLED; si falla, imprimir error y detener
  if (!display.begin(SSD1306_SWITCHCAPVCC, OLED_ADDR)) {
    Serial.println(F("Fallo al inicializar OLED"));
    for (;;);                       // Bucle infinito en caso de error
  }

  display.clearDisplay();            // Limpiar buffer de display
  display.setTextSize(1);            // Tamaño de texto pequeño
  display.setTextColor(SSD1306_WHITE); // Color blanco
  display.setCursor(0, 0);           // Cursor en esquina superior izquierda
  display.println("Iniciando sistema..."); // Mensaje de inicio
  display.display();                 // Actualizar pantalla
  delay(1500);                       // Esperar 1.5s para visualización
}

void loop() {
  Wire.requestFrom(SLAVE_ADDR, 8);   // Solicitar 8 bytes del esclavo I2C
  String tempStr = "";               // String temporal para recibir datos
  while (Wire.available()) {         // Leer todos los bytes disponibles
    tempStr += (char)Wire.read();    // Concatenar chars recibidos
  }

  temperature = tempStr.toFloat();   // Convertir string a float

  Serial.print("Temperatura: ");     // Imprimir vía serial para pasarela Python
  Serial.println(temperature);

  bool alerta = temperature > 30.0;  // Verificar umbral de alerta
  digitalWrite(LED_PIN, alerta ? HIGH : LOW); // Encender/apagar LED

  display.clearDisplay();            // Limpiar buffer para nueva actualización

  display.setTextSize(2);            // Tamaño grande para temperatura
  display.setTextColor(SSD1306_WHITE);
  display.setCursor(0, 0);           // Cursor arriba
  display.print(temperature, 1);     // Mostrar temp con 1 decimal
  display.println(" C");             // Unidad °C

  display.setTextSize(1);            // Tamaño pequeño para estado
  display.setCursor(0, 32);          // Cursor en línea media
  if (alerta) {
    display.println("ALERTA: Alta Temperatura!"); // Mensaje de alerta
  } else {
    display.println("Estado: Normal"); // Mensaje normal
  }

  display.setCursor(0, 48);          // Cursor abajo
  display.println("Transmision OK"); // Estado de transmisión

  display.display();                 // Actualizar pantalla OLED

  delay(1000);                       // Esperar 1 segundo para ciclo
}
```
Conexión de pines:
| Pin | Conexión | Descripción |
|-----|----------|-------------|
| A4 (SDA) | Bus I2C (SDA al Nano y OLED) | Línea de datos I2C. |
| A5 (SCL) | Bus I2C (SCL al Nano y OLED) | Línea de reloj I2C. |
| Pin 7 (D7) | Ánodo LED vía resistencia 220Ω | Salida digital para actuador LED. |
| USB Serial | Al PC (para Python) | Comunicación serial a 9600 baudios. |
| 5V | Alimentación VCC | Fuente regulada de 5V. |
| GND | GND bus I2C | Tierra común. |

### -Python
```
import serial                          # Librería para comunicación serial
import time                            # Librería para delays y timestamps
import requests                        # Librería para peticiones HTTP

PORT = "COM3"                          # Puerto serial (ajusta según tu setup)
BAUD = 9600                            # Baud rate (coincide con Serial.begin en Arduino)
CHANNEL_ID = "----------"              # ID del canal ThingSpeak (reemplaza)
API_KEY = "----------------"           # Write API Key de ThingSpeak (reemplaza)

# Inicializar conexión serial con timeout de 2s
ser = serial.Serial(PORT, BAUD, timeout=2)
time.sleep(2)                          # Esperar estabilización de conexión

print("Iniciando...\n")

last_send_time = time.time()           # Timestamp de último envío a ThingSpeak

while True:                            # Bucle principal infinito
    line = ser.readline().decode(errors='ignore').strip()  # Leer línea del serial, ignorar errores de decodificación
    if line.startswith("Temperatura:"):    # Filtrar solo líneas relevantes del Arduino
        try:
            temp = float(line.split(":")[1].strip())  # Extraer y convertir valor de temperatura a float
            print(f"Temperatura leída: {temp}°C")     # Mostrar en consola cada ~1s para validación

            current_time = time.time()               # Obtener tiempo actual
            if current_time - last_send_time >= 15:  # Verificar si han pasado 15s
                alerta = 1 if temp > 30 else 0       # Calcular alerta binaria (>30°C = 1)

                # Construir URL para actualización en ThingSpeak
                url = f"https://api.thingspeak.com/update?api_key={API_KEY}&field1={temp}&field2={alerta}"
                r = requests.get(url)                # Enviar petición GET

                if r.status_code == 200:             # Verificar respuesta exitosa
                    print(f"Dato enviado correctamente a ThingSpeak ({temp} °C, alerta={alerta})\n")
                else:
                    print("Error al enviar los datos.\n")

                last_send_time = current_time        # Actualizar timestamp de envío

        except Exception as e:                   # Manejo genérico de errores (ej. parsing fallido)
            print("Error al procesar:", e)
    
    time.sleep(1)                            # Pausa de 1s para sincronizar con Arduino y evitar saturación CPU
```

Conexión del programa Python:  
| Parámetro | Valor | Descripción |
|-----------|-------|-------------|
| PORT | "COM3" | Puerto serial del Arduino Uno |
| BAUD | 9600 | Velocidad serial |
| CHANNEL_ID | "----------" | ID del canal ThingSpeak |
| API_KEY | "----------------" | Write API Key de ThingSpeak |

---

## Task 2 – Configuración de la cuenta de ThingSpeak

### Descripción
Dentro de la plataforma de ThingSpeak se procede a crear un nuevo canal, el cual va a contar con dos campos, el primero va a ser para la temperatura en grados Celsius y el segundo campo es para la alerta, la cual va a ser 1 si está activada o 0 en caso de que no sea así.  

<p align="center">
<img width="100%" height="auto" alt="nombre canal" src="https://github.com/user-attachments/assets/ceaa317d-3756-498b-bebf-2024909500b7" />
</p>
<p align="center">  
<em>Imagen 2. Nombre e ID del canal creado.</em>
</p>  

<p align="center">
<img width="100%" height="auto" alt="campos canal" src="https://github.com/user-attachments/assets/7c48f143-52e0-42ef-8e24-774c4bc64c89" />
</p>
<p align="center">  
<em>Imagen 3. Campos que están presentes en el canal.</em>
</p>  

---

## Task 3 – Pruebas
Al conectar todo junto se prueba que funcione el sistema bajo condiciones normales y que se esté enviando la señal por I2C y por Serial.

### Bajo condiciones normales:

<p align="center"> 
<img width="100%" height="auto" alt="sistema" src="https://github.com/user-attachments/assets/8db0a49e-f9b8-4587-8a97-04e2569b5af8" />
</p>
<p align="center">  
<em>Imagen 4. Imagen del sistema bajo condiciones normales.</em>
</p>  

<p align="center">
<img width="100%" height="auto" alt="sistema desde atras" src="https://github.com/user-attachments/assets/de7553b4-e8dc-46fc-84c4-1553bc4d05ce" />
</p>
<p align="center">  
<em>Imagen 5. Imagen posterior del sistema.</em>
</p>  

<p align="center">
<img width="100%" height="auto" alt="impresiones consola" src="https://github.com/user-attachments/assets/e80fe2aa-d611-450d-97d6-8ab34c34ce9a" />
</p>
<p align="center">  
<em>Imagen 6. Impresiones en consola sobre la temperatura y cuando se envía la información a ThingSpeak.</em>
</p>  

<p align="center">
<img width="1182" height="381" alt="graficas" src="https://github.com/user-attachments/assets/1bf59aad-8898-4cc1-bac5-4a67c8fd07a4" />
</p>
<p align="center">  
<em>Imagen 7. Gráficas en ThingSpeak con los datos recibidos.</em>
</p>  

Como podemos observar, el sistema tiene un comportamiento deseado, donde se recibe correctamente la información tanto en el display I2C como en la consola Serial, además de mandar los datos cada 15seg a ThingSpeak.

### Bajo condiciones de alta temperatura (las 3 primeras imágenes son sacadas del vídeo):

<p align="center"> 
<img width="100%" height="auto" alt="llama" src="https://github.com/user-attachments/assets/6ffb5e59-55e9-4146-ab79-6c912695ff38" />
</p>
<p align="center">  
<em>Imagen 8. Llama debajo del sensor LM35.</em>
</p>  

<p align="center">
<img width="100%" height="auto" alt="alerta" src="https://github.com/user-attachments/assets/8049ebf2-949d-42b0-a6f5-c1cd154e59f0" />
</p>
<p align="center">  
<em>Imagen 9. Fotografía del sistema en estado de alerta, tanto el LED actuador como el display avisan del estado de alerta.</em>
</p>  

<p align="center">
<img width="100%" height="auto" alt="consola alerta" src="https://github.com/user-attachments/assets/cb086bd2-ae6e-4037-90de-951ce4b2cd6e" />
</p>
<p align="center">  
<em>Imagen 10. Consola recibiendo las señales de temperatura, donde al enviar la información a ThingSpeak avisa el estado de alerta.</em>
</p>  

<p align="center"> 
<img width="100%" height="auto" alt="graficas 2" src="https://github.com/user-attachments/assets/980b9938-be67-4204-b851-78f79f93be9b" />
</p>
<p align="center">  
<em>Imagen 11. Tablero de ThingSpeak donde se ve la variación de temperatura a lo largo del tiempo y los momentos en los que estuvo activada la alerta en el sistema.</em>
</p>  

Efectivamente bajo ambas condiciones el sistema respondió de manera adecuada, mandando las señales de alerta si la temperatura era muy alta, además, se presenta una comunicación sin problema alguno, tanto para I2C como para Serial y Https hacia ThingSpeak.

---

## Task 4 – Documentación en Wiki
Toda la información técnica se presenta en este repositorio de GitHub en formato **Markdown**, incluyendo:
- Detalle de la arquitectura del sistema.  
- Códigos de Arduino Uno, Arduino Nano y Python.  
- Fotografías y capturas de pantalla.

---

## Task 5 – Video Demostrativo
Se elaboró un video de 5 minutos mostrando:
- Los diferentes elementos de hardware que componen el sistema.  
- El funcionamiento en caso de presentarse alta temperatura (> 30°C).  
- La transmisión de datos en tiempo real al dashboard de ThingSpeak.  

> Enlace: [Video Explicativo](https://www.youtube.com/watch?v=X_zAAuoODGk)

---

## Materiales de Hardware
| Elemento | Cantidad |
|----------|----------|
| Arduino UNO R3 | 1 |
| Arduino Nano | 1 |
| Protoboard | 1 |
| LED Rojo | 1 |
| Sensor LM35 | 1 |
| Display 0.96" | 1 |
| Resistencia 220Ω | 1 |
| Jumpers macho-macho | Varios |
| Jumpers macho-hembra | 3 |
| Cable USB | 1 |
| Computador con Python | 1 |

---

## Conclusiones y Aprendizajes
- Se logró establecer una comunicación confiable entre dos microcontroladores mediante el protocolo I2C, permitiendo la transferencia efectiva de datos de temperatura entre el Arduino Nano y el Arduino Uno.  
- El sistema implementado demostró la capacidad de monitorear en tiempo real la temperatura y generar alertas locales mediante un LED y una pantalla OLED.  
- La integración del script en Python permitió extender la funcionalidad del sistema hacia la nube, publicando los datos en ThingSpeak para su visualización y análisis remoto.
- La documentación en formato Wiki facilita la reproducibilidad del proyecto.  
El proyecto demuestra la viabilidad de construir soluciones IoT económicas y funcionales utilizando hardware de bajo costo y herramientas de software accesibles.
- Se comprobó la importancia de una correcta asignación de pines para evitar falsas lecturas, pues en un punto del proyecto al calentar el sensor, la temperatura registrada en el sistema bajaba, por lo que se hizo cambio de sensor y se verificaron los pines asignados nuevamente.
- Hace mucho frío en Chía como para que la temperatura ambiente sea de 17-18°C según el sensor LM35 en horas de la noche.

---

## Referencias
- [Direccionamiento Físico de Arduino Uno R3](https://mischianti.org/arduino-uno-rev-3-high-resolution-pinout-datasheet-and-specs/)
- [Direccionamiento Físico de Arduino Nano](https://mischianti.org/arduino-nano-high-resolution-pinout-datasheet-and-specs/)
---
