# Reingeniería de control y SCADA: Extracción Cargill Uberlândia

Dec 17, 2026 · @Facundo

## Resumen

Reingeniería completa del control y del SCADA de la planta de Extracción de Cargill en Uberlândia, con reescritura de PLC y SCADA sobre PlantPAx v5.0.

Partiendo de un cambio de PLC previo, se reprogramó toda la lógica, se montó un SCADA cliente-servidor sobre servidores virtualizados y se llevó la operación a las guías corporativas de Cargill para HMI, gestión de alarmas y control basado en estados.

- La lógica de la planta en operación se migró sin tocar el CCM ni el cableado de I/O: todo se reprogramó sobre los activos, sensores y señales existentes.
- La puesta en marcha se realizó en una parada corta, con 14 días de trabajo continuo.
- Se cumplieron a la vez las normas ISA y los estándares internos de Cargill: filosofías de HMI y de gestión de alarmas, política de bypass y LOTO de seguridad.

## Alcance técnico

### Control (PLC)

- Plantillas para motores, válvulas, señales digitales y analógicas y lazos de control, a partir de los objetos estándar de PlantPAx v5 adaptados a las buenas prácticas de Cargill.
- Detección del interlock primario por equipo y por subsector (hasta 6 subsectores).
- Bypass de interlocks según la política de Cargill.
- Bloque de tratamiento analógico con hasta 4 setpoints de alarma y 4 de interlock. Las alarmas avisan en forma sonora y visual; los interlocks no.
- Cuarentena de alarmas por un turno operativo como máximo.
- Prueba de energía cero (LOTO) con bloques estándar de PlantPAx.
- Lógica de transportadores (termometría) según las políticas de Cargill.

### HMI / SCADA

- Pantallas de Nivel 1 y Nivel 2 (1 + hasta 6) con criterio de Situational Awareness e ISA-101.
- Diagramas SAMA de hasta 15 lazos dentro del SCADA, con visualización y ajuste de parámetros, incluido el feedforward.
- Diagrama de burbujas del proceso de extracción.
- Supervisorio multimonitor (hasta 4 pantallas).

### Alarmas y datos

- Racionalización de alarmas y separación entre alarmas e interlocks según ISA-18.2.
- Actualización de la base de PI System: alta de las variables nuevas y baja de las que ya no se usan.
- Conexión con Sentinel Alarm System a través de PI System, replicando el modelo de otra planta de Cargill.

### Infraestructura

- Puesta en servicio de PlantPAx v5 en servidores virtuales nuevos y clientes físicos.

## Relevamiento e ingeniería

Antes de la parada se relevó la planta y se validó la información con Cargill, incorporando sus observaciones antes de programar.

El relevamiento cubrió señales, equipos, P&IDs, alarmas, interlocks, pantallas, lazos y comunicaciones, y se apoyó en estos entregables:

- P&IDs relevados sobre la planta existente.
- Listados de equipos, I/O, motores, válvulas y tags.
- Diagramas de burbujas de interlocks.
- Diagramas SAMA de los lazos de control.
- Setpoints de alarma e interlock.
- Dibujo de las pantallas SCADA.

## Desarrollo

El PLC y el SCADA se programaron en equipo, con un ambiente de simulación en IEA para probar el código antes de la parada.

- **Carga masiva:** las instancias y sus parámetros se generaron por lotes a partir de los listados relevados.
- **Edición en grupo del PLC:** varias personas trabajaron sobre el mismo proyecto con control de versiones.
- **Revisión de cambios:** las modificaciones se integraron mediante pull requests.

## Comisionamiento

Durante la parada se arrancó el código ya probado en simulación: motores, remotas y automatización, con dos equipos en turnos de 12hs.

- Pruebas en campo y en el CCM.
- Dos turnos: mañana y noche.
- Permanente comunicación con los operadores y con el personal electricista para resolver dudas y validar la operación.
- Comunicación con jefe de automatismos de planta para resolver dudas y validar la operación.
- Verificación de las variables en PI System.

## Metodología

| Etapa | Momento | Trabajo |
| --- | --- | --- |
| 1. Relevamiento | Antes de la parada | Validación con Cargill de P&IDs, diagramas de interlocks, tags, listados de I/O, motores, válvulas y lazos (SAMA). Definición de setpoints de alarma e interlock y de las pantallas. |
| 2. Ingeniería y FAT | Antes de la parada | Plantillas, carga masiva, programación de PLC y SCADA, simulación en IEA para la FAT con personal de Cargill y entrenamiento de operadores. |
| 3. Puesta en marcha | Parada de planta | Arranque de motores, remotas y automatización, con pruebas en campo y CCM y dos equipos en turnos de 12 h. |

![Aeropuerto de Uberlândia](../imgs/Uberlandia-Fotos/aeroporto.jpg)
*Aeropuerto de Uberlândia*

![Credencial de prestador de servicios](../imgs/Uberlandia-Fotos/prestador-de-servicios.jpg)
*Credencial de prestador de servicios*

![Vista de la planta](../imgs/Uberlandia-Fotos/planta1.jpg)
*Vista de la planta*

![Estructuras de proceso y cañerías](../imgs/Uberlandia-Fotos/TimePhoto_1.jpg)
*Estructuras de proceso y cañerías*

![Sala de automatización](../imgs/Uberlandia-Fotos/TimePhoto_2.jpg)
*Sala de automatización*

![CCM](../imgs/Uberlandia-Fotos/CCM.jpg)
*CCM*

![Trabajo en la sala de CCM](../imgs/Uberlandia-Fotos/ccm-persona.jpg)
*Trabajo en la sala de CCM*

![PLC](../imgs/Uberlandia-Fotos/cpl.jpg)
*PLC*

![Edificio de la planta de noche](../imgs/Uberlandia-Fotos/planta2.jpg)
*Edificio de la planta de noche*

![Planta de noche](../imgs/Uberlandia-Fotos/planta3-logo.jpg)
*Planta de noche*

![Tanques al atardecer](../imgs/Uberlandia-Fotos/planta4.jpg)
*Tanques al atardecer*

![Equipo de trabajo](../imgs/Uberlandia-Fotos/blurred/grupo.jpg)
*Equipo de trabajo*