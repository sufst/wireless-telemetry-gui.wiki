# 1. Introduction 

The purpose of this repository is to contain all code for the team's Wireless Telemetry front-end GUI application. This is entirely focused on the new version of the software (version 2). For reference the first version of the wireless telemetry GUI that was written in Python can be viewed [here](https://github.com/sufst/legacy-wireless-gui). (Please note that the linked repo is no longer maintained.)

This project is going to be designed in a way that is as least dependent on the back-end server as possible. This way any further developments on the back-end server won't and shouldn't affect the operation of the front-end system.

The back-end intermediate server that powers the GUI system can be found in this [link](https://github.com/sufst/intermediate-server/). 

# 2. What this Wiki Covers 

_Further into the future this Wiki page is designed to contain all information needed about the front-end GUI system._
_As development on the project continues these pages are going to be populated with relevant topics regarding the understand and methodology behind the system's development. The main purpose of this wiki is to help current and future members of the GUI project get an understanding in the development of the project._

# 3. Connecting to the Back-End Server

The intermediate back-end server used to power this GUI application uses Raw TCP Sockets to establish a continuous connection between other instances like the Car XBee and the GUI. More information on how these are structured can be found [here](https://github.com/sufst/intermediate-server/wiki/Telemetry-Protocol). 

To get all the data coming from the server, the front-end GUI client will need to connect to it using a TCP Socket connection. A simple example for this using JavaScript & Node.JS is written below.

### First Steps

To connect to server and receive TCP Sockets from Node.JS we must use the built-in node library `net`. It is important to mention here that Raw TCP Sockets are NOT available in modern browsers. This means this library can only be used from the command-line and not from within a browser environment.  

To start, make sure you have node installed in your computer. If not you can download it using [this](https://nodejs.org/en/) link. Then inside a folder of your choice initiate a new node project using `npm init -y`. Then inside that folder create a new file named `index.js`.

The steps required for the back-end server to send data to the front-end are the following: 

### 1. Starting the Back-end Server 

Follow the steps outlined [here](https://github.com/sufst/intermediate-server#3-building--running) to download the back-end server source code and install all required dependencies with `pip`. 

Then open a terminal window and start the `main.py` file. On a new terminal window or tab and while `main.py` is running start the `car_emualator.py` file. 

At this moment you should see a bunch of frames being logged in the terminal windows. 

### 2. Connect to it using `net`.

Open the `index.js` file you created and paste in the following code: 

```javascript
const net = require('net');

const port = 19900;
const host = 'localhost';

const aipdu = {
    "1": 1,
    "2": 1,
    "3": 23,
    "5": 3,
    "6": 10000,
    "7": "GUI"
};


const client = new net.Socket();

client.connect({ port: port, host: host }, function () {
    // If there is no error, the server has accepted the request and created a new 
    // socket dedicated to us.
    console.log(`TCP connection established with the server`);
    // The client can now send data to the server by writing to its socket.

    var buf = Buffer.from(JSON.stringify(aipdu));

    client.write(buf, function () {
        console.log("Sending AIPDU To Socket....");
    });
});

client.on('data', function (chunk) {
    console.log(`Data received from the server: ${chunk.toString()}.`);

    // Request an end to the connection after the data has been received.
    //client.end();
});
```

Here we connect to the Socket server on `localhost` and port `19900` using a TCP connection. Upon successful connection we send a AIPDU to the server outlining the type of client our application is - in this case GUI - with some other important information that the server needs before being able to send data back to us. The format of the AIPDU can be found in the back-end repo's wiki [here](https://github.com/sufst/intermediate-server/wiki/Telemetry-Protocol). 

### 3. Run it using Node.

You should now be able to run this node file from your terminal using `node index.js`. If everything worked you should see the Raw Socket data coming from the back-end server being printed into the console.

