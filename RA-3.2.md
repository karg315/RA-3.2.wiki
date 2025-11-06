# Actividad de Refuerzo 3.2
## Proyecto: 2-Layer Controller Design and Implementation and IoT Ecosystem Integration
**Códigos, pruebas y demostración en hardware real del diseño**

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
Este proyecto implementa una simulación de un sistema de control combinacional para el monitoreo de niveles de tanques de líquidos químicos.  
La solución se desarrolló en tres etapas principales:
1. **Simulación** mediante un HMI en **CODESYS**.  
2. **Validación** en hardware real usando **OpenPLC** y un **Arduino UNO**.  
3. **Documentación y demostración** a través de esta Wiki y un video final.

---

## Objetivos del Proyecto
- Diseñar un HMI interactivo que represente el estado de tres tanques químicos.  
- Implementar un control lógico que encienda indicadores de nivel (luces LED) según las señales de los sensores (señales provenientes de un DIP-Switch).  
- Validar el sistema en hardware real, garantizando que la simulación y el montaje físico funcionen de manera equivalente.  
- Proporcionar una documentación completa y un video demostrativo del proyecto.

---

## Arquitectura de la Solución
El sistema se basa en:
- CODESYS para el diseño del HMI y la lógica combinacional.  
- OpenPLC como entorno de ejecución en tiempo real.  
- Arduino UNO como controlador físico de entradas y salidas del sistema.  

**Entradas:**  
- Sensores de nivel simulados mediante un DIP-switch.  

**Salidas:**  
- Indicadores luminosos (LEDs) que representan los estados de los tanques.  

---

## Task 0 – Diseño del sistema
### Descripción
De acuerdo con los recursos disponibles (y los no disponibles) se diseño el siguiente sistema para cumplir con los requerimientos de la actividad de refuerzo:
- 1. Un sensor LM35 captura la señal de temperatura.  
- 2. La señal del LM35 la recibe un microcontrolador periférico Arduino Nano, donde cada segundo interpreta el valor de mV recibido desde el sensor en un dato numérico que representa la temperatura en °C.
- 3. Desde el Arduino Nano se manda por I2C a un Arduino Uno R3 que actúa como el microcontrolador controlador, desde donde se envía la señal recibida a 3 dispositivos distintos, el primero es una pantalla OLED de 0.96" donde se mostrará el valor de la temperatura en tiempo real (actualización de 1 seg) y el estado del sistema, con dos posibles estados, normal y en alerta por alta temperatura (> 30°C). El segundo dispositivo es un led, que al igual que la pantalla, muestra el estado de alerta del sistema por alta temperatura encendiéndose en caso tal. Por último, el tercer dispositivo es un computador, al cual se llega desde comunicación Serial por medio de un cable USB, y desde donde se corre un script de Python que muestra por consola cada segundo la temperatura recibida y si hay alerta o no, y cada 15 segundos se mandan a ThingSpeak estos dos parámetros.
- 4. En ThingSpeak se crea un canal con dos campos para poder recibir el valor de la temperatura y si existe actualmente un estado de alerta en el sistema.

### Pasos Realizados
1. Introducir 1 a 1 los casos requeridos en la simulación en la página para obtener los circuitos.  
2. Verificar los resultados.  
3. Tener listo los resultados para pasarlos a Ladder para utilizarlo en CODESYS y OpenPLC.

<p align="center"> 
<img width="341" height="483" alt="Imagen 1. Circuito y tabla de verdad de H2 (El tanque se encuentra en un nivel de llenado adecuado)." src="https://github.com/user-attachments/assets/69ef4682-5bf9-41e0-a72d-7bdad70a7535" />
</p>
<p align="center">  
<em>Imagen 1. Circuito y tabla de verdad de H2 (El tanque se encuentra en un nivel de llenado adecuado).</em>
</p>  

