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

***
### __Internet cloud__

* __Config > Ethernet6__
    * Seleccionar: Cable
* __Config > Connections__
    * Agregar (Add) cable

***
### __Router__
* __GUI > Setup__
    * Static DNS 1: 192.168.2.1
    * > Guardar configuración (Save settings)
* __Config > interface > Wireless__
    * SSID: Familia Gonzales
* __Authentication > WPA2-PSK__
    * PSK Pass Phrase: Anita123
* __Config > interface > Internet__
    * Seleccionar: _DHCP_

***
### __PC__
* __Desktop > IP Configuration__
    + Elegir: _DHCP_
***
### __Laptop__
* __Laptop > Physical__
    * > Apagar la Laptop, retirar el módulo, remplazar el módulo con un WPC300N, encender la Laptop
* __Desktop > PC Wireless > Connection__
    * > Seleccionar red, conectar y contraseña
* __Desktop > IP configuration__
    * Seleccionar: _DHCP_
***
### __SmathPhone__
* __Config > Wireless0__
   * SSID: _Familia Gonzales_
   * Seleccionar: _WPA2-PSK_
   * PSK-Pass phrase: Anita 123
* __Desktop > IP configuration__
   * Seleccionar: _DHCP_