# Lecithin Plant Simulator (Belgium)

A software replica of a Belgian lecithin drying plant.
A full simulation of the inputs, outputs and field hardware.
The original PLC program runs unchanged on PLCSIM, and an additional simulation layer reproduces the process response.
It was proposed and built to train operators on failure scenarios characteristic of the plant.

## Stack

- Siemens STEP 7 Classic v5.7 + S7-PLCSIM (S7-400, CPU 417-4).
- iFIX as SCADA/HMI, connected to PLCSIM through the SIX/PSDirect driver via NetToPLCsim (ISO-on-TCP, port 102).
- Two VMs: VM1 with STEP 7, PLCSIM and the iFIX server node; VM2 as a View/iClient node over the iFIX network.

## Approach

- **Original program untouched:** the simulation FCs write to the I/Q addresses or force DB bits. This way the existing routines (OBs, FCs, FBs) pick them up without modification, preserving as much of the original program logic as possible and keeping the Dutch naming conventions.
- **External signals:** field signals and signals from other PLCs (refinery, extraction) are emulated or bridged in a controlled way, respecting the alarms and interlocks that depend on them with logical behavior.
- **Plant states:** the state is selected automatically according to the steps of the sequences, and process values are injected according to that state.

## Scope

Software installation and communication between VMs.
Survey of the signals, alarms, instruments, loops and equipment to be simulated.
Additional simulation layer: several new FCs and DBs added to the original Step 7 program.
Changes to the original SCADA: disabling of certain alarms, screens and elements outside the scope of the simulation.
Programming of simulation scenarios (PLC and SCADA).
iFIX licensing from General Electric (including communication and troubleshooting with GE technical support).

### Phase One

Working environment: local virtual machine (VMware), simulated PLC.

- Stack preparation and software installation (iFIX demo version).
- Restoring the SCADA and PLC backups.
- Starting up the PLC in PLCSIM and verifying that the original program runs without modifications.
- Configuring the iFIX ↔ PLCSIM communication (SIX + NetToPLCsim).
- Development of the simulation layer: valves, motors, digital and analog inputs, plant states and loops.
- Local testing of the sequences and failure scenarios.

### Phase Two

Migration to a client-server architecture on two VMs running on a server (original VM → server VM).

- Preparation of the 2nd VM (client).
- Creation of the client node in iFIX: network configuration, security, user creation, etc.
- Communication between PCs over the TCP/IP protocol.
- iFIX licensing for the server/client environment.
- Verification of remote operation from the client VM and of data consistency between both nodes.
- Final validation of the training scenarios with the client and the operators.
- Gathering feedback and iterative correction process.

## Process Model

- 54 on/off valves with position feedback (closed and open position confirmation). For control valves, the position follows the loop output.
- 16 motors with run feedback bridged to the command.
- 33 digital instrument inputs (levels, pressures, temperatures).
- 115 analog variables, with values defined by plant states.
- Dynamics: valve opening → flow, LEAD_LAG filters (FB80) and a temperature integrator. Flows go to zero depending on the state of valves and pumps.
- Notable loops: level → flow cascade, minimum selectors (auctioneering) and a vacuum ramp during startup.
- Plant states: Running, Stopped, Startup Flush, Shutdown Flush 50% and Shutdown Flush 100%.

## Training and Validation

- 5 failure scenarios designed to train operators: vibration, blocked discharge, vacuum, lack of acid and low temperature.
    - The scenarios ...
- Validated and adjusted with the client and plant operators through an iterative process of communication and corrections.

# Figures

![Protocols](../imgs/arquitectura_simulador_lecitina_v2_protocolos.png)
*Architecture - Protocols used*

![Blocks](../imgs/architecture_lecithin_simulator_v1_blocks_en.png)


<div style="width: 100%;">

![Net2PLCSIM](../imgs/net2plcsim_belg.png)

  <p style="font-style:italic">Net2PLCSIM</p>
</div>

![Simatic Manager](../imgs/step7_belg.png)
*Simatic Manager*

![Six Driver](../imgs/six_belg.png)
*Six Driver*

## SCADA Screenshots (by area)

![Gums](../imgs/gums_belg.png)
*Section that handles the gums, the acid oil and the feed to the dryer.*

![Dryer](../imgs/dryer_belg.png)
*Section where the lecithin is vacuum-dried (EL903) and cooled (EL904).*

![Storage](../imgs/storage_belg.png)
*Section with the finished-product tanks (ZL901-903) and truck loading.*

![Vacuum](../imgs/vacuum_belg.png)
*Section with the steam ejectors (EL105A/B, EL905A/B) and condensers that generate the dryer vacuum, plus the phase separator EL906A/B/C.*

![Pop-up Control](../imgs/control_belg.png)
*Menu for controlling plant states and running scenarios*