# Statement of experience goal
The Goal of this project is to get the user to keep wanting to go back and turn the light off. The blinking will attract them, and then once they start to play, they wont be able to stop. 

# Summary descriptive text
The lights will be blinking until a button is pressed. Once a button has been pressed, 2 seconds will go by and the interaction will begin. A random light will keep blinking until the correct button is pushed. Once you click the button that corresponds to the light, you get a point. Once you get 5 points, you win and the game will start over. To show that you won, the lights will stay on for a few seconds and then start blinking again.

# Narrative, issues, discoveries, results
Once I had all of the wires, buttons and LED's connected to the board, I had a hard time figuring out how to make the LED's stop blinking when a button was pushed. Eventually, I figured out my problem was my wiring.

# Process & result photos and video/s. Any video (with title and credits) should be linked and embedded in the blog post.
https://drive.google.com/drive/u/2/folders/1iCf1DQZftRcakvL51QFC7hfyZPQcj792


# Code

// constants won't change. They're used here to set pin numbers:
const int buttonPin1 = 2;     // the number of the pushbutton pin
const int ledPin1 =  5;      // the number of the LED pin
const int ledPin2 = 17;
const int buttonPin2 = 21;

// variables will change:
int button1State = 0;         // variable for reading the pushbutton status
int button2State = 0;
//initalize a random number to determine light to turn on
int randNum = 0;
//num for the switch statement
int num = 1;
//win 5 times, then you win game
int wins = 0;


void setup() {
  // initialize the LED pin 1 as an output:
  pinMode(ledPin1, OUTPUT);
  // initialize the pushbutton 1 pin as an input:
  pinMode(buttonPin1, INPUT);
  // initialize the pushbutton 2 pin as an input:
  pinMode(buttonPin2, INPUT);
  // initialize the LED pin 2 as an output:
  pinMode(ledPin2, OUTPUT);

}

void loop() {
  // read the state of the pushbutton value:
  button1State = digitalRead(buttonPin1);
  button2State = digitalRead(buttonPin2);
  //get random number to determine which light comes on
  randNum = random(1,3);
  
  //make the lights blink until button is pressed
  switch(num)
  {
    case 1:
    {
      //blink the lights until button is pressed
    digitalWrite(ledPin2, HIGH);
    delay(50);
    digitalWrite(ledPin1, HIGH);
    delay(50);
    digitalWrite(ledPin2,LOW);
    delay(50);
    digitalWrite(ledPin1,LOW);
    delay(50);
    if(button1State == HIGH || button2State==HIGH)
    {
      num = 2;
      break;
    }
    else{num = 1;}
      break;
    }
    case 2:
    {
      if(wins == 5)
      {num = 4;
      break;}
      if(randNum == 1)
      {
        //make led 1 blink until button is pressed
        digitalWrite(ledPin1, HIGH);
        delay(100);
        digitalWrite(ledPin1,LOW);
        delay(50);
        if(button1State == HIGH)
        {
          digitalWrite(ledPin1,LOW);
          delay(1000);
          num = 2;
          wins++;
          break;
        }
      }else
      {
        num = 3;
      }
        break;
      }
      
      break;
     case 3:
     {
      if(wins == 5)
      {num = 4;
      break;}
        if(randNum == 2)
      {
        //make led 2 blink until button is pressed
        digitalWrite(ledPin2, HIGH);
        delay(100);
        digitalWrite(ledPin2,LOW);
        delay(50);
        if(button2State == HIGH)
        {
          digitalWrite(ledPin2,LOW);
          delay(1000);
          wins++;
          num = 2;
          break;
        }
      }else
      {
        num = 2;
       }
      break;
    }
    case 4:
    {
      //you win start over
      digitalWrite(ledPin1, HIGH);
      digitalWrite(ledPin2, HIGH);
      delay(3000);
      wins = 0;
      num = 1;
      break;
      }
  }//end of switch
}//end of loop