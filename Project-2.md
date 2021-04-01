# Project 2 WIP- Victoria Olivieri 

***
## Statement of experience goal
The goal of the project is to capture the essence of someone writing their thoughts down. When the person picks up the pen and starts writing, they clearly have sparked a thought. This thought is portrayed as the yellow light on the Arduino board. Their thoughts are also shown in the form of random digital dots being placed on the JS canvas. I chose yellow/green circles since those colors convey a sense of happiness, optimism, excitement and energy.
***

## Summary descriptive text
When the user picks up the pen, the vibration sensor is activated and the yellow led turns on. As the user continues to write, the canvas will display yellow and green dots. When the user stops using the pen, the dots will stop being randomly placed on the screen.

***

## Narrative, issues, discoveries, results
Originally, I wanted to create a circuit that would take an audio input and determine its frequency to get the note. Then, based on the note it registers, a specific light would turn on. This became a lot more challenging than I originally thought because I had to use a frequency formula to figure out the tones. Then, I decided to change my project to something a bit different. I decided to attach a vibration sensor onto a pen (since my piezo disk vibration sensor broke). When the pen is being used, the yellow light will turn on. This means that the person holding the pen got an idea and decided to write it down. I wanted to use the speed of the vibration to determine if they were writing really fast, then the red led light would turn on. 

***

## Process & result photos and video/s.
I started off by connecting all the LED's to make sure they were useable and then connected the sensor to make sure I could read the data from the serial to understand what happens as the sensor moves.

Photos are in a google drive folder here: 
https://drive.google.com/drive/folders/1l0CXGZaZMm_By1yaDLcfDBk2Z4wpDZT_?usp=sharing

## Code and circuit diagram/schematic
/*
Victoria Olivieri Project 2
When the sensor senses movement, the respective light will turn on

Writing LED project - Arduino Code to turn yellow light on when writing
*/

const int vSensor = 16;

const int ledpin1 = 19; //yellow led

const int ledpin2 = 2; //red led


void setup(){

  pinMode(ledpin1, OUTPUT);

  pinMode(ledpin2, OUTPUT);

  pinMode(vSensor, INPUT); //set vSensor input for vibration

  Serial.begin(9600); //init serial 9600

}
void loop()
{

  long vibration = TP_init();

  delay(50);

  Serial.println(vibration);

  //if the measurement is high, turn on the yellow light (User is writing)

  if (vibration >= 1 && vibration<2000_
{
    digitalWrite(ledpin1, HIGH);

    digitalWrite(ledpin2, LOW);

  }

  else if (vibration > 2000)
  {

    digitalWrite(ledpin2, HIGH);

    digitalWrite(ledpin1, LOW);

  }
  else
{

    digitalWrite(ledpin1, LOW); 

    digitalWrite(ledpin2, LOW);

  }

}


long TP_init()
{

  delay(1);

  long vibration = pulseIn (vSensor, HIGH);  //wait for the pin to get HIGH and returns measurement

  return vibration;

}


//P5.JS Code Link:
https://editor.p5js.org/vickyrose456/sketches/XeIaAjq2m



***

## Citation/s of any inspired-by work and clutch technical references
Information on the disk vibration:
https://osoyoo.com/2018/11/14/arduino-lesson-vibration-sensor-module/