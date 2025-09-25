# Proyecto de Automatización: Monitoreo de Niveles en Tanque mediante Lógica Combinacional  

## Introducción  
En la industria, es fundamental garantizar el control preciso de los niveles de los tanques de almacenamiento. Un error en la medición o interpretación de los niveles puede resultar en pérdidas de producto, riesgos de seguridad e incluso fallas en los equipos.  

Este proyecto busca implementar un sistema automatizado que permita supervisar el nivel de un tanque utilizando sensores de nivel representados mediante switches, un PLC programado en Ladder Online, y una interfaz HMI desarrollada en CODESYS, validando posteriormente su funcionamiento en OPENPLC con hardware real a través de un Arduino, leds y un switch.  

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

### Diseño Lógico del circuito Compuertas  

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

<img width="1046" height="1020" alt="Screenshot 2025-09-25 120838" src="https://github.com/user-attachments/assets/e3ff7607-346d-40cb-8506-c338148bbe48" />
 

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

## 💻 Implementación en CODESYS  

### 🔹 Programación en Ladder  
Se programó el PLC en **Ladder**, asignando cada condición a un actuador específico.  

📸 **Diagrama en Ladder (CODESYS)**  
![Ladder](./Screenshot%202025-09-25%20121745.png)  

### 🔹 Visualización en HMI  
Una vez programado el Ladder, se construyó la **visualización HMI en CODESYS**.  

Cada actuador tiene un color distintivo:  
- Verde → Correcto  
- Azul → Muy Bajo  
- Amarillo/Marrón → Muy Alto  
- Blanco → Vacío  
- Rojo → Error  

#### 📸 Ejemplos de funcionamiento:  
- **Muy Bajo**  
![Muy Bajo](./Screenshot%202025-09-25%20121328.png)  

- **Correcto**  
![Correcto](./Screenshot%202025-09-25%20121343.png)  

- **Muy Alto**  
![Muy Alto](./Screenshot%202025-09-25%20121357.png)  

- **Vacío**  
![Vacío](./Screenshot%202025-09-25%20121413.png)  

- **Error**  
![Error](./Screenshot%202025-09-25%20121413.png)  

Esto permitió comprender de forma clara cómo respondía el sistema en tiempo real.  

---

## 🔌 Validación con OPENPLC  

### 🔹 ¿Qué es OPENPLC?  
**OPENPLC** es una plataforma de código abierto que permite ejecutar programas de PLC en un entorno real.  

### 🔹 Prueba con OPENPLC  
1. Se exportó el programa desde **CODESYS**.  
2. Se cargó en **OPENPLC**.  
3. Se probaron diferentes combinaciones de switches para validar los estados.  

📸 **Validación en OPENPLC**  
![OPENPLC](./Screenshot%202025-09-25%20121745.png)  

La validación confirmó que el programa respondía adecuadamente.  

---

## ⚡ Implementación en Arduino (Circuito Físico)  

Finalmente, el programa fue llevado a la práctica utilizando un **Arduino**, conectado con:  
- Switches que simulan los sensores (B1, B2, B3).  
- LEDs que representan los actuadores (H1...H5).  

Esto permitió comprobar que la lógica diseñada en simulación se comporta igual en el entorno físico.  

---

## 📑 Reporte Técnico  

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

---

## 🎥 Video Demostración  

En el video se muestra:  
1. Explicación del diseño lógico.  
2. Simulación en CODESYS con Ladder y HMI.  
3. Validación con OPENPLC.  
4. Implementación física con Arduino.  

🔗 [Video de Demostración en YouTube/Teams](*enlace pendiente*)  

---

## ✅ Conclusiones  

- Se diseñó un sistema robusto de monitoreo de niveles de tanque.  
- La lógica combinacional permitió simplificar el diseño.  
- El lenguaje Ladder y CODESYS facilitaron la implementación y la simulación.  
- OPENPLC validó la solución en un entorno realista.  
- Con Arduino se comprobó la aplicabilidad en hardware físico.  

---

📚 **Referencias**  
- CODESYS Documentation.  
- OPENPLC Project: [https://www.openplcproject.com/](https://www.openplcproject.com/)  
- Bolton, W. (2015). *Programmable Logic Controllers*.