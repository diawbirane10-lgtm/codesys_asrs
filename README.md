# QUADRA 10 AS/RS: Automated Mould Change

CODESYS programs for an automated storage and retrieval system (AS/RS) that changes the moulds of a QUADRA 10 press. Final-year project at Menara Préfa, Marrakech, 2026.

[Interactive functional sequence](https://b-diaw.com/experience/quadra-asrs)

| Folder | Content |
|---|---|
| [`Project_ASRS_CodeSYS`](Project_ASRS_CodeSYS) | Structured Text source: safety, homing, main cycle, X and Z axes, rotation, satellite, RFID, press interface, HMI logic and fault injection |
| [`RLI_Presse`](RLI_Presse) | Standalone CODESYS project that tests the data exchange between the AS/RS and the press, with its own [README](RLI_Presse/README.md) |

## Run

Install CODESYS V3.5 SP22, then follow the [simulation guide](Project_ASRS_CodeSYS/20_GUIDE_SIMULATION_CODESYS.txt) (French). It gives the import order of the `.st` files and the values to force for a full mould change.

## Limits

Simulation only. The press exchange bench is not yet connected to the main cycle, and nothing has been validated on the press or on a physical fieldbus.

## Author

Birane DIAW · [b-diaw.com](https://b-diaw.com/)
