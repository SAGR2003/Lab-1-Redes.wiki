Las siguientes configuraciones y procedimientos que se usaron, se sacaron en su mayoría de una guía creada por Cisco que se puede encontrar en las referencias 

1. Primeramente, se agregaron los dispositivos que usaríamos para nuestra red, los cuales fueron los siguientes: 
* Server. <br>
* Cloud. 
* Cable modem. 
* Wireless Router. 
* PC. 
* Smartphone. 
* Laptop. 

2. Se realizo la respectiva conexión entre estos dispositivos, usando un cable de cobre de conexión directa para el PC y router, otro de estos para el router a al cable modem y uno más para conectar la nube al servidor, adicional a estos se usó un cable coaxial para conectar la nube y el modem. 

![image](https://user-images.githubusercontent.com/105022476/183553998-f7575feb-8186-4598-ba9a-cbc4903fc316.png)

3. A continuación de esto se configuró el wireless router, asignándole una nueva SSID de acuerdo con la problemática presentada, configurando la dirección IP estática del servidor DNS como se muestra en la imagen: 

![image](https://user-images.githubusercontent.com/105022476/183554084-61c53e8a-fa12-44b8-9870-b8994e292c6d.png)

4. Después de esto se configuro la cloud de internet, se le instalaron dos módulos, el PT-CLOUD-NM-1CX para la conexión del servicio de cable módem y el PT-CLOUD-NM-1CFE para una conexión Ethernet de cable de cobre. 

![image](https://user-images.githubusercontent.com/105022476/183554180-ff5c8d9b-e419-4ccb-b439-c25ec372b470.png)

5. Luego se configuro el servidor de Cisco, con los siguientes ajustes: 

* Gateway predeterminado: 208.67.220.220  
* DNS Server (Servidor DNS): 208.67.220.220  
* Dirección IP inicial: 208.67.220.1  
* Máscara de subred: 255.255.255.0  
* Cantidad máxima de usuarios: 50 

6. Finalmente se realizaron las conexiones inalámbricas de los dispositivos laptop (a la cual se le instalo la tarjeta de red WPC300N) y smartphone y se comprobó que en efecto se pudiera navegar por la página de Cisco.com 

![image](https://user-images.githubusercontent.com/105022476/183554248-e220c8d0-fa71-46fa-b6fe-fafc086acfc3.png)


 