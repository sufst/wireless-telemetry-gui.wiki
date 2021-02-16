# 1. Introduction 

The purpose of this repository is to contain all code for the team's Wireless Telemetry front-end GUI application. This is entirely focused on the new version of the software (version 2). For reference the first version of the wireless telemetry GUI that was written in Python can be viewed [here](https://github.com/sufst/legacy-wireless-gui). (Please note that the linked repo is no longer maintained.)

This project is going to be designed in a way that is as least dependent on the back-end server as possible. This way any further developments on the back-end server won't and shouldn't affect the operation of the front-end system.

The back-end intermediate server that powers the GUI system can be found in this [link](https://github.com/sufst/intermediate-server/). 

# 2. What this Wiki Covers 

**Note:**

The current implementation of the back-end server returns the PDUs in JSON using an integer as the key for each of the fields. (Example: speed is returned with the key 12, RPM with the key 5 etc...). To make things easier a cheat-sheet is included in `parser.js` that lists the name of each field as explained in the backend server wiki with the corresponding integer that it's returned as. 


# 3. Building & Running 

First make sure you have have `git` and `Node.js` installed on your machine. You can download `git` from [here](https://git-scm.com/downloads), and `Node.js` from [here](https://nodejs.org/en/). 

To build and run the GUI application follow the steps outlined below: 
1. Clone the `react-electron` branch of this repo using `https://github.com/sufst/wireless-telemetry-gui.git`
2. Open the folder in a Terminal window. 
3. Enter the `app` folder with `cd app`.
4. Run `npm install` to install all needed dependencies 
5. Run `npm run start`. 

To connect to the back-end server follow the steps outlined in the corresponding repo [here](https://github.com/sufst/intermediate-server#3-building--running) and run `main.py` together with `car_emulator.py`. At this point you should see raw packets being output on terminal window. 

_Note: If you run the backend server after you start the GUI app, you will need to restart the GUI for it to show up_






