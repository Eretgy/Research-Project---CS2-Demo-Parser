# CS2 Response Inhibition Analsyer - Go/No-Go Task
A program for studying response inhibition in Counter-Strike 2 demos through the lens of the go/no-go paradigm. Parses pro-match .dem files and studies the effects of contextual elements on response inhibition in Counter-Strike 2. Specificially looking at the flashbang as the stimulus that maps onto the go/no-go paradigm.

Built as part of a University of Twente bachelor thesis (2026) on shooting response inhibition in CS2, with the professional player Robin "ropz" Kool as the focal case study across 80 demo files (75 maps from 27 professional series).

## Start-Up
Each jupyter notebook is their own parser tasked with studying an single element of the study. Each notebook requires a jupyter kernel, the programs were written using Python 3.13.0. The parsers were designed for analysing individual players, not mulitple players or a entire professional CS2 team.

The folder `CS2_Demos` holds the Counter-Strike 2 demos used for the parsers. For the parsers to work there must be `.dem` Counter-Strike 2 demo files in the folder. The dataset used can be found here: www.kaggle.com/datasets/emuradli/counter-strike-2-vitality-demos. The folder itself is empty allowing you to experiment and test the parsers with different demos.

When running the parsers, first execute `SRQ2.ipynb` until the header "Commision Error Rates". Afterwards, execute the other five parsers. Once those parsers have been executed, you can then execute the rest of `SRQ2.ipynb`. If you would like to anaylse different players/demos, there are comments in `SRQ2.ipynb` that will instructe you on what to change in the code.

## File-by-File Overview
What each file does, in roughly the order data flows through the app.

### Parsers
| File  | Role |
| ------------- |:-------------:|
| `SRQ2.ipynb`      | The main notebook that parses the demo files themself. Also conducts the response inhibition analysis, which includes commission error rates and reaction times     |
| `economy_diff_parser.ipynb`      | Notebook that parses the demo files based on the economic difference between the teams     |
| `flash_duration_parser.ipynb`      | Notebook that parses the demo files based on the length of the flashbang effect     |
| `indi_eco_parser.ipynb`      | Notebook that parses the demo files based on a player's individual economic balance     |
| `team_eco_parser.ipynb`      | Notebook that parses the demo files based on the player's team economic balance     |
| `weapon_parser.ipynb`      | Notebook that parses the demo files based on the weapon they currently hold     |

### Folders
| Folder  | Role |
| ------------- |:-------------:|
| `CS2_demos`     | Contains the `.dem` CS2 demo files that will analysed by the parsers     |
| `Graphs`      | Contains the figures created by `SRQ2.ipynb`     |
| `Parsed_Files`      | Contains the `.dem` CS2 demo files after they have been parsed. Note: The folder is currently not on the repo page, as it will be created by `SRQ2.ipynb` when executed    |
