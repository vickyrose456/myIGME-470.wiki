# Project 2 WIP- Victoria Olivieri 

***
## Statement of experience goal

***

## Summary descriptive text

## Narrative, issues, discoveries, results
Originally, I wanted to create a circuit that would take an audio input and determine its frequency to get the note. Then, based on the note it registers, a specific light would turn on. This became a lot more challenging than I originally thought because I had to use a frequency formula to figure out the tones. Then, I decided to change my project to something a bit different. I decided to attach a vibration sensor onto a pen. When the pen is being used, the yellow light will turn on. This means that the person holding the pen got an idea and decided to write it down. When the pen is not in use, a white led will be on. I wanted to use the speed of the vibration to determine if they were writing really fast, then the red led light would turn on. 

***

## Process & result photos and video/s.
I started off by connecting all the LED's to make sure they were useable and then connected the sensor to make sure I could read the data from the serial to understand what happens as the sensor moves.

Photos are in a google drive folder here: 
https://drive.google.com/drive/folders/1l0CXGZaZMm_By1yaDLcfDBk2Z4wpDZT_?usp=sharing

## Code and circuit diagram/schematic
/*
Victoria Olivieri Project 2
When the sensor senses movement, the respective light will turn on
*/
const int vibr_Pin = 16;
const int ledpin1 = 19; //yellow led
const int ledpin2 = 2; //red led
const int ledpin3 = 17;//white led

void setup(){
  pinMode(ledpin1, OUTPUT);
  pinMode(ledpin2, OUTPUT);
  pinMode(ledpin3, OUTPUT);
  pinMode(vibr_Pin, INPUT); //set vibr_Pin input for measurment
  Serial.begin(9600); //init serial 9600
}
void loop(){
  long measurement = TP_init();
  delay(50);
  Serial.println(measurement);
  //if the measurement is high, turn on the yellow light (User is writing)
  if (measurement > 1){
    digitalWrite(ledpin1, HIGH);
    digitalWrite(ledpin2, LOW);
    digitalWrite(ledpin3, LOW);
  }
  else if (measurement > 2000)
  {
    digitalWrite(ledpin2, HIGH);
    digitalWrite(ledpin1, LOW);
    digitalWrite(ledpin3, LOW);
  }
  else{
    digitalWrite(ledpin1, LOW); 
  }
}

long TP_init(){
  delay(10);
  long measurement = pulseIn (vibr_Pin, HIGH);  //wait for the pin to get HIGH and returns measurement
  return measurement;
}

***

## Citation/s of any inspired-by work and clutch technical references
Information on the disk vibration:
https://learn.sparkfun.com/tutorials/piezo-vibration-sensor-hookup-guide/all