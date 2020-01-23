```python
# PYTHON3 ALAPCSOMAG RÉSZEI
import os # EZ AZ OPERÁCIÓS RENDSZERREL VALÓ KOMMUNIKÁCIÓS KÖNYVTÁR
import threading # SZENZOR PÁRHUZAMOS FUTÁSÁHOZ NYÚJT SEGÍTSÉGET
import time # EZ AZ IDŐVEL KAPCSOLATOS ADATOK KEZELÉSE
from datetime import datetime

# WEBSERVER
from flask import Response
from flask import Flask
from flask import render_template
from flask import jsonify
from flask import request

import I2C_LCD_driver # MEGHÍVJA AZ ILLESZTŐPROGRAMOT AZ LCD KIJELZŐHÖZ
import Adafruit_DHT # KÜLÖN MODUL A DHT KEZELÉSÉHEZ

import RPi.GPIO as GPIO  # LED FÉNYVÁLTOZÁSÁHOZ SZÜKSÉGES
import sqlite3 # OLYAN SQL PROGRAM, AMI FÁJL ALAPÚ TÁROLÁST VÉGEZ
from sqlite3 import Error

```

## Elképzelés

Raspberry Pi 3 segítségével létrehozni egy hő- és páramérőt, ami valós időben érzékel és menti le az adatokat, majd egy grafikonon vizualizálja azt.

## Fejlesztéshez

**Modulok telepítése**

Telepítsük a pip3 csomagot, mivel a modulokat ezzel fogjuk telepíteni

`sudo apt install python3-pip`

**Flask**

` sudo pip3 install flask`


**Adafruit_DHT**

`git clone [https://github.com/adafruit/Adafruit_Python_DHT.git](https://github.com/adafruit/Adafruit_Python_DHT.git)`

`cd Adafruit_Python_DHT`

`sudo apt-get install build-essential python-dev`

`sudo python3 setup.py install`

## Hálózat konfigurálás

**Terminálból való telepítés:**

A raspi-config a raspberry pi operációs rendszerének egy előre telepített terminálból futtatható parancsa.

`sudo raspi-config`

**Az i2c kommunikációhoz kapcsoljuk be az interface-t**

![](https://www.circuits.dk/wp-content/uploads/2019/06/Raspi-config-interface-options-e1560629158259.png)

![](http://www.pihome.eu/wp-content/uploads/2019/09/pihome_enable_i2c_interface_02.png)

**Majd állítsuk be a wifi hálózatot is.**

![](https://lh3.googleusercontent.com/I7HlY68gVcDypJHMkckiJYcnh2mFpP7ucSVJeg7rgZnSZCIj7ZtPOougghmzcuJ_nFHrpU1YQK7FyYMbUftHtCM6DQ80bBIa15NFlXOWPsDR_e3i7faihKfM9gXELmcWrQ)

    SSID - a wifi hálozat neve
    Password - a wifi hálózat jelszava

![](https://www.techcoil.com/blog/wp-content/uploads/raspi-config-on-Raspbian-Stretch-20181113-with-Wi-fi-selected.png)

fontos hogy a hálózat erőssége nagyban befolyásolja a válaszidőt!!!


A könyvtár felépítése a következő:

    v4.1 könyvtár tartalmazza a futtatáshoz szügséges fileokat.
    docs régebbi vázlatszerű dokumentáció
    OLD-files a projekt régebbi változatai, rengeteg kód több különböző implementációs forma



Flask

A flask modul egy viszonylag új python modul, melynek lényege az egyszerű webes kiszolgálás.

Alapvető működése a következő

@app.route("/") # definiálunk egy html kérést
def index(): # definiálunk hozzá egy függvényt, amely ezt a kérést kiszolgálja 
    # return the rendered template
    # return render_template("index.html")
    # return render_template("joystick.html")
    # visszaadja a render sablont           //new
    return render_template("index.html") # válaszolunk a kérésre a flask modul valamely beépített függvényével.

    a saved data könyvtár logokat tárol a futás közben lementett értékekről
    a template könyvtár html fileokat szolgál, amiket a felhasználó megtekinthet és használhat
    a főkönyvtárban (v4.1) találhatóak .js kiterjesztésű fileok, melyeket a böngésző lekér a html oldalakhoz

## Hasznos linkek:

http://www.circuitbasics.com/raspberry-pi-i2c-lcd-set-up-and-programming/?fbclid=IwAR3Zyq8v7aUyBi1wMkGPCsGp87VH4h2lnNVsOI-S_3Rd6NxqCa7JRrFpzOM

Az automata indulást a Crontab programmal csinálja. Az IP cím lekérését egy bash kóddal teszem meg.