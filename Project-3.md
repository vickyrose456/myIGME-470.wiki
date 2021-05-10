# Project 3 - Experience Taxonomy

***
## Idea:
My original idea for this project is to create a system for people to not get distracted by the TV when they are doing work. I want to use the Arduino to determine if my laptop is on or not by using a light sensor. The sensor wont receive any light when the laptop is shut and when it is open it will. When the laptop is open, that means the user should be doing work and not watching tv. My goal is to be able to turn the tv off when the laptop is open.

### New Idea:
After a lot of issues trying to connect my arduino to my TV, I decided to go a different route. My new idea for my project is to sense when my cat is in the litter box using a distance sensor. The led lights will have the same concept as the original idea. 

My two inputs are going to be a light sensor and an on/off switch. The two outputs I will have are going to be the connection to the tv and 2 lights (green = laptop is open(tv is off), red = standby(laptop is closed, TV is on)


## Working on the project:
Setting of the board for the inputs was fairly simple. I ran into an issue when setting up the ambient light sensor at first. The serial would constantly be outputting 1023, but I made an error in the wiring. Once that was fixed, the light sensor worked fine. The brightness of my laptop has to be completely up for the light sensor not to read 0 though. I ran into a lot of issues trying to connect my tv to my arduino through my web server, so I decided to go a different route. Since the kit does not come with an IR reader to replace the tv remote, I decided to connect my arduino to my phone. I started using the blynk application, but needed an esp piece that I did not have, so I could not continue with this idea. Eventually I completely changed it up with my new idea stated above. 

## Sources
For help with the light sensor when I was having issues, I took a look at this site: 
https://create.arduino.cc/projecthub/anasdalintakam/ambient-light-sensor-with-arduino-2a0e9d
I also used code from week 12 to connect to my wifi for this project.

## Photos of board/progress
https://drive.google.com/drive/folders/16vO2NGEDdjexkRMFWkg1bPni5CaI5Nj4?usp=sharing

## Code:



// constants won't change. They're used here to set pin numbers:
const int mySwitch = 2;     // switch
const int ledPin1 =  5;      // red led
const int ledPin2 = 6;        //yellow led
const int sensor = A1;      //cat sensor

// variables will change:
int switchState = 0;         // variable for reading the switch status
int sensorState = 0;
float cat;
boolean catPoop = false;

void setup() {
  // initialize the LED pin as an output:
  pinMode(ledPin1, OUTPUT);
  // initialize the switch pin as an input:
  pinMode(mySwitch, INPUT);
  //cat sensor
  pinMode(sensor, INPUT);
  //led 2
  pinMode(ledPin2, OUTPUT);
  Serial.begin(9600);
}

void loop() {
  // read the state of the switch value:
  switchState = digitalRead(mySwitch);
  sensorState = digitalRead(sensor);

  // check if the switch is on. If it is, then the "on" cat turns on (you should be working -> Red cat)
  if (switchState == HIGH) {
    // turn LED on:
    digitalWrite(ledPin1, LOW);
    //digitalWrite(ledPin2, LOW);
  //if the switch is on check for sensor read

  // check if the cat sensor is seeing cat. If it is, turn on/off tv accordingly
  int cat_val = analogRead(sensor);
  Serial.println(cat_val); //amount of cat being sensed 
  delay(100);

  //if the amount of cat is 0-5(very minimal), that means the laptop is shut and the tv can be turned on
  //otherwise, the tv will be turned off if it is on. 
    if(cat_val>400)
    {
      //the cat is in the litter box. Display that on the screen
      digitalWrite(ledPin2, HIGH); 
    }else
    {
      digitalWrite(ledPin2, LOW);
    }
  } else {
    // turn yellow LED off. Turn the standby red led back on
    digitalWrite(ledPin1, HIGH); 
    digitalWrite(ledPin2, LOW);
  }

  

  
}

## Taxonomy
### Motivation: 
The motivation for this project is to keep the user focused. Personally, I tend to get distracted by the TV when I am doing work on my computer so this project will help stay a bit more focused. 
### Accomplishment:
This one is self-explanatory. The sense of accomplishment comes with the fact that the user will be able to lose TV as a distraction when doing work.
### Duty
The user will be able to take on their responsibility as a student, or any profession that works with a laptop. Without the distraction of Tv, one is able to focus all their energy into the work that they should be completing instead.
###