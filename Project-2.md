# Project 2 - Victoria Olivieri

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
const int ledpin1 = 17; //White LED

const int ledpin2 =  19;      //Yellow LED

const int ledpin3 = 2;  //Red LED

const int vSensor = 16;


// the setup function runs once when you press reset or power the board
void setup() 
{
  // initialize digital pin LED_BUILTIN as an output.

  pinMode(LED_BUILTIN, OUTPUT);

  int sensorReading = 0;

  int ledState = LOW;

  Serial.begin(9600);
}
// the loop function runs over and over again forever

void loop() {   
                   // wait for a second
  digitalWrite(ledpin1, HIGH);   // turn the LED on (HIGH is the voltage level)

  digitalWrite(ledpin2, HIGH);   // turn the LED on (HIGH is the voltage level)

 digitalWrite(ledpin3, HIGH);

 Serial.println(analogRead(vSensor));

}

## Citation/s of any inspired-by work and clutch technical references