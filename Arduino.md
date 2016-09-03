#Second part: Arduino code

##Basics

Arduino gets data through COM port, process them and sents values to output pins.

##Input values

Valid information is a number between 0 and 255.
This value is splited into two:
- most-significant three bites are number of output pin
- the rest of bites are value that will be sent to output

Example:
10100011

101 - pin: 5

00011 - value: 3

##Output pins

On Arduino UNO there are six pins that can receive analog signal: 3, 5, 6, 9, 10, 11

##Functions description

###void setup() 
Prepears for reading from COM port.

###void loop()
Writes values to pins by analogWrite function.

###void serialEvent() 
Waits for data and reads it from COM port. Using functions to calculate output values from incoming data.

###byte calculateOutValue(byte input) 
Gets input byte and calculates value to be sent on output.

###int calculatePin(byte input)
Gets input byte and calculates pin number that output data will be sent to.