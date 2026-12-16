Reingeniería completa del control y del SCADA de la planta de Extracción de Cargill en Uberlândia. Re-escritura de PLC + SCADA en PlantPAx v5.0.
Partiendo de un cambio de PLC previo, este proyecto reprograma toda la lógica sobre PlantPAx v5, monta un SCADA cliente-servidor sobre servidores virtualizados y lleva la operación a las guías corporativas de Cargill para HMI, gestión de alarmas y control basado en estados.

Se migró la lógica de la planta en operación sin tocar el CCM ni el cableado de I/O: todo se reprograma sobre los activos, sensores y señales existentes.
La puesta en marcha tuvo lugar en una parada corta, realizada en 14 días de trabajo continuo.
Se cumplieron en su totalidad a la vez las normas ISA y los estándares internos de Cargill (filosofías de HMI y de gestión de alarmas, política de bypass y LOTO-SEGURIDAD-).


## Alcance técnico
### Control (PLC)
Plantillas para motores, válvulas, señales digitales y analógicas y lazos de control, partiendo de los objetos estándar de PlantPAx v5 y adaptándolos a las buenas prácticas de Cargill.
Detección del interlock primario por equipo y por subsector (hasta 6 subsectores).
Bypass de interlocks según la política de Cargill.
Bloque de tratamiento analógico con hasta 4 setpoints de alarma y 4 de interlock. Las alarmas avisan en forma sonora y visual; los interlocks no.
Cuarentena de alarmas por un turno operativo como máximo.
Prueba de energía cero (LOTO) con bloques estándar PlantPAx.
Lógica de transportadores (termometría) según las políticas de Cargill.
### HMI / SCADA
Pantallas de Nivel 1 y Nivel 2 (1 + hasta 6) con criterio de Situational Awareness e ISA-101.
Diagramas SAMA de hasta 15 lazos dentro del SCADA, con visualización y ajuste de parámetros, incluido feedforward.
Diagrama de burbujas del proceso de extracción.
Supervisorio multimonitor (hasta 4 pantallas).
### Alarmas y datos
Racionalización de alarmas y separación entre alarmas e interlocks según ISA-18.2.
Actualización de la base de PI System: alta de las variables nuevas y baja de las que ya no se usan.
Conexión con Sentinel Alarm System a través de PI System, replicando el modelo de otra planta de Cargill.
### Infraestructura
Puesta en servicio de PlantPAx v5 en servidores virtuales nuevos y clientes físicos.

## Metodología
| Etapa | Momento | Trabajo |
|---|---|---|
| 1. Relevamiento | Antes de la parada | Validación con Cargill de P&IDs, diagramas de interlocks, tags, listados de I/O, motores, válvulas y lazos (SAMA). Definición de setpoints de alarma e interlock y de las pantallas. |
| 2. Ingeniería y FAT | Antes de la parada | Plantillas, programación de CLP y SCADA, ambiente de simulación en IEA para la FAT con personal de Cargill y entrenamiento de operadores. |
| 3. Puesta en marcha | Parada de planta | Startup del código ya probado en simulación: motores, remotas y automatización, con dos equipos en turnos de 12 h. |

# todo
SEÑALES, EQUIPOS, P&IDs, ALARMAS, INTERLOCKS, PANTALLAS, LAZOS, COMUNICACIÓN.

DIBUJO PANTALLAS SCADA

RELEVO P&IDs, LISTADO EQUIPOS, DIAGRAMAS BURBUJAS (INTERLOCKS)
FEEDBACK

CARGA MASIVA
TRABAJO Y EDICION EN GRUPO DEL PLC (version control, PR)

-comissioning-
Testing multihorario multiidioma en campo y CCM
PI SYSTEM

<div style="width: 100%;">

![Planta](../imgs/Uberlandia-Fotos/planta3-logo.jpg)

  <p style="font-style:italic">Planta</p>
</div>

![CCM](../imgs/Uberlandia-Fotos/CCM.jpg)
*CCM*