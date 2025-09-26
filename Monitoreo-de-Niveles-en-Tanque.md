# Proyecto de Automatización: Monitoreo de Niveles en Tanque mediante Lógica Combinacional  

## Introducción  
En la industria, es fundamental garantizar el control preciso de los niveles de los tanques de almacenamiento. Un error en la medición o interpretación de los niveles puede resultar en pérdidas de producto, riesgos de seguridad e incluso fallas en los equipos.  

Este proyecto busca implementar un sistema automatizado que permita supervisar el nivel de un tanque utilizando sensores de nivel representados mediante switches, un PLC programado en lenguaje Ladder, y una interfaz HMI desarrollada en CODESYS, validando posteriormente su funcionamiento en OPENPLC con hardware real a través de un Arduino, leds y un switch.  

El sistema está diseñado con lógica combinacional, lo que significa que las salidas, en este caso los actuadores, dependen únicamente de las combinaciones actuales de entradas, los sensores, sin memoria de estados previos.  

## Conceptos Básicos  

### HMI (Human-Machine Interface)  
El HMI es la interfaz que conecta al operador con el proceso industrial. Permite visualizar el estado del tanque a través de indicadores luminosos que representan distintas condiciones.  

### Sensores  
En este caso, los sensores se representan con switches que simulan los niveles del tanque y dependiendo su estado de 1 o 0, ya que se trata de una variable booleana, nos ayudan a identificar:  
- B1 → Sensor inferior: Nos ayuda a controlar el nivel de vacío o bajo.  
- B2 → Sensor intermedio: Representa el nivel bajo o nivel correcto.  
- B3 → Sensor superior: Representa el nivel de correcto o muy alto.  

### Actuadores  
El sistema cuenta con salidas, en este caso los actuadores (leds), que se encienden según las condiciones de los sensores:  
- H1 → Correcto  
- H2 → Muy Bajo  
- H3 → Muy Alto  
- H4 → Vacío  
- H5 → Error  

**Tabla de Sensores y Actuadores**  
<img width="802" height="272" alt="Screenshot 2025-09-25 120815" src="https://github.com/user-attachments/assets/c5888e5b-3ef3-4d73-b599-0668e5a53a4f" />

## Diseño lógico con compuertas  

**Tabla de verdad**

| B1 | B2 | B3 | H1 (Correcto) | H2 (Muy Bajo) | H3 (Muy Alto) | H4 (Vacío) | H5 (Error) | Descripción                                                             |
|----|----|----|---------------|---------------|---------------|------------|------------|-------------------------------------------------------------------------|
| 0  | 0  | 0  | 0             | 0             | 0             | 1          | 0          | Ningún sensor activo → Tanque vacío                                     |
| 1  | 0  | 0  | 0             | 1             | 0             | 0          | 0          | Solo B1 activo → Nivel muy bajo                                         |
| 1  | 1  | 0  | 1             | 0             | 0             | 0          | 0          | B1 y B2 activos, B3 apagado → Nivel correcto                            |
| 1  | 1  | 1  | 0             | 0             | 1             | 0          | 0          | Los tres sensores activos → Nivel muy alto                              |
| 0  | 1  | 0  | 0             | 0             | 0             | 0          | 1          | B2 activo sin B1 → Inconsistencia (error)                               |
| 0  | 0  | 1  | 0             | 0             | 0             | 0          | 1          | B3 activo sin B1 ni B2 → Inconsistencia (error)                         |
| 1  | 0  | 1  | 0             | 0             | 0             | 0          | 1          | B3 activo con B2 apagado → Inconsistencia (error)                       |
| 0  | 1  | 1  | 0             | 0             | 0             | 0          | 1          | B2 y B3 activos con B1 apagado → Inconsistencia (error)                 |

El siguiente circuito corresponde a la implementación combinacional del sistema de control de niveles del tanque.  
A partir de la tabla de verdad definida para los sensores B1, B2 y B3, se construyeron las expresiones lógicas que permiten activar cada salida (H1…H5). 

**Circuito Lógico**

<img width="500" alt="Screenshot 2025-09-25 120838" src="https://github.com/user-attachments/assets/e3ff7607-346d-40cb-8506-c338148bbe48" />
 

