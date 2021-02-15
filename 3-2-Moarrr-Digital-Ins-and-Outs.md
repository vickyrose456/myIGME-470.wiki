# What I wanted to do/What I did:
I wanted to create a board that had a touch sensor, a red light, a switch and a blue light. When the touch sensor was touched, the red light would turn on. Then when the switch was on, so was the blue light.

# Discoveries/Confusions
It was challenging at some points on where to plug things in to get the Arduino to be functional. I had a problem with my wire, so I also had some trouble knowing if the code was working. 

#Code:

// constants won't change. They're used here to set pin numbers:
const int buttonPin = 2;     // the number of the pushbutton pin
const int ledPin =  5;      // the number of the LED pin

// variables will change:
int buttonState = 0;         // variable for reading the pushbutton status

void setup() {
  // initialize the LED pin as an output:
  pinMode(ledPin, OUTPUT);
  // initialize the pushbutton pin as an input:
  pinMode(buttonPin, INPUT);
}

void loop() {
  // read the state of the pushbutton value:
  buttonState = digitalRead(buttonPin);

  // check if the pushbutton is pressed. If it is, the buttonState is HIGH:
  if (buttonState == HIGH) {
    // turn LED on:
    digitalWrite(ledPin, HIGH);
  } else {
    // turn LED off:
    digitalWrite(ledPin, LOW);
  }
}

#Image:

Switch with blue light.
![](https://drive.google.com/file/d/1IuAbzvoKZzI7gKRax9L16WF7OuTB25iT/view?usp=sharing)
https://drive.google.com/file/d/1IuAbzvoKZzI7gKRax9L16WF7OuTB25iT/view?usp=sharing