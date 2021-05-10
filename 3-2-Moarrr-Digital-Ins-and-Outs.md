# What I wanted to do/What I did:
I wanted to create a board that had a touch sensor, a red light, a switch and a blue light. When the touch sensor was touched, the red light would turn on. Then when the switch was on, the blue light was turned on. I have successfully linked these inputs with the specified output.

# Discoveries/Confusions
It was challenging at some points on where to plug things in to get the Arduino to be functional. I had a problem with my wire, so I also had some trouble knowing if the code was working. Once I got a new wire to plug in my Arduino I had more success. The main confusion was knowing which input/output belonged to which number port. Another confusion that I had was after I set up everything and got the ports completed, If the switch was turned off, then the sensor would not work and the Arduino would disconnect. 

# Code:

// constants won't change. They're used here to set pin numbers:
const int buttonPin1 = 2;     // the number of the pushbutton pin
const int ledPin1 =  5;      // the number of the LED pin
const int ledPin2 = 17;
const int sensor = 19;

// variables will change:
int buttonState = 0;         // variable for reading the pushbutton status
int sensorState = 0;

void setup() {
  // initialize the LED pin as an output:
  pinMode(ledPin1, OUTPUT);
  // initialize the pushbutton pin as an input:
  pinMode(buttonPin1, INPUT);
  //sensor button
  pinMode(sensor, INPUT);
  //led 2
  pinMode(ledPin2, OUTPUT);
}

void loop() {
  // read the state of the pushbutton value:
  buttonState = digitalRead(buttonPin1);
  sensorState = digitalRead(sensor);

  // check if the pushbutton is pressed. If it is, the buttonState is HIGH:
  if (buttonState == HIGH) {
    // turn LED on:
    digitalWrite(ledPin1, HIGH);
  } else {
    // turn LED off:
    digitalWrite(ledPin1, LOW);
  }

  // check if the pushbutton is pressed. If it is, the buttonState is HIGH:
  if (sensorState == HIGH) {
    // turn LED on:
    digitalWrite(ledPin2, HIGH);
  } else {
    // turn LED off:
    digitalWrite(ledPin2, LOW);
  }
}
# Images:

Switch with blue light. (Before I got new wires)
![](https://drive.google.com/file/d/1IuAbzvoKZzI7gKRax9L16WF7OuTB25iT/view?usp=sharing)
https://drive.google.com/file/d/1IuAbzvoKZzI7gKRax9L16WF7OuTB25iT/view?usp=sharing


Board with all aspects:
https://drive.google.com/drive/folders/1JC0uqyuaM0ntX9a47QoF0u1BmhgF0QfJ?usp=sharing