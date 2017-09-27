# sensores 2

## básicos de arduino
[ver arduino desde 0](https://github.com/Diex/arduinodesdecero/wiki).  
[tipos de datos en arduino](https://learn.sparkfun.com/tutorials/data-types-in-arduino) importante a la hora de guardar información y luego hacer operaciones con los datos.

## ejemplos y proyectos


### I/O
[interfases de entrada y salida y Serial](https://github.com/Diex/arduinodesdecero/wiki/Session-2)   


### arduino AD


[arduino scope](http://hackaday.com/2013/07/08/arduino-oscilloscope-at-five-megasamples-per-second/). 
[como samplear a las chapas](http://bobdavis321.blogspot.com.ar/2013/06/arduino-powered-3-million-samples-per.html). 
[PINC](https://arduino.stackexchange.com/questions/21279/arduino-documentation-on-pcifr-and-pinc).  
[mucha data sobre scopes](http://forum.arduino.cc/index.php?topic=8077.0).  
[la papota sobre el ADC](http://forum.arduino.cc/index.php/topic,6549.0.html).  
[zafa pero no es serio](http://www.homebrew-tech.com/arduino/brewing-arduino-announcement/usingarduinoasoscilloscope-arduinoscope).  
[the potato](https://sites.google.com/site/measuringstuff/the-arduino).  
[info util tal vez](https://arduino.stackexchange.com/questions/699/how-do-i-know-the-sampling-frequency).  
[ultra potato](http://www.instructables.com/id/Girino-Fast-Arduino-Oscilloscope/).  
[todos los plotters habidos y por haber](https://arduino.stackexchange.com/questions/1180/serial-data-plotting-programs).  
[analog referenc](file:///Applications/Arduino.app/Contents/Java/reference/www.arduino.cc/en/Reference/AnalogRead.html).  

### arduino y midi
[turial en la page de arduino](https://www.arduino.cc/en/Tutorial/Midi).  
[ejemplo en makezine](http://www.instructables.com/id/Send-and-Receive-MIDI-with-Arduino/).  
[programa Hairless](http://projectgus.github.io/hairless-midiserial/).  

## sensores

la referencia obligada sobre todos los sensores es la página de sensores en el sitio de [robots argentina](http://robots-argentina.com.ar/Sensores_general.htm). 
[divisores de frecuencia](http://gzalo.com/divisor_resistivo/) y la pagina de [hyperphisics](http://hyperphysics.phy-astr.gsu.edu/hbasees/electric/voldiv.html).  

ldr y resistivos en general
agua y huemedad

### distancia

[sharp](https://www.parallax.com/sites/default/files/downloads/28995-Sharp-GP2Y0A21YK0F-IR-Datasheet.pdf).  
[ultrasonic ranger](http://www.mouser.com/ds/2/744/Seeed_101020010-786551.pdf).  


piezoelectricos y micrófonos electret
barreras opticas, encoders opticos y detectores de linea usando IR
sensores mágneticos y de efecto hall

### temperatura

[lm35](http://www.ti.com/lit/ds/symlink/lm35.pdf). 

[la funcion map](https://github.com/arduino/Arduino/issues/2466)   
[rotación usando un potenciómetro](http://www.cerebralmeltdown.com/programming_projects/Arduino%20Angle%20Finder/index.html)
sensor de inclinación con pote (función map: hallar la pendiente, resolver para 1 punto conocido)
https://www.mathsisfun.com/algebra/line-equation-2points.html

## interrupciones

cuando quiero usar un sensor digital que registra un evento que no sé de antemano cuando puede ocurrir (casi como cualquier evento de la naturaleza) tengo que usar [interrupciones](http://playground.arduino.cc/Code/Interrupts) que dejan disponible el tiempo del loop del arduino para mi programa.


## filtros
[un primer acercamiento. sacar promedios](https://stackoverflow.com/questions/38918530/simple-low-pass-filter-in-fixed-point#38927630).  
[varios filtros bien explicados](https://www.norwegiancreations.com/2016/03/arduino-tutorial-simple-high-pass-band-pass-and-band-stop-filtering/).  
[una librería de filtros digitales](http://playground.arduino.cc/Code/Filters).  
[interpolaciones](http://andybrown.me.uk/2010/12/05/animation-on-the-arduino-with-easing-functions/).  