#### Explicación de cada salida:  

- **H1 (Correcto):**  
Se activa cuando el nivel del tanque es adecuado, es decir, B1 y B2 están activos, pero B3 no.  
Se implementa con una compuerta **AND** entre B1 y B2, junto con un **NOT** aplicado a B3.  

- **H2 (Muy Bajo):**  
Se enciende cuando solo B1 está activo y los demás sensores no lo están.  
Para esto se usa un **AND** con B1 y **NOT** sobre B2 y B3.  

- **H3 (Muy Alto):**  
Corresponde a la condición donde los tres sensores (B1, B2 y B3) están activos simultáneamente.  
Se obtiene con una compuerta **AND** de tres entradas.  

- **H4 (Vacío):**  
Se activa cuando ningún sensor detecta líquido (B1=0, B2=0, B3=0).  
Para representarlo, se usa un **NOT** en B1, B2 y B3, unidos con una compuerta **AND**.  

- **H5 (Error):**  
El estado de error aparece cuando hay combinaciones incoherentes (por ejemplo, que B3 esté activo sin que lo esté B2).  
Estas condiciones se detectan con compuertas **AND** adicionales y luego se unifican con una **OR** que alimenta la salida H5.  

De este análisis se definieron cinco condiciones:  
1. **Correcto (H1):** Nivel adecuado.  
2. **Muy Bajo (H2):** Riesgo por falta de producto.  
3. **Muy Alto (H3):** Riesgo por sobrellenado.  
4. **Vacío (H4):** Tanque completamente vacío.  
5. **Error (H5):** Combinación incoherente de sensores.

Este circuito y análisis fue el paso intermedio antes de programar el PLC en Ladder, y garantiza que la lógica combinacional cumpla con los requisitos de seguridad y funcionamiento del tanque.  

## Implementación en CODESYS  

### Programación en Ladder  
Se programó el PLC en Ladder, asignando cada condición a un actuador específico.  

**Diagrama en Ladder (CODESYS)**  
<img width="500" alt="Screenshot 2025-09-25 121039" src="https://github.com/user-attachments/assets/f9e96f53-aca1-4bec-8f03-db2b28f67ac9" />

Para la parte de definición de variables se dejan todas en tipo booleano ya que solo necesitamos un valor de 1 o 0.

### Visualización en HMI  
Una vez programado el Ladder, se construyó la visualización HMI en CODESYS.  

Cada actuador tiene un color distintivo:  
- Verde → Correcto  
- Azul → Muy Bajo  
- Naranja → Muy Alto  
- Blanco → Vacío  
- Rojo → Error

#### Visualización del HMI apagado
<img width="500" alt="Screenshot 2025-09-25 121102" src="https://github.com/user-attachments/assets/0124ced4-2e5b-4e2d-bcd6-385a6618c214" />


#### Ejemplos de funcionamiento:  
- **Muy Bajo**  
<img width="500" alt="Screenshot 2025-09-25 121328" src="https://github.com/user-attachments/assets/4b3a5b69-a4c2-4249-9172-197c62ced827" />

- **Correcto**  
<img width="500" alt="Screenshot 2025-09-25 121343" src="https://github.com/user-attachments/assets/a665bb46-48fb-48a1-b126-10a56f9ac631" />

- **Muy Alto**  
<img width="500" alt="Screenshot 2025-09-25 121357" src="https://github.com/user-attachments/assets/5f1f8fc7-a9e4-456a-85b0-8a9eea2a243a" />

- **Vacío**  
<img width="500" alt="Screenshot 2025-09-25 121304" src="https://github.com/user-attachments/assets/6eda3d79-18af-4100-a15e-621a908e57a8" />

- **Error**

<p align="center">
  <img src="https://github.com/user-attachments/assets/5b408e6d-1630-4c01-98e6-a3ebc89766bf" alt="Error: B2=1 con B1=0" width="220" />
  <img src="https://github.com/user-attachments/assets/11639cd9-7929-4454-8252-146d34347e8b" alt="Error: B3=1 con B2=0" width="220" />
  <img src="https://github.com/user-attachments/assets/7db0ca26-ef18-4054-a0dc-0b91f14a82db" alt="Error: B3=1 con B2=0 (variante)" width="220" />
  <img src="https://github.com/user-attachments/assets/0e84f3b2-7cbe-49b4-857f-e7232e6903bc" alt="Error combinado" width="220" />