<p align="center"> 
<img width="328" height="476" alt="Imagen 2. Circuito y tabla de verdad de H2 (El tanque se encuentra en un nivel de llenado bajo)." src="https://github.com/user-attachments/assets/403bed73-614e-4469-afc4-6c0bd57e79f9" />
<p align="center">  
<em>Imagen 2. Circuito y tabla de verdad de H2 (El tanque se encuentra en un nivel de llenado bajo).</em>
</p>  

<p align="center"> 
<img width="317" height="469" alt="Imagen 3. Circuito y tabla de verdad de H3 (El tanque se encuentra en un nivel de llenado muy alto)." src="https://github.com/user-attachments/assets/f7a19f33-8c8c-40fd-86eb-c816b48a4bac" />
<p align="center">  
<em>Imagen 3. Circuito y tabla de verdad de H3 (El tanque se encuentra en un nivel de llenado muy alto).</em>
</p>  

<p align="center"> 
<img width="320" height="467" alt="Imagen 4. Circuito y tabla de verdad de H4 (El tanque se encuentra en un nivel de llenado completamente vacío)." src="https://github.com/user-attachments/assets/f496385e-37d8-45b8-8d29-7d6da5703d6e" />
<p align="center">  
<em>Imagen 4. Circuito y tabla de verdad de H4 (El tanque se encuentra en un nivel de llenado completamente vacío).</em>
</p>  

<p align="center"> 
<img width="475" height="615" alt="Imagen 5. Circuito y tabla de verdad de H5 (El tanque se encuentra en un nivel de error)." src="https://github.com/user-attachments/assets/47a9ed59-4a5f-4568-836d-6d193a585160" />
<p align="center">  
<em>Imagen 5. Circuito y tabla de verdad de H5 (El tanque se encuentra en un nivel de error).</em>
</p>  

---

## Task 1 – HMI en CODESYS
### Descripción
Se diseñó un **Human-Machine Interface (HMI)** en CODESYS para simular el proceso de monitoreo.  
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
- Explicación de la lógica combinacional.  
- Diagramas Ladder del programa en CODESYS y OpenPLC.  
- Esquemas de cableado del montaje físico.  
- Fotografías y capturas de pantalla del HMI y de las pruebas.

---

## Task 4 – Video Demostrativo
Se elaboró un video de 10 minutos mostrando:
- La simulación en CODESYS y su HMI.  
- El funcionamiento de la lógica Ladder.  
- La prueba en hardware real con OpenPLC y Arduino.  

> Enlace: [Video Explicativo](https://youtu.be/DqOBbfIZxhE)

---

## Materiales de Hardware
| Elemento | Cantidad |
|----------|----------|
| Arduino UNO R3 | 1 |
| Protoboard | 1 |
| DIP-switch de 4 posiciones | 1 |
| Resistencias 10 kΩ (pull-down) | 3 |
| LEDs (rojo/armarillo/verde) | 5 |
| Resistencias 220-330 Ω | 5 |
| Jumpers macho-macho | Varios |
| Cable USB | 1 |

---

## Conclusiones y Aprendizajes
- La integración de CODESYS con OpenPLC permite desarrollar y validar proyectos de automatización industrial de bajo costo.  
- La documentación en formato Wiki facilita la reproducibilidad del proyecto.  
- Se comprobó la importancia de una correcta asignación de pines y resistencias para evitar falsas lecturas.
- Verificar con calma los mensajes de error al intentar compilar el código, a veces solo es necesario descargar una librería y copiarla a la ruta en la que OpenPLC intenta compilar el código.
- Es un martirio tener el trabajo dividido en dos computadores por que cada programa tiene su forma de guardar los archivos, y rutas diferentes, por eso, al final solo se utilizó el portátil para poder compilar el código en Arduino y el de escritorio para todo lo demás.

---

## Referencias
- [Direccionamiento Físico de OpenPLC](https://autonomylogic.com/docs/2-4-physical-addressing/)
- [Esquemas y tablas de verdad de 32x8.com](http://www.32x8.com/index.html)
---
