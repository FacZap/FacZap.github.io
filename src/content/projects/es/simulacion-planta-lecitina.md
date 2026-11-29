# Simulador de planta de lecitina (Bélgica)
 
Réplica por software de una planta belga de secado de lecitina.
Simulación integra de las entradas y salidas y hardware de campo.
El programa original del PLC corre sin cambios sobre PLCSIM y una capa adicional de simulación reproduce la respuesta del proceso. 
Fue propuesto y armado para entrenar operadores en escenarios de falla características de la planta.

## Stack
 
- Siemens STEP 7 Classic v5.7 + S7-PLCSIM (S7-400, CPU 417-4).
- iFIX como SCADA/HMI, conectado a PLCSIM con el driver SIX/PSDirect a través de NetToPLCsim (ISO-on-TCP, puerto 102).
- Dos VMs: VM1 con STEP 7, PLCSIM y el nodo servidor iFIX; VM2 como nodo View/iClient por red iFIX.

## Enfoque
 
- **Programa original intacto:** las FCs de simulación escriben sobre las direcciones de I/Q o fuerzan bits de DBs. Así las rutinas existentes (OBs, FCs, FBs) las toman sin modificarse, preservando la mayor cantidad de lógica del programa original y conservando las nomenclaturas en neerlandés.
- **Señales externas:** las señales de campo y de otros PLCs (refinería, extracción) se emulan o se puentean de forma controlada, respetando las alarmas e interlocks que dependen de ellas con un comportamiento lógico.
- **Estados de planta:** el estado se selecciona automáticamente según los pasos de las secuencias, y los valores de proceso se inyectan según ese estado.

## Alcance

Instalación de programas y comunicación entre VMs.
Relevo de señales, alarmas, instrumentos, lazos y equipos a simular.
Capa adicional de simulación: varias FCs y DBs nuevas incorporadas al programa original de Step7.
Cambios en el SCADA original: deshabilitación de ciertas alarmas, pantallas y elementos fuera del alcance de la simulación.
Programación de escenarios de simulación (PLC y SCADA).
Licenciamiento de iFix por General Electric (incluyendo comunicación y troubleshooting con soporte técnico de GE).

### Primera fase

Ambiente de trabajo: máquina virtual local (VMware), PLC simulado.

- Preparación del stack e instalación del software (versión demo de iFIX).
- Levantamiento del backup del SCADA y del PLC.
- Puesta en marcha del PLC en PLCSIM y verificación de que el programa original corre sin modificaciones.
- Configuración de la comunicación iFIX ↔ PLCSIM (SIX + NetToPLCsim).
- Desarrollo de la capa de simulación: válvulas, motores, entradas digitales y analógicas, estados de planta y lazos.
- Pruebas locales de las secuencias y de los escenarios de falla.

### Segunda fase

Migración a arquitectura cliente-servidor en dos VMs corriendo en servidor (VM original → VM servidor).

- Preparación de la 2da VM (cliente).
- Creación del nodo cliente en iFIX: configuración red, seguridad, creación de usuarios, etc.
- Comunicación entre PCs mediante protocolo TCP/IP.
- Licenciamiento de iFIX para el entorno servidor/cliente.
- Verificación de la operación remota desde la VM cliente y de la consistencia de datos entre ambos nodos.
- Validación final de los escenarios de entrenamiento con el cliente y los operadores.
- Obtención de Feedback y proceso de correcciones iterativas.

## Modelo de proceso
 
- 54 válvulas on/off con realimentación de posición (confirma de posición cerrada y abierta). En las válvulas de control, la posición sigue a la salida del lazo.
- 16 motores con realimentación de marcha puenteada al comando.
- 33 entradas digitales de instrumentos (niveles, presiones, temperaturas).
- 115 variables analógicas, con valores definidos por estados de planta.
- Dinámica: apertura de válvula → caudal, filtros LEAD_LAG (FB80) e integrador de temperatura. Los caudales van a cero según el estado de válvulas y bombas.
- Lazos destacados: cascada de nivel → caudal, selectores de mínimo (auctioneering) y rampa de vacío durante el arranque.
- Estados de planta: Running, Stopped, Startup Flush, Shutdown Flush 50% y Shutdown Flush 100%.

## Entrenamiento y validación
 
- 5 escenarios de falla pensados para entrenar operadores: vibración, descarga bloqueada, vacío, falta de ácido y baja temperatura.
    - Los escenarios ...
- Validado y ajustado con el cliente y los operadores de planta mediante un proceso iterativo de comunicación y correcciones.

# Figuras

![Protocolos](./imgs/arquitectura_simulador_lecitina_v2_protocolos.png)
*Arquitectura - Protocolos utilizados*

![Bloques](./imgs/arquitectura_simulador_lecitina_v1_bloques.png)


<div style="width: 100%;">
  <img src="/net2plcsim_belg.png" alt="Net2PLCSIM" style="width: 100%; height: auto; display: block;">
  <p style="font-style:italic">Net2PLCSIM</p>
</div>

![Simatic Manager](/step7_belg.png)
*Simatic Manager*

![Six Driver](/six_belg.png)
*Six Driver*

## Capturas de pantalla del SCADA (por áreas)

![Gums](/gums_belg.png)
*Sección donde se manejan las gomas, el aceite ácido y el alimento al secador.*

![Dryer](/dryer_belg.png)
*Sección donde la lecitina se seca al vacío (EL903) y se enfría (EL904).*

![Storage](/storage_belg.png)
*Sección con los tanques de producto terminado (ZL901-903) y la carga a camiones.*

![Vacuum](/vacuum_belg.png)
*Sección con los eyectores de vapor (EL105A/B, EL905A/B) y condensadores que generan el vacío del secador, más el separador de fases EL906A/B/C.*

![Pop-up Control](/control_belg.png)
*Menu de control de estados de planta y ejecución de escenarios*