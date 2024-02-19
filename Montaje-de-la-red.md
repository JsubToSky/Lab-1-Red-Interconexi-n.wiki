## Dispositivos de la topología

Para agregar los dispositivos de la red se pueden seguir las siguientes rutas dentro de Cisco Packet Tracer:

* __End Devices > End Devices__
    * Servidor
    * Computador portátil
    * Celular inteligente
    * Computador de escritorio

* __Network Devices > WAN Emulation__
    * Servidor de internet (PT-Cloud)
    * Módem de cable

* __Network Devices > Wireless__
    * Router (WRT300N)

***

### __Servidor de Netflix__

Para configurar el servidor de netflix se deben seguir los siguientes pasos y rutas cuando se selecciona el servidor en el programa:

* __Desktop > IP configuration__
    * Seleccionar: _"Static"_
    * IPv4 Address: _192.168.2.1_
    * DNS server: _192.168.2.1_
* __Services > HTTP__
    * Seleccionar: __ON__ en HTTP y HTTPS
    * > Se debe borrar todos los documentos que estan allí por default (index.html, helloworld.html,...) y cargar todos los documentos de plantilla de [Netflix](https://github.com/JsubToSky/Lab-1-Red-Interconexi-n/wiki/Archivos-y-programas-para-descargar#descarga-de-archivos-de-la-pr%C3%A1ctica)
* __Services > DNS__
    * Name: _netflix.com_
    * Address: _192.168.2.1_
    * > Se agrega (add) el DNS en el servidor
* __Services > DHCP__
    * Seleccionar: __ON__
    * DNS server: _192.168.2.1_

### Internet cloud
Config > Ethernet6
Seleccionar cable
Config > Connections
	Add cable
	Router
GUI > Setup
Static DNS 1: 192.168.2.1
Save settings
Config > interface > Wireless
SSID: Familia Gonzales
Authentication > WPA2-PSK
PSK Pass Phrase: Anita123
Config > interface > Internet
Seleccionar DHCP
	PC
Desktop > IP Configuration
Elegir DHCP
	Laptop
Laptop > Physical
Apagar la Laptop, retirar el módulo, remplazar el módulo con un WPC300N, encender la Laptop
Desktop > PC Wireless > Connection
Seleccionar red, conectar y contraseña
Desktop > IP configuration
Seleccionar DHCP
	SmathPhone
Config > Wireless0
SSID: Familia Gonzales
Seleccionar WPA2-PSK
PSK-Pass phrase: Anita 123
Desktop > IP configuration
Seleccionar DHCP
La conexión entre en Cable Modem y la PT-Cloud se hace por cable coaxial, la conexión entre Laptop y Smartphone con el Router es inalámbrica, todo lo demás se conecta por el Copper Straight Through cable.

