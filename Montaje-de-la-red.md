## Dispositivos de la topología

Para agregar los dispositivos de la red se pueden seguir las siguientes rutas dentro de Cisco Packet Tracer:

* __End Devices > End Devices__
    * Server
    * Laptop
    * SmarthPhone
    * PC

* __Network Devices > WAN Emulation__
    * PT-Cloud
    * Cable Modem

* __Network Devices > Wireless__
    * WRT300N (Router)

***
Server
Desktop > IP configuration
Check Static
IPv4 Address: 192.168.2.1
DNS server: 192.168.2.1
Services > HTTP
Check on
Borrar todos los documentos, cargar todos los documentos de la carpeta comprimida en donde se encuentra toda la página web de Netflix
Services > DNS  
Name: Netflix.com
Address: 192.168.2.1
Services > DHCP
Check on
DNS server: 192.168.2.1
	Internet cloud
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

