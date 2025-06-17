Welcome to the TrenDemExDemoLisk17062025VSCodeComynSSMS1901817v wiki!
// C++ code
//
#include "Adafruit_LEDBackpack.h"

Adafruit_7segment led_display1 = Adafruit_7segment();

Adafruit_7segment led_display2 = Adafruit_7segment();

Adafruit_7segment led_display3 = Adafruit_7segment();

Adafruit_7segment led_display4 = Adafruit_7segment();

Adafruit_7segment led_display5 = Adafruit_7segment();

Adafruit_7segment led_display6 = Adafruit_7segment();

void setup()
{
  led_display1.begin(112);
  led_display2.begin(113);
  led_display3.begin(114);
  led_display4.begin(115);
  led_display5.begin(116);
  led_display6.begin(117);

  led_display1.println("Oct");
  led_display1.writeDisplay();
  led_display2.println(" 26");
  led_display2.writeDisplay();
  led_display3.println("1985");
  led_display3.writeDisplay();
  led_display4.println(" 121");
  led_display4.writeDisplay();
  led_display5.println(" 122");
  led_display5.writeDisplay();
  led_display6.println(" 120");
  led_display6.writeDisplay();
}

void loop()
{
  led_display4.drawColon(true);
  led_display4.writeDisplay();
  led_display5.drawColon(true);
  led_display5.writeDisplay();
  led_display6.drawColon(true);
  led_display6.writeDisplay();
  delay(500); // Wait for 500 millisecond(s)
  led_display4.drawColon(false);
  led_display4.writeDisplay();
  led_display5.drawColon(false);
  led_display5.writeDisplay();
  led_display6.drawColon(false);
  led_display6.writeDisplay();
  delay(500); // Wait for 500 millisecond(s)
}
