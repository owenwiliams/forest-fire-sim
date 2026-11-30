# Forest Fire Simulation

`ca_descriptions/FFsim_2d.py` is a 2D cellular simulation, built on CAPyLE, that models a wildfire spreading across a 40x40 terrain map (`maps/town_map.txt`). Each generation is 9 minutes of simulated time.

- **Terrain:** each cell is canyon, chaparral, forest, lake, town or a hazard. Each fuel type has its own chance of catching fire and its own burn duration.
- **Fire spread:** a cell's chance of igniting rises with the number of burning neighbours. That count is weighted by wind direction and speed, and reduced by nearby lakes. A burning cell becomes smouldering after 3 hours and burns out once its timer runs down.
- **Ignition:** the fire starts next to either the power plant or the incinerator.
- **Water drops:** up to 8 tiles can be marked for water. Chosen tiles turn wet for 6–12 hours instead of catching fire, then revert to its original terrain.
- **Output:** after the run, the script prints how many generations and roughly how many hours the fire took to reach the town.

Wind, ignition point, water layout and the other parameters are set in the configuration block at the top of the file.

## Installation
The installation guide for CAPyLE can be found on the [CAPyLE webpages](http://pjworsley.github.io/capyle/installationguide.html)

## Usage
See below for a quickstart guide:

1. Execute main.py to run CAPyle either by:
    * `run.bat` / `run.sh`
    * `python main.py`
2. Use the menu bar to select File -> Open. This will open in the folder `./ca_descriptions`.
3. Open the forest fire simulation file;
    * `FFsim_2d.py`
4. The program overrides the main GUI, all of the appropriate variables are accessible at the top of the file to adjust as necessary
5. Once variables are set, run the CA by clicking the bottom left button 'Apply configuration & run CA'
6. The progress bar will appear as the CA is run
7. After the CA has been run, use the playback controls at the top and the slider at the bottom to run through the simulation.
8. You may save an image of the currently displayed output using the 'Take screenshot' button

## Configuration Variables
Below are the variables which can be changed in order to simulate differently

- `map_path`: the path for the map file
- `IGNITION`: the origin point of the simulated fire, `"I"` for incinerator, `"P"` for power plant
- `WIND_FROM`: cardinal direction the wind comes from
- `WIND_SPEED`: the power of the wind, speed in m/s
- `WIND_SPEED_FACTOR` and `WIND_DIRECTION_FACTOR`: used in the calculation for wind effect
- `GENERATIONS`: the number of generations simulated when the program is run
- `HOURS_PER_GEN`: used to convert generations into real time, tied to the burn times
- `MAX_WATER_TILES`: the water budget, caps the amount of water tiles
- `water_tiles`: which tiles will be set as wet when the fire reaches them 
