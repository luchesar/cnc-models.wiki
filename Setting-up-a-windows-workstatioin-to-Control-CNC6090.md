Welcome to the cnc-models wiki!
### BIOS config
1. Enable serial port
2. Remove ALL CPU and power optimisations. Power optimisations create micro CPU pauses which leads to the stepper mottors stalling. In order to have smooth stepper motor operation all optimisations must be removed. Stepper motors might stall if the are overloaded as well but that requires a serious load. 
Some know optimisation that must be removed:
    1. Disable C1E
    2. Disable EIST
    3. Refs
        * https://droidrant.com/how-do-i-turn-off-c1e-in-bios/
        * https://www.thomas-krenn.com/en/wiki/Disable_CPU_Power_Saving_Management_in_BIOS


### Mach 3