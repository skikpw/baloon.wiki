Welcome to the baloon wiki!

31.03.2017

Konfiguracja pololu pod rpi:

postęp:

skonfigurowane i2c

http://blog.davidegrayson.com/2012/11/orientation-sensing-with-raspberry-pi.html

http://blog.davidegrayson.com/2012/11/orientation-sensing-with-raspberry-pi.html

https://wiki.archlinux.org/index.php/Raspberry_Pi#I2C

http://elinux.org/RPi_Tutorial_EGHS%3aCommunicating_With_Other_Micro-controllers

http://skpang.co.uk/blog/archives/575

pobrany przyklad ze strony:

https://www.pololu.com/product/2470

https://github.com/DavidEGrayson/minimu9-ahrs/wiki


problem z kompilacją: linkowanie biblioteki eigen (macierze/wektory):

https://bitbucket.org/eigen/eigen/src/525f03452c37a400bcc4df194950fa97aa61936a/INSTALL?at=default&fileviewer=file-
view-default

przypomniane komendy linuksowe:

* pkg-file - wyswietla co zostalo zainstalowane przez pakiet pkg-file *pakiet* -l
* ldconfig - wyswietla skompilowane biblioteki
* less - do wyswietlania i scrollowania
* screen - przydatne obudowanie shella
* i2ctools - pakiet do zarzadzania i2c

Badania analogowego czujnika wilgotności: wyjęty zbędny rezystor Minimalnego Obciążenia 100 kohm - wejscie przetwornika ma wiekszą rezystancje

07.04.2017
http://www.raspberry-projects.com/pi/category/programming-in-c/i2c


08.04.2017

Krótkie googlowanie błędu "linkowania" dało znakomite artykuły o i2c:

http://stackoverflow.com/questions/25159064/why-are-i2c-smbus-function-not-available-i2c-embedded-linux 

https://www.kernel.org/doc/Documentation/i2c/dev-interface

22.04.2017

Adres Ip routera z poziomu sieci IRE: 192.168.111.26
więc da się połączyć PCtem kołowym z RPI zero.

Artykuł o przerwaniach w RPI:
http://www.science.smith.edu/dftwiki/index.php/Tutorial:_Interrupt-Driven_Event-Counter_on_the_Raspberry_Pi
Hardware PWM w Raspberry (zastępuje audio):
http://www.hertaville.com/rpipwm.html
