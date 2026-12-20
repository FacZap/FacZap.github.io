# Control and SCADA re-engineering: Cargill Uberlândia Extraction

## Summary

Complete re-engineering of the control system and the SCADA of Cargill's Extraction plant in Uberlândia, rewriting both PLC and SCADA on PlantPAx v5.0.

Starting from an earlier PLC replacement, all the logic was reprogrammed, a client-server SCADA was built on virtualized servers, and the operation was brought in line with Cargill's corporate guidelines for HMI, alarm management and state-based control.

- The logic of the plant in operation was migrated without touching the MCC or the I/O wiring: everything was reprogrammed on top of the existing assets, sensors and signals.
- Commissioning was carried out during a short shutdown, with 14 days of continuous work.
- The ISA standards and Cargill's internal standards were met at the same time: HMI and alarm management philosophies, bypass policy and safety LOTO.

## Technical Scope

### Control (PLC)

- Templates for motors, valves, digital and analog signals and control loops, built from the standard PlantPAx v5 objects adapted to Cargill's best practices.
- Primary interlock detection per equipment and per subsector (up to 6 subsectors).
- Interlock bypass according to Cargill's policy.
- Analog processing block with up to 4 alarm setpoints and 4 interlock setpoints. Alarms notify audibly and visually; interlocks do not.
- Alarm shelving for one operating shift at most.
- Zero-energy test (LOTO) with standard PlantPAx blocks.
- Conveyor logic (thermometry) according to Cargill's policies.

### HMI / SCADA

- Level 1 and Level 2 screens (1 + up to 6) following Situational Awareness criteria and ISA-101.
- SAMA diagrams for up to 15 loops inside the SCADA, with parameter display and tuning, feedforward included.
- Bubble diagram of the extraction process.
- Multi-monitor supervisory station (up to 4 displays).

### Alarms and Data

- Alarm rationalization and separation between alarms and interlocks according to ISA-18.2.
- Update of the PI System database: adding the new variables and removing those no longer in use.
- Connection to the Sentinel Alarm System through PI System, replicating the model of another Cargill plant.

### Infrastructure

- Commissioning of PlantPAx v5 on new virtual servers and physical clients.

## Survey and Engineering

Before the shutdown the plant was surveyed and the information validated with Cargill, incorporating their comments before any programming.

The survey covered signals, equipment, P&IDs, alarms, interlocks, screens, loops and communications, and was supported by these deliverables:

- P&IDs surveyed on the existing plant.
- Lists of equipment, I/O, motors, valves and tags.
- Interlock bubble diagrams.
- SAMA diagrams of the control loops.
- Alarm and interlock setpoints.
- Drawings of the SCADA screens.

## Development

The PLC and the SCADA were programmed as a team, with a simulation environment in IEA to test the code before the shutdown.

- **Bulk loading:** the instances and their parameters were generated in batches from the surveyed lists.
- **Group editing of the PLC:** several people worked on the same project with version control.
- **Change review:** the modifications were integrated through pull requests.

## Commissioning

During the shutdown the code already tested in simulation was started up: motors, remote I/O and automation, with two teams on 12-hour shifts.

- Testing in the field and at the MCC.
- Two shifts: morning and night.
- Constant communication with the operators and with the electrical staff to resolve questions and validate the operation.
- Communication with the plant's automation manager to resolve questions and validate the operation.
- Verification of the variables in PI System.

## Methodology

| Stage | When | Work |
| --- | --- | --- |
| 1. Survey | Before the shutdown | Validation with Cargill of P&IDs, interlock diagrams, tags, lists of I/O, motors, valves and loops (SAMA). Definition of the alarm and interlock setpoints and of the screens. |
| 2. Engineering and FAT | Before the shutdown | Templates, bulk loading, PLC and SCADA programming, simulation in IEA for the FAT with Cargill personnel and operator training. |
| 3. Commissioning | Plant shutdown | Start-up of motors, remote I/O and automation, with testing in the field and at the MCC and two teams on 12-hour shifts. |

![Uberlândia Airport](../imgs/Uberlandia-Fotos/aeroporto.jpg)
*Uberlândia Airport*

![Contractor credential](../imgs/Uberlandia-Fotos/prestador-de-servicios.jpg)
*Contractor credential*

![View of the plant](../imgs/Uberlandia-Fotos/planta1.jpg)
*View of the plant*

![Process structures and piping](../imgs/Uberlandia-Fotos/TimePhoto_1.jpg)
*Process structures and piping*

![Automation room](../imgs/Uberlandia-Fotos/TimePhoto_2.jpg)
*Automation room*

![MCC](../imgs/Uberlandia-Fotos/CCM.jpg)
*MCC*

![Work in the MCC room](../imgs/Uberlandia-Fotos/ccm-persona.jpg)
*Work in the MCC room*

![PLC](../imgs/Uberlandia-Fotos/cpl.jpg)
*PLC*

![Plant building at night](../imgs/Uberlandia-Fotos/planta2.jpg)
*Plant building at night*

![Plant at night](../imgs/Uberlandia-Fotos/planta3-logo.jpg)
*Plant at night*

![Tanks at sunset](../imgs/Uberlandia-Fotos/planta4.jpg)
*Tanks at sunset*

![Project team](../imgs/Uberlandia-Fotos/blurred/grupo.jpg)
*Project team*
