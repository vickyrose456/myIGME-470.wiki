# Statement of experience goal
The Goal of this project is to get the user to keep wanting to go back and turn the light off. The blinking will attract them, and then once they start to play, they wont be able to stop. 

# Summary descriptive text
The lights will be blinking until a button is pressed. Once a button has been pressed, a second will go by and the interaction will begin. A random light will keep blinking until the correct button is pushed. 

# Narrative, issues, discoveries, results
I once again had issues figuring out which wire should be placed in which port and so on. I discovered that there is a function that can choose a random pin, although I did not use it for this project. 

#Process & result photos and video/s. Any video (with title and credits) should be linked and embedded in the blog post.

#circuit diagram/schematic

#citation/s of any inspired-by work and clutch technical references

#Code
/*
  Button

  Turns on and off a light emitting diode(LED) connected to digital pin 13,
  when pressing a pushbutton attached to pin 2.

  The circuit:
  - LED attached from pin 13 to ground
  - pushbutton attached to pin 2 from +5V
  - 10K resistor attached to pin 2 from ground

  - Note: on most Arduinos there is already an LED on the board
    attached to pin 13.

  created 2005
  by DojoDave <http://www.0j0.org>
  modified 30 Aug 2011
  by Tom Igoe

  This example code is in the public domain.

  http://www.arduino.cc/en/Tutorial/Button
*/

// constants won't change. They're used here to set pin numbers:
const int buttonPin1 = 2;     // the number of the pushbutton pin
const int ledPin1 =  5;      // the number of the LED pin
const int ledPin2 = 6;       // the number of the LED pin
const int buttonPin2 = 19;    // the number of the pushbutton pin

// variables will change:
int button1State = 0;         // variable for reading the pushbutton status
int button2State = 0;
//initalize a random number 
int randNum = 0;

void setup() {
  // initialize the LED pin as an output:
  pinMode(ledPin1, OUTPUT);
  // initialize the pushbutton pin as an input:
  pinMode(buttonPin1, INPUT);
  //sensor button
  pinMode(buttonPin2, INPUT);
  //led 2
  pinMode(ledPin2, OUTPUT);


  
}

void loop() {
  // read the state of the pushbutton value:
  button1State = digitalRead(buttonPin1);
  button2State = digitalRead(buttonPin2);
  //get random number to determine which light comes on
  randNum = random(1,10);


  //make the lights blink until button is pressed
  while(button2State == LOW || button1State == LOW)
  {
    digitalWrite(ledPin1, HIGH);
    delay(100);
    digitalWrite(ledPin1,LOW);
    delay(100);
    digitalWrite(ledPin2, HIGH);
    delay(100);
    digitalWrite(ledPin2,LOW);
    delay(100);
  }
  //turn the lights off and wait a sec
  digitalWrite(ledPin1, LOW);
  digitalWrite(ledPin2,LOW);
  delay(2000);

  while(true)
  {
    //if random number is less than 5, make the white light blink until the white button is pushed
    if(randNum < 5)
    {
      while(button1State == LOW)
      {
        digitalWrite(ledPin1, HIGH);
        delay(100);
        digitalWrite(ledPin1,LOW);
        delay(100);
      }
      digitalWrite(ledPin1, LOW);
      delay(2000);
      randNum = random(1,10);
    }
    //if the random number is greater than/equal to 5, make the green light turn on until the red button is pushed.  
    if(randNum >= 5)
    {
      while(button2State == LOW)
      {
        digitalWrite(ledPin2, HIGH);
        delay(100);
        digitalWrite(ledPin2,LOW);
        delay(100);
      }
      digitalWrite(ledPin2,LOW);
      delay(2000);
      randNum = random(1,10);
    }  
  }



  // check if the pushbutton is pressed. If it is, the buttonState is HIGH:
  if (button1State == HIGH) {
    // turn LED on:
    digitalWrite(ledPin1, HIGH);
  } else {
    // turn LED off:
    digitalWrite(ledPin1, LOW);
  }

  // check if the pushbutton is pressed. If it is, the buttonState is HIGH:
  if (button2State == HIGH) {
    // turn LED on:
    digitalWrite(ledPin2, HIGH);
  } else {
    // turn LED off:
    digitalWrite(ledPin2, LOW);
  }
}