</p>

Esto permitió comprender de forma clara cómo respondía el sistema en tiempo real.  


## Validación con OPENPLC  

### ¿Qué es OPENPLC?  
OPENPLC es una plataforma de código abierto que permite ejecutar programas de PLC en un entorno real.  

### Prueba con OPENPLC  
1. Se declararon y definieron las variables, con sus nombres, clases, ubicación del Arduino y descripciones.
<img width="600" alt="Screenshot 2025-09-25 120739" src="https://github.com/user-attachments/assets/59814aa5-11c7-4288-bc89-1b56936f5a5e" />

2. Se recreo el mismo diagrama Ladder que hemos estado utilizando en OPENPLC.
<img width="500" alt="Screenshot 2025-09-25 120651" src="https://github.com/user-attachments/assets/4941db05-7a5f-4fc1-b1ef-33865eee90ba" />
 

### Equivalencia funcional esperada (CODESYS ⇄ OPENPLC)
Dado que las salidas **H1…H5** se expresan solo con compuertas lógicas, y no se usan temporizadores ni contadores, entonces la tabla de verdad validada en CODESYS debe cumplirse 1:1 en OPENPLC. Como evidencia, abajo se incluyen los resultados de CODESYS que demuestran la correspondencia entradas -> salidas para todos los casos previstos:

**Resultados en CODESYS (referencia de comportamiento)**
- **Muy Bajo -> H2**  
<img width="500" alt="Screenshot 2025-09-25 121809" src="https://github.com/user-attachments/assets/f411164c-e842-4cd9-9436-49d1bff326a1" />

- **Correcto -> H1** 
<img width="500" alt="Screenshot 2025-09-25 121745" src="https://github.com/user-attachments/assets/51702c5f-7eff-4b0e-a658-239265ed8bd8" />

- **Muy Alto -> H3**  
<img width="500" alt="Screenshot 2025-09-25 121837" src="https://github.com/user-attachments/assets/eb22dc83-4525-496b-b116-4c99af28fda6" />

- **Vacío -> H4**  
<img width="500" alt="Screenshot 2025-09-25 121903" src="https://github.com/user-attachments/assets/4cb2a295-48e8-4855-88a4-b3a384102d72" />

- **Error -> H5**
<img width="500" alt="Screenshot 2025-09-25 121949" src="https://github.com/user-attachments/assets/59a0078d-5f70-4f0c-9e69-422d09f31164" />


La validación confirmó que el programa respondía adecuadamente.  

## Implementación con Arduino (Circuito Físico)

Finalmente, el programa se llevó a la práctica utilizando un Arduino, conectado con:
- Switches que simulan los sensores B1, B2 y B3 con una resistencia de 330 ohms para cada switch.
- LEDs que representan los actuadores H1, H2, H3, H4 y H5 con resistencias de 220 ohms.

### Asignación de variables (OpenPLC/CODESYS)

| Señal       | Dirección | Pin Arduino | Tipo   | Descripción                      |
|-------------|-----------|-------------|--------|----------------------------------|
| SensorB1    | %IX0.0    | D2          | IN     | Switch nivel inferior (B1)       |
| SensorB2    | %IX0.1    | D3          | IN     | Switch nivel intermedio (B2)     |
| SensorB3    | %IX0.2    | D4          | IN     | Switch nivel superior (B3)       |
| ActuadorH1  | %QX0.0    | D8          | OUT    | LED **Correcto**                 |
| ActuadorH2  | %QX0.1    | D9          | OUT    | LED **Muy Bajo**                 |
| ActuadorH3  | %QX0.2    | D10         | OUT    | LED **Muy Alto**                 |
| ActuadorH4  | %QX0.3    | D11         | OUT    | LED **Vacío**                    |
| ActuadorH5  | %QX0.4    | D12         | OUT    | LED **Error**                    |

