## LIBRARY:

#include <Servo.h>
int servoPin=9;
int servoPos=0;

Servo myServo;

myServo.attach(servoPin);
myServo.write(servoPos);


## VARIABLES:

int var1=123;

String var1=(“tekst”);

float=1.23;



## SYNTAX:

pinMode(pin,INPUT/OUTPUT);

digitalWrite(pin,HIGH/LOW);

analogWrite

digitalRead

analogRead


Serial.begin(9600);

Serial.print();


delay(); //milliseconds

delayMicroseconds(); //microseconds


if () { }

if (Variable1==Variable2) {}

If (Variable1==1 || Variable1==2) {}

if () {}

else () {}



for() {}

for (j=1;j<=countVar;j=j+1) {}

while() {}

j=1;

while(j<=10) {}

j=j+1;


Serial.available();

Serial.println(“Input something: “);

while (Serial.available()==0){}

Input=Serial.parseInt();

Serial.parseInt();

Serial.parseFloat();

Serial.readString();



## CONDITIONS:

Greater than: >

Less than: <

Greater than or equal to: >=

Less than or equal to: <=

Equal to: ==

Not equal to: !=

And: &&

Or: ||
