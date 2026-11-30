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
Detailed usage can be found on the [CAPyLE webpages](http://pjworsley.github.io/capyle/).

See below for a quickstart guide:

1. `git clone https://github.com/owenwiliams/forest-fire-sim.git [target-directory]`
2. `cd [target-directory]`
3. Execute main.py either by:
    * `run.bat` / `run.sh`
    * `python main.py`
4. Use the menu bar to select File -> Open. This will open in the folder `./ca_descriptions`.
5. Open the file `FFsim_2d.py`
6. The main GUI elements will now load
7. Run the CA with your parameters by clicking the bottom left button 'Apply configuration & run CA'
8. The progress bar will appear as the CA is run
9. After the CA has been run, use the playback controls at the top and the slider at the bottom to run through the simulation.
10. You may save an image of the currently displayed output using the 'Take screenshot' button

## Acknowledgements
Special thanks to Dr Dawn Walker for proposing and supervising this project.

Also thanks to the COM2005 2016/2017 cohort for being the guinea-pigs!

## Licence
CAPyLE is licensed under a BSD licence, the terms of which can be found in the LICENCE file.

Copyright 2017 Peter Worsley