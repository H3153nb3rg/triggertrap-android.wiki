*This page collects interesting information used during delevopment*


## Arduino Nano
![Arduino NANO](http://simba-os.readthedocs.io/en/latest/_images/arduino-nano-pinout.png)
## Arduino V2
![Aruino v2](https://i2.wp.com/marcusjenkins.com/wp-content/uploads/2014/06/ARDUINO_V2.png)
## ESP 32
![ESP 32](http://www.pighixxx.com/test/wp-content/uploads/2015/12/ESP32_Pinout_a1_3.png)
## HM-10
![wireing BLE HM-10 to Arduino](https://heise.cloudimg.io/width/700/q75.png-lossy-75.webp-lossy-75.foil1/_www-heise-de_/developer/imgs/06/1/9/1/5/8/0/2/UnoHC05LLC_bb-19b097f5a41061d3.png)



## Links
* [Timer Interrupts](http://www.avrbeginners.net/architecture/timers/timers.html#ocr)
* [Arduino-IRremote](https://github.com/z3t0/Arduino-IRremote)
* [Multi Camera IR Lib](https://github.com/dharmapurikar/Arduino/tree/master/libraries/multiCameraIrControl)
* [IR LED Specs](http://www.vishay.com/docs/81009/tsal6100.pdf)
* [IR discussion](https://arduino.stackexchange.com/questions/36758/using-a-transistor-to-get-100ma-on-a-ir-led)
* [Timers](https://www.heise.de/developer/artikel/Timer-Counter-und-Interrupts-3273309.html)
* [BLE Modul Specs](ftp://imall.iteadstudio.com/Modules/IM130614001_Serial_Port_BLE_Module_Master_Slave_HM-10/DS_IM130614001_Serial_Port_BLE_Module_Master_Slave_HM-10.pdf)
* [Kabelauslöser richtig gemacht](https://www.auctoritas.ch/bauprojekte/6-kamera-fernausloeser-auf-arduino-basis)
* [Different Cable Releases](http://www.doc-diy.net/photo/remote_pinout/)
* [ESP 32 Datasheet](https://www.google.at/url?sa=t&rct=j&q=&esrc=s&source=web&cd=7&cad=rja&uact=8&ved=0ahUKEwjrxN62v7TZAhXLzqQKHWsnDrcQFghAMAY&url=https%3A%2F%2Fespressif.com%2Fsites%2Fdefault%2Ffiles%2Fdocumentation%2Fesp32_datasheet_en.pdf&usg=AOvVaw36NvMsK4MvrPdxjJU_rLR3)
## 

## Code snippets

Initializing the timer interrupt
``` 
#define ledPin 13
 void setup()
{
  pinMode(ledPin, OUTPUT);  // Ausgabe LED festlegen

  // Timer 1
  noInterrupts();           // Alle Interrupts temporär abschalten
  TCCR1A = 0;
  TCCR1B = 0;
  TCNT1 = 0;                // Register mit 0 initialisieren
  OCR1A = 31250;;           // Output Compare Register vorbelegen 
  TCCR1B |= (1 << CS12);    // 256 als Prescale-Wert spezifizieren
  TIMSK1 |= (1 << OCIE1A);  // Timer Compare Interrupt aktivieren
  interrupts();             // alle Interrupts scharf schalten
}
// Hier kommt die selbstdefinierte Interruptbehandlungsroutine 
// für den Timer Compare Interrupt
ISR(TIMER1_COMPA_vect)        
{
  digitalWrite(ledPin, digitalRead(ledPin) ^ 1); // LED ein und aus
}
```

setup Looping:

