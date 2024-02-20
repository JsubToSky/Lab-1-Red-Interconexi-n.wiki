## Dispositivos de la topología

Para agregar los dispositivos de la red se pueden seguir las siguientes rutas dentro de Cisco Packet Tracer:

* __End Devices > End Devices__
    * Servidor (Server)
    * Computador portátil (Laptop)
    * Celular inteligente (Smarthphone)
    * Computador de escritorio (PC)

* __Network Devices > WAN Emulation__
    * Proveedor de internet (PT-Cloud)
    * Módem de cable (Cable Modem)

* __Network Devices > Wireless__
    * Router (WRT300N)


Para configurar cada uno de los ateriores dispositivos se deben seguir los siguientes pasos y rutas al seleccionar cada elemento dentro del programa.
***

### __Servidor de Netflix__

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

> Este se conecta por cable de cobre al servidor de internet

***
### __Proveedor de Internet__

* __Config > Ethernet6__
    * Seleccionar: _Cable_
* __Config > Connections__
    * Agregar (Add) la conexión de cable coaxial a ethernet.

> Se conecta por cable coaxial hasta el módem cableado

***
### __Router__
* __GUI > Setup__
    * Static DNS 1: _192.168.2.1_
    * > Guardar configuración (Save settings)
* __Config > interface > Wireless__
    * SSID: _Familia Gonzales_
* __Authentication > WPA2-PSK__
    * PSK Pass Phrase: __Anita123__
* __Config > interface > Internet__
    * Seleccionar: _DHCP_

> Conecta al módem por el puerto de internet con cable de cobre

***
### __PC__
* __Desktop > IP Configuration__
    * Seleccionar: _DHCP_

> Se conecta por un puerto del router de ethernet con cable de cobre

***
### __Laptop__
* __Laptop > Physical__
  1. Apagar la Laptop
  2. Retirar la tarjeta NIC
  3. Instalar el módulo WPC300N
  4. Encender la Laptop
* __Desktop > PC Wireless > Connection__
  1. Seleccionar red _"Familia Gonzales"_
  2. Conectar y escribir contraseña: __Anita123__
* __Desktop > IP configuration__
    * Seleccionar: _DHCP_

> La conexión es vía Wi-Fi, es decir, inalámbrica

***
### __Smarthphone__
* __Config > Wireless0__
   * SSID: _Familia Gonzales_
   * Seleccionar: _WPA2-PSK_
   * PSK-Pass phrase: _Anita123_
* __Desktop > IP configuration__
   * Seleccionar: _DHCP_

> La conexión es vía Wi-Fi, es decir, inalámbrica