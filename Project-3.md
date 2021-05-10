# Project 3 

***
## Idea:
My original idea for this project is to create a system for people to not get distracted by the TV when they are doing work. I want to use the Arduino to determine if my laptop is on or not by using a light sensor. The sensor wont receive any light when the laptop is shut and when it is open it will. When the laptop is open, that means the user should be doing work and not watching tv. My goal is to be able to turn the tv off when the laptop is open.

My two inputs are going to be a light sensor and an on/off switch. The two outputs I will have are going to be the connection to the tv and 2 lights (green = laptop is open(tv is off), red = standby(laptop is closed, TV is on)

### New Idea:
After a lot of issues trying to connect my arduino to my TV, I decided to go a different route. My new idea for my project is to sense when my cat is in the litter box using a distance sensor. The led lights will have the same concept as the original idea. 

### The 2 inputs for this project are: 
1. The switch to turn the application on/ off.
2. The distance sensor to determine if the cat is in the litter box.
### The 2 outputs are: 
1. The LED lights (red = standby, yellow = the cat is in the litter box). 
2. The output to the html page


## Working on the project:
Setting of the board for the inputs was fairly simple. I ran into an issue when setting up the ambient light sensor at first. The serial would constantly be outputting 1023, but I made an error in the wiring. Once that was fixed, the light sensor worked fine. The brightness of my laptop has to be completely up for the light sensor not to read 0 though. I ran into a lot of issues trying to connect my tv to my arduino through my web server, so I decided to go a different route. Since the kit does not come with an IR reader to replace the tv remote, I decided to connect my arduino to my phone. I started using the blynk application, but needed an esp piece that I did not have, so I could not continue with this idea. Eventually I completely changed it up with my new idea stated above. I was hoping the LED lights would light up the lamp shade a bit more than it did.

## Sources
For help with the light sensor when I was having issues, I took a look at this site: 
https://create.arduino.cc/projecthub/anasdalintakam/ambient-light-sensor-with-arduino-2a0e9d
I also used code from week 12 to connect to my wifi for this project.

## Photos of board/progress
https://drive.google.com/drive/folders/16vO2NGEDdjexkRMFWkg1bPni5CaI5Nj4?usp=sharing

## Code:



//#include "arduino_secrets.h"
/*
  WiFi Web Server

 A simple web server that shows the value of the analog input pins.

 This example is written for a network using WPA encryption. For
 WEP or WPA, change the Wifi.begin() call accordingly.

 Circuit:
 * Analog inputs attached to pins A0 through A5 (optional)

 created 13 July 2010
 by dlf (Metodo2 srl)
 modified 31 May 2012
 by Tom Igoe

 */

#include <SPI.h>
#include <WiFiNINA.h>


// constants won't change. They're used here to set pin numbers:
const int mySwitch = 2;     // switch
const int ledPin1 =  5;      // red led
const int ledPin2 = 6;        //yellow led
const int sensor = A1;      //cat sensor

// variables will change:
int switchState = 0;         // variable for reading the switch status
int sensorState = 0;
float cat;

///////please enter your sensitive data in the Secret tab/arduino_secrets.h
char ssid[] = SECRET_SSID;        // your network SSID (name)
char pass[] = SECRET_PASS;    // your network password (use for WPA, or use as key for WEP)
int keyIndex = 0;                 // your network key Index number (needed only for WEP)

int status = WL_IDLE_STATUS;

WiFiServer server(80);

void setup() {
  // initialize the LED pin as an output: (red)
  pinMode(ledPin1, OUTPUT);
  // initialize the switch pin as an input:
  pinMode(mySwitch, INPUT);
  //cat in box sensor
  pinMode(sensor, INPUT);
  //led 2(yellow)
  pinMode(ledPin2, OUTPUT);
  
  //Initialize serial and wait for port to open:
  Serial.begin(9600);
  while (!Serial) {
    ; // wait for serial port to connect. Needed for native USB port only
  }

  // check for the WiFi module:
  if (WiFi.status() == WL_NO_MODULE) {
    Serial.println("Communication with WiFi module failed!");
    // don't continue
    while (true);
  }

  String fv = WiFi.firmwareVersion();
  if (fv < WIFI_FIRMWARE_LATEST_VERSION) {
    Serial.println("Please upgrade the firmware");
  }

  // attempt to connect to Wifi network:
  while (status != WL_CONNECTED) {
    Serial.print("Attempting to connect to SSID: ");
    Serial.println(ssid);
    // Connect to WPA/WPA2 network. Change this line if using open or WEP network:
    status = WiFi.begin(ssid, pass);

    // wait 10 seconds for connection:
    delay(10000);
  }
  server.begin();
  // you're connected now, so print out the status:
  printWifiStatus();
}


void loop() {
  // read the state of the switch value:
  switchState = digitalRead(mySwitch);
  sensorState = digitalRead(sensor);

  // check if the switch is on. If it is, then the "on" cat turns on (you should be working -> Red cat)
  if (switchState == HIGH) {
    // turn LED on:
    digitalWrite(ledPin1, LOW);

  // get reading for how far cat is
  int cat_val = analogRead(sensor);
  Serial.println(cat_val); //amount of cat being sensed 
  delay(100);

  
  //start the html dialog
  // listen for incoming clients
  WiFiClient client = server.available();
  
  if (client) {
    Serial.println("new client");
    // an http request ends with a blank line
    boolean currentLineIsBlank = true;

while (client.connected()) {
      if (client.available()) {
        char c = client.read();
        Serial.write(c);
        //check if the cat is in the litter box


//if the amount of cat is greater than 400(high), that means the cat is going potty
  //otherwise, the cat is not in the litter box. 
    if(cat_val>400)
    {
      //the cat is in the litter box. Display that on the screen
      digitalWrite(ledPin2, HIGH); 
       // if you've gotten to the end of the line (received a newline
        // character) and the line is blank, the http request has ended,
        // so you can send a reply
        if (c == '\n' && currentLineIsBlank) {
          // send a standard http response header
          client.println("HTTP/1.1 200 OK");
          client.println("Content-Type: text/html");
          client.println("Connection: close");  // the connection will be closed after completion of the response
          client.println("Refresh: 5");  // refresh the page automatically every 5 sec
          client.println();
          client.println("<!DOCTYPE HTML>");
          client.println("<html>");
          // output the value of each analog input pin
          int analogChannel = 15;
          //for (int analogChannel = 0; analogChannel < 6; analogChannel++) {
            int sensorReading = analogRead(analogChannel);
            ///client.print("analog input ");
            //client.print(analogChannel);
            //client.print(" is ");
            //client.print(sensorReading);
            //client.println("<br />");
            if(sensorReading >400)
            {
              client.println("Baloo is in the litter box!");
              }
          //}
          client.println("</html>");
          break;
        }
        if (c == '\n') {
          // you're starting a new line
          currentLineIsBlank = true;
        } else if (c != '\r') {
          // you've gotten a character on the current line
          currentLineIsBlank = false;
        }
      
    }else
    {
      digitalWrite(ledPin2, LOW);
    }

      }//end client available
    }
    // give the web browser time to receive the data
    delay(1);

    // close the connection:
    client.stop();
    Serial.println("client disconnected");
  }
//else the switch is off, turn on standby light. turn off everything else
  } else {
    // turn yellow LED off. Turn the standby red led back on
    digitalWrite(ledPin1, HIGH); 
    digitalWrite(ledPin2, LOW);
  }
 
}


void printWifiStatus() {
  // print the SSID of the network you're attached to:
  Serial.print("SSID: ");
  Serial.println(WiFi.SSID());

  // print your board's IP address:
  IPAddress ip = WiFi.localIP();
  Serial.print("IP Address: ");
  Serial.println(ip);

  // print the received signal strength:
  long rssi = WiFi.RSSI();
  Serial.print("signal strength (RSSI):");
  Serial.print(rssi);
  Serial.println(" dBm");
}


## Taxonomy
### Motivation: 
The motivation for this project was originally to keep the user focused. Personally, I tend to get distracted by the TV when I am doing work on my computer so this project will help stay a bit more focused. After changing my idea, the motivation of this project is to keep up with when my cat uses the litter box. Sometimes, I forget to change it and his poop piles up after a while, so this is a good reminder to clean his litter box.

### Expectations:
The expectation is to go from not cleaning the litter box as often, to always making sure the litter box is clean.

### Time/Speed:
The timing/speed should align with the time that the cat enters the litter box.

### Periodicity:
The program should run constantly while the switch is on so that the user knows each time the cat uses the litter box.  

### Accomplishment:
When the user sees that the cat has entered the litter box, the user knows to clean the box and so a sense of accomplishment would be knowing the litter box is clean for your kitty. 

### Duty
The user will be able to take on their responsibility as a fur parent. When doing work on the computer all day, sometimes I get distracted and don't always clean the litter box. This project will allow me to always be reminded to clean the litter box fulfilling my duty as a pet owner.
