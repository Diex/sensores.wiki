# acelerometros:

## MPU6050

el [mpu](https://www.invensense.com/products/motion-tracking/6-axis/mpu-6050/).  y su [datasheet](http://datasheet.octopart.com/MPU-6050-InvenSense-datasheet-21631037.pdf).  

En mi proyecto estoy utilizando [nodemcu] con arduino IDE.
la documentación de la librería esta [aca](https://arduino-esp8266.readthedocs.io/en/latest/boards.html#nodemcu-1-0)
el pinout del nodemcu es [este](https://iotbytes.wordpress.com/nodemcu-pinout/) pero sucede que los nombres de los pines difieren de lo que es en arduino standar.
[aca](https://github.com/esp8266/Arduino/blob/master/variants/nodemcu/pins_arduino.h#L37-L59) esta documentado como estan conectados los pines.

el sensor [MPU6050](http://playground.arduino.cc/Main/MPU-6050) y todos sus breakout/versiones.
yo estoy usando este que compré en [nubbeo](http://www.nubbeo.com.ar/modulo-acelerometro-giroscopo-mpu6050-ejes-arduino-nubbeo-549563082xJM). 

el sensor lo estoy leyendo utilizando la librería [i2cdevlib](https://github.com/jrowberg/i2cdevlib) que trae una tonelada de dispositivos I2C ya abstraídos en una interfase común. [aca](https://www.i2cdevlib.com/devices/mpu6050#source) toda la data de la lib.

hay que ver bien en la placa que uso que pines asigno al I2C. el problema viene cuando quiero usar una placa como nodemcu que no es del todo compatible con Wire.h
en mi caso tuve que hacer:

	    Wire.begin(D4,D5);

[un tutorial](https://diyhacking.com/arduino-mpu-6050-imu-sensor-tutorial/).  

que son los [offsets y como calibrarlos](http://samselectronicsprojects.blogspot.com.ar/2014/07/processing-data-from-mpu-6050.html). 
APNote de [freescale](http://cache.freescale.com/files/sensors/doc/app_note/AN3447.pdf).  
[otra explicación en el foro de i2cdevlib](https://www.i2cdevlib.com/forums/topic/91-how-to-decide-gyro-and-accelerometer-offsett/).  
[aca también explican los offsets](https://www.reddit.com/r/arduino/comments/2lxpl9/help_with_offset_calibration_on_my_mpu6050/).  
[este esta bueno](http://wired.chillibasket.com/2015/01/calibrating-mpu6050/). 


### dimensiones

[quaterniones son la posta](https://www.i2cdevlib.com/forums/topic/59-understanding-quaternions/).  
[y como el DMP del MPU computa y devuelve un q a partir de la data del gyro+accel](http://www.geekmomprojects.com/mpu-6050-dmp-data-from-i2cdevlib/). 
[alta nerdosidad en cuarterniones](http://noelhughes.net/). 
[como calcular la inclinación](https://stackoverflow.com/questions/11175599/how-to-measure-the-tilt-of-the-phone-in-xy-plane-using-accelerometer-in-android).  



### varios
[Gyros y accele](http://www.robotshop.com/blog/en/arduino-5-minute-tutorials-lesson-7-accelerometers-gyros-imus-3634).  
[otro tutorial](https://www.sparkfun.com/pages/accel_gyro_guide)  

[guide to gyro / accel](http://forum.arduino.cc/index.php/topic,58048.0.html)  
[angulos con atan2](https://www.electronicsblog.net/simple-angle-meter-using-adxl335-accelerometer-arduino/)
[zero calibration](http://www.nxp.com/docs/en/application-note/AN3447.pdf)   
[pid](http://wired.chillibasket.com/2015/03/pid-controller/ ).   
[yaw pitch y roll](http://samselectronicsprojects.blogspot.com.ar/2014/07/getting-roll-pitch-and-yaw-from-mpu-6050.html).  


### cuaterniones

[primer para ogre](http://www.ogre3d.org/tikiwiki/Quaternion+and+Rotation+Primer). 
[calculo de tilt - AN de freescale](https://www.nxp.com/docs/en/application-note/AN3461.pdf). 


## proyectos

[un estabilizador de cámara barato](http://www.instructables.com/id/Gyro-Stabilizer-W-Arduino-and-Servo/).  
[self balancing robot](https://diyhacking.com/build-arduino-self-balancing-robot/).  