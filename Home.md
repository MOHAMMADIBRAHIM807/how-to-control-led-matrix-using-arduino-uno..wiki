Welcome to the how-to-control-led-matrix-using-arduino-uno. 
HERE ARE THE CODES.
#include <LedControl.h> // [INCLUDE THIS LIBRARY]

int DIN = 12; //(CONNECTION FOR ARDUINO)
int CS =  11;
int CLK = 10;


LedControl lc=LedControl(DIN,CLK,CS,0);

void setup(){
 lc.shutdown(0,false);       //The MAX72XX is in power-saving mode on startup
 lc.setIntensity(0,15);      // Set the brightness to maximum value
 lc.clearDisplay(0);         // and clear the display
}

void loop(){ 

    byte smile[8]=   {0x3C,0x42,0xA5,0x81,0xA5,0x99,0x42,0x3C}; // PIXEL TO MATRIX [PIXEL TO MATRIX.](http://educ8s.tv/wp- 
                                                                                content/uploads/2016/11/LCDemoMatrix.zip)
    byte neutral[8]= {0x3C,0x42,0xA5,0x81,0xBD,0x81,0x42,0x3C};// YOU CAN MAKE WHAT YO WANT.!
    byte frown[8]=   {0x3C,0x42,0xA5,0x81,0x99,0xA5,0x42,0x3C};
    
    printByte(smile);
     
    delay(1000);

    printByte(neutral);
    
    delay(1000);

    printByte(frown);    

    delay(1000);
}
void printByte(byte character [])
{
  int i = 0;
  for(i=0;i<8;i++)
  {
    lc.setRow(0,i,character[i]);
  }
}

