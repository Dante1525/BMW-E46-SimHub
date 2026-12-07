# BMW E46 SimHub

SimHub custom protocol implementation for controlling a BMW E46 instrument cluster via CAN-Bus and K-Bus.

This project includes the full set of Arduino headers and the main DisplayClientV2.ino sketch used with SimHub for real-time telemetry display on the E46 cluster, including RPM, speed, temperature, lights, warnings, and more.

## Key Files
- `SHCustomProtocol.h` - Main custom protocol logic for game data processing (ETS2, pCars, ACC, BeamNG, etc.)
- `DisplayClientV2.ino` - Main sketch
- Various SH*.h files for hardware modules (displays, motors, LEDs, buttons, etc.)

Based on community projects for SimHub + BMW E46 cluster integration.
