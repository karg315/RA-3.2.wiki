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
- [Task 1 – Códigos de los microcontroladores](#task-1--códigos-de-los-microcontroladores)
- [Task 2 – Configuración de la cuenta de ThingSpeak](#task-2--configuración-de-la-cuenta-de-thingspeak)
- [Task 3 – Pruebas](#task-3--pruebas)
- [Task 4 – Video Demostrativo](#task-4--video-demostrativo)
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
<img width="100%" height="auto" alt="diagrama actividades" src="https://github.com/user-attachments/assets/e902fc1d-a264-49d6-a978-b2897fc5d07e" />

---

## Task 1 – Códigos de los microcontroladores
### Descripción
Se diseñaron 3 códigos para los 3 dispositivos requeridos en el sistema, uno para Arduino Uno, uno para Arduino Nano y otro para Python.  
El HMI incluye:
- Representación gráfica de una simplificación del sistema de un tanque.  
- Indicadores visuales para cada nivel posible en el que pueden estar los líquidos químicos.  
- Botones de prueba para activar y desactivar las señales de nivel.

### Pasos Realizados 
1. Creación de la interfaz en CODESYS con variables de entrada y salida.  
2. Implementación de la lógica combinacional en lenguaje Ladder para controlar los indicadores.

<p align="center">
<img width="1286" height="419" alt="Imagen 6. Diagrama Ladder implementado en CODESYS." src="https://github.com/user-attachments/assets/e5f7e030-67a9-488b-bc77-06693ce66446" />  
</p>
<p align="center">  
<em>Imagen 6. Diagrama Ladder implementado en CODESYS.</em>
</p>  

<p align="center">
  <img width="880" height="440" alt="Imagen 7. HMI implementado en CODESYS." src="https://github.com/user-attachments/assets/62a97e31-d13d-4aea-9486-80920684d7be" />
</p>
<p align="center">
  <em>Imagen 7. HMI implementado en CODESYS.</em>
</p>

---

## Task 2 – Validación con OpenPLC y Hardware Real
### Descripción
Una vez completada la simulación, se procedió a validar el sistema en hardware físico.

### Configuración
- OpenPLC ejecutándose en PC.  
- Arduino UNO configurado como dispositivo esclavo.  
- Mapeo de entradas y salidas acorde a la cantidad real de señales.

### Hardware Utilizado
| Componente | Función |
|------------|---------|
| Arduino UNO R3 | Controlador principal. |
| DIP-switch | Simulación de sensores de nivel. |
| LEDs + resistencias | Indicadores de nivel en las salidas. |
| Protoboard y jumpers | Conexiones eléctricas. |

### Procedimiento
1. Configuración del esquema en OpenPLC para generar el programa que convierte diagrama Ladder en código ejecutable en Arduino.  
2. Carga del firmware en el Arduino.  
3. Pruebas de activación y desactivación de DIP-switches verificando el encendido de los LEDs.  

<p align="center">
<img width="698" height="202" alt="Imagen 8. Esquema Ladder implementado en OpenPLC." src="https://github.com/user-attachments/assets/b649f00c-754b-428a-b17c-96ad0b0b704a" />  
</p>
<p align="center">
  <em>Imagen 8. Esquema Ladder implementado en OpenPLC.</em>
</p>

<p align="center">
<img width="792" height="212" alt="Imagen 9. Variables implementadas en OpenPLC." src="https://github.com/user-attachments/assets/3aefb763-2464-4cd2-85cc-daecb13ddd24" />  
</p>
<p align="center">
  <em>Imagen 9. Variables implementadas en OpenPLC.</em>
</p>

<p align="center">
<img width="738" height="335" alt="Imagen 10. Esquema del cableado a realizarse en físico. (Esquema realizado en Tinkercad)." src="https://github.com/user-attachments/assets/bce15d4d-2704-4887-b358-4f29dfeea06a" />
</p>
<p align="center">
  <em>Imagen 10. Esquema del cableado a realizarse en físico. (Esquema realizado en Tinkercad).</em>
</p>

<p align="center">
<img width="1920" max-width="100%" height="auto" alt="Imagen 11. Vista #1 del circuito con Arduino Uno R3." src="https://github.com/user-attachments/assets/ec0d1d92-b62c-43b2-aca1-2e478f812da3" />  
</p>
<p align="center">
  <em>Imagen 11. Vista #1 del circuito con Arduino Uno R3.</em>
</p>

<p align="center">
<img width="1920" max-width="100%" height="auto" alt="Imagen 12. Vista #2 del circuito con Arduino Uno R3." src="https://github.com/user-attachments/assets/4aa3c3b5-eeb9-400b-b716-6773c2e8f874" />  
</p>
<p align="center">
  <em>Imagen 12. Vista #2 del circuito con Arduino Uno R3.</em>
</p>


---

## Task 3 – Documentación en Wiki
Toda la información técnica se presenta en este repositorio de GitHub en formato **Markdown**, incluyendo:
- Detalle de la arquitectura del sistema.  
- Códigos de Arduino Uno, Arduino Nano y Python.  
- Fotografías y capturas de pantalla.

---

## Task 4 – Video Demostrativo
Se elaboró un video de 5 minutos mostrando:
- Los diferentes elementos de hardware que componen el sistema.  
- El funcionamiento en caso de presentarse alta temperatura (> 30°C).  
- La trasmisión de datos en tiempo real al dashboard de ThingSpeak.  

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
| Resistencia 220\(\Omega \) | 1 |
| Jumpers macho-macho | Varios |
| Jumpers macho-hembra | 3 |
| Cable USB | 1 |
| Computador con Python | 1 |

---

## Conclusiones y Aprendizajes
- La integración de CODESYS con OpenPLC permite desarrollar y validar proyectos de automatización industrial de bajo costo.  
- La documentación en formato Wiki facilita la reproducibilidad del proyecto.  
- Se comprobó la importancia de una correcta asignación de pines y resistencias para evitar falsas lecturas.
- Verificar con calma los mensajes de error al intentar compilar el código, a veces solo es necesario descargar una librería y copiarla a la ruta en la que OpenPLC intenta compilar el código.
- Es un martirio tener el trabajo dividido en dos computadores por que cada programa tiene su forma de guardar los archivos, y rutas diferentes, por eso, al final solo se utilizó el portátil para poder compilar el código en Arduino y el de escritorio para todo lo demás.

---

## Referencias
- [Direccionamiento Físico de Arduino Uno R3](https://mischianti.org/arduino-uno-rev-3-high-resolution-pinout-datasheet-and-specs/)
- [Direccionamiento Físico de Arduino Nano](https://mischianti.org/arduino-nano-high-resolution-pinout-datasheet-and-specs/)
---
