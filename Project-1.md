# Statement of experience goal
The Goal of this project is to get the user to keep wanting to go back and turn the light off. The blinking will attract them, and then once they start to play, they wont be able to stop. 

# Summary descriptive text
The lights will be blinking until a button is pressed. Once a button has been pressed, a second will go by and the interaction will begin. A random light will keep blinking until the correct button is pushed. 

# Narrative, issues, discoveries, results
Once I had all of the wires, buttons and LED's connected to the board, I had a hard time figuring out how to make the LED's stop blinking when a button was pushed. I am still having  difficulties getting the code right so that the LED stops blinking when pressed and then one continues to blink until the correct button is pushed.

# Process & result photos and video/s. Any video (with title and credits) should be linked and embedded in the blog post.
https://drive.google.com/drive/u/2/folders/1iCf1DQZftRcakvL51QFC7hfyZPQcj792

# citation/s of any inspired-by work and clutch technical references

# Code



// constants won't change. They're used here to set pin numbers:
const int buttonPin1 = 2;     // the number of the pushbutton pin
const int ledPin1 =  5;      // the number of the LED pin
const int ledPin2 = 6;
const int buttonPin2 = 19;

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
  while(button1State == LOW || button2State == LOW)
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
    
  if(button1State == HIGH || button2State == HIGH)
  {
    //turn the lights off and wait a sec
    digitalWrite(ledPin1, LOW);
    digitalWrite(ledPin2,LOW);
    //if random number is less than 5, make the white light blink until the white button is pushed
    if(randNum < 5)
    {
        digitalWrite(ledPin1, HIGH);
        delay(100);
        digitalWrite(ledPin1,LOW);
        delay(100);
      if(button1State == HIGH)
      {
        digitalWrite(ledPin1,LOW);
        delay(2000);
        randNum = random(1,10);
    }
    }else
    {
        digitalWrite(ledPin2, HIGH);
        delay(100);
        digitalWrite(ledPin2,LOW);
        delay(100);
      if(button2State == HIGH)
      {
        digitalWrite(ledPin2,LOW);
      delay(2000);
      randNum = random(1,10);
        }
      
      }

  } 
    
}