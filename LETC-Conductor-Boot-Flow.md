This page details the LETC/Conductor boot flow.

# Explanation

# Timing Diagram

![wavedrom](https://github.com/angry-goose-initiative/wiki/assets/40674968/db4aa0fe-e968-4ed0-9716-278f4383c5fc)

## Software State Legend

### Conductor CLI

|Letter|State Description|
|-|-|
|A|Wait for CLI and handshake|
|B|Wait for ARM to perform init, printing status as we go. May require input from user to specify files to load for example.|
|C|"Running mode" state with relevant commands now accepted.|

### Conductor ARM

|Letter|State Description|
|-|-|
|A|Wait for CLI and handshake|
|B|Configure NON-PS-PL peripherals and controllers, and the PL itself. Also program DRAM.|
|C|Start PL clock and assert PL reset.|
|D|Configure PS-PL interfaces, including AXI|
|E|De-assert PL reset|
|F|"Running mode"|