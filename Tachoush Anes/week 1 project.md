# **Week1:**

**measurand**: body temperature

**details**:

body temperature is a major indicator of an athlete's health, as some of main the health problems can be detected through a sudden change in body temperature, thus, an athlete must always track their body temperature during a workout or before a  event to avoid having injuries, , after further considerations, we've settled on a sensor that can detect body temperature and can be implemented into the wearable tracker, that being the DS18B20.

On average, an individual’s core body temperature varies from 36.5–37.5 °C (97.7–99.5 °F) over the course of a day, and it can change typically by 1°C (1.8 °F) between its highest and lowest points, adding physical activity can further push that margin of change up to 2°C

(3.5 °F).

**Resolution**:

the DS18B20 module has a resolution of 0.01°C, with an error of 0.5°C on the margin of \[-10;85]°C (stated on the datasheet)

when compared to a commercial thermometer (TP300) it exhibits similar results to the latter, with a maximum margin of error of 0.3°C (experimental)



**CODE used to run in the Arduino IDE** (libraries such as DallasTemperature and OneWire are required):



\#include <OneWire.h>

\#include <DallasTemperature.h>



\#define ONEWIREBUS 7

OneWire oneWire(ONEWIREBUS);

DallasTemperature sensors(\&oneWire);



void setup() {

&#x20;   Serial.begin(9600);



&#x20;   sensors.begin();

}



void loop() {



&#x20;   sensors.requestTemperatures();



&#x20;   float temp = sensors.getTempCByIndex(0);



&#x20;   if (temp == DEVICE\_DISCONNECTED\_C) {

&#x20;       Serial.println("Sensor not detected!");

&#x20;   }

&#x20;   else {

&#x20;       Serial.print("Temperature: ");

&#x20;       Serial.print(temp);

&#x20;       Serial.println(" °C");

&#x20;   }



&#x20;   delay(100);

}