<img src="https://github.com/user-attachments/assets/2773191d-4c68-40b0-8f0c-09c035253132"
     alt="Cableado Arduino (H1..H5 y B1..B3)"
     width="500">


## Reporte Técnico  

### Documentación del Diseño  
- Desarrollo de la tabla de verdad.  
- Implementación de la lógica combinacional.  
- Traducción al lenguaje Ladder.  
- Construcción de HMI en CODESYS.  
- Validación en OPENPLC y en Arduino.  

### Resultados  
- Cada combinación de entradas activa únicamente la salida esperada.  
- Se detectaron y controlaron condiciones de error.  
- El sistema resultó confiable y seguro.  

**Casos mínimos (tabla de verdad)**
| Caso | B1 | B2 | B3 | H1 | H2 | H3 | H4 | H5 | Esperado | CODESYS | Arduino | Estado |
|------|----|----|----|----|----|----|----|----|----------|---------|---------|--------|
| 1    | 0  | 0  | 0  | 0  | 0  | 0  | 1  | 0  | Vacío    | ✓       | ✓       | ✓      |
| 2    | 1  | 0  | 0  | 0  | 1  | 0  | 0  | 0  | Muy Bajo | ✓       | ✓       | ✓      |
| 3    | 1  | 1  | 0  | 1  | 0  | 0  | 0  | 0  | Correcto | ✓       | ✓       | ✓      |
| 4    | 1  | 1  | 1  | 0  | 0  | 1  | 0  | 0  | Muy Alto | ✓       | ✓       | ✓      |
| 5    | 0  | 1  | 0  | 0  | 0  | 0  | 0  | 1  | Error    | ✓       | ✓       | ✓      |
| 6    | 0  | 0  | 1  | 0  | 0  | 0  | 0  | 1  | Error    | ✓       | ✓       | ✓      |
| 7    | 1  | 0  | 1  | 0  | 0  | 0  | 0  | 1  | Error    | ✓       | ✓       | ✓      |
| 8    | 0  | 1  | 1  | 0  | 0  | 0  | 0  | 1  | Error    | ✓       | ✓       | ✓      |

### Resultados y evidencia
- En CODESYS se observaron las 5 condiciones conmutando correctamente en HMI (capturas incluidas).
- En Arduino la activación de LEDs coincidió con la tabla de verdad (foto del cableado incluida).
- OPENPLC quedó configurado (variables + Ladder); la ejecución en Runtime demostro ser eficiente y nos permitio evaluar la validación cruzada.


### Lecciones aprendidas
- La separación previa en ecuaciones booleanas simplifica el Ladder y evita ambigüedades.
- Definir explícitamente el estado Error H5 reduce riesgos por lecturas incoherentes.


### Datos sobre el circuito
- Proteger salidas con resistencias evito sobrecargar pines del microcontrolador.
- Se utilizo un switch de 6 aunque solo se utilizaran los primeros 3


## Video Demostración  

En el video se muestra:  
1. Explicación del diseño lógico.  
2. Simulación en CODESYS con Ladder y HMI.  
3. Validación con OPENPLC.  
4. Implementación física con Arduino.  

[Video de Demostración Chemical Tank en YouTube](https://youtu.be/f_8hdQlwfdA)  

## Conclusiones  

- Se diseñó un sistema robusto de monitoreo de niveles de tanque.  
- La lógica combinacional permitió simplificar el diseño.  
- El lenguaje Ladder y CODESYS facilitaron la implementación y la simulación.  
- OPENPLC validó la solución en un entorno realista.  
- Con Arduino se comprobó la aplicabilidad en hardware físico.  

**Referencias**    
- OPENPLC Project: [https://www.openplcproject.com/](https://www.openplcproject.com/)  
- Bolton, W. (2015). Programmable Logic Controllers.
- CODESYS (Documentación oficial): [https://www.codesys.com/](https://www.codesys.com/)
- Arduino Reference – pinMode / INPUT_PULLUP: [https://docs.arduino.cc/language-reference/en/functions/digital-io/pinMode/](https://docs.arduino.cc/language-reference/en/functions/digital-io/pinMode/)
- Cálculo de resistencia para LED (Ohm): guía básica en Arduino/Tutorials.