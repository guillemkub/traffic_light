# traffic_light
This project use FPGA conected with external button. When it is pressed an external pulse is detected and the state of teh traffick light changes to green during the time defined in the firmware. When this time is elapsed, the hardware change to RED state.

Architecture:
    - Vivado: Contains the hardware part of the project
    - Firmware: Contains the software part of the project

IP blocks:
    - Processor: Zynq Z7
    - GPIO: AXI GPIO
    - Timers: AXi Timers
    - RAM: Block memory Generator & AXI BRAM controller
    - UART: AXI Uart 

The IPs will communicate in AXI Lite because Vivado allows an easy use of it.
The project will work at 125MHz using the internal clock of the Arty Z7.
Anyway, if it is necessary, clock wizar may be added to adapt this signal for further requirements.

