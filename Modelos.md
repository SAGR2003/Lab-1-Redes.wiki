# Modelo ISO
Para esta simulación se uso el Modelo ISO (Open System Interconnection) el cual conta de 7 capas, que cada una de ellas realiza una función de red en particular. 

## Capa Física: 
La funcionalidad principal de la capa física es transmitir los bits individuales de un nodo a otro nodo, también tiene funciones como establecer, mantener y desconectar la conexión física además que especifica las especificaciones de la interfaz de red mecánica, eléctrica y de procedimiento, por último, debemos tener en cuenta que es la capa mas baja del modelo OSI. 

## Capa de enlace de datos: 
Esta capa es responsable de la transferencia sin errores de tramas de datos, también proporciona una conexión confiable y eficiente entre los diferentes dispositivos además que define el formato de los datos en la red. 

## Capa de red: 
Es una capa 3 que administra el direccionamiento de dispositivos, rastrea la ubicación de los dispositivos en la red, determina la mejor ruta para mover los datos desde el origen hasta el destino en función de las condiciones de la red, la prioridad del servicio y otros factores, La capa de enlace de datos es responsable de enrutar y reenviar los paquetes, por ultimo debemos tomar en cuenta que Los protocolos utilizados para enrutar el tráfico de red se conocen como protocolos de capa de red. Ejemplos de protocolos son IP e IPv6. 

## Capa de transporte: 
La capa de transporte es una capa 4 que garantiza que los mensajes se transmitan en el orden en que se envían y que no haya duplicación de datos, la principal responsabilidad de la capa de transporte es transferir los datos por completo, Recibe los datos de la capa superior y los convierte en unidades más pequeñas conocidas como segmentos, Esta capa se puede denominar capa de extremo a extremo, ya que proporciona una conexión punto a punto entre el origen y el destino para entregar los datos de manera confiable. 

## Capa de sesión: 
La capa de sesión agrega algunos puntos de control al transmitir los datos en una secuencia. Si ocurre algún error en medio de la transmisión de datos, entonces la transmisión se realizará nuevamente desde el punto de control. Este proceso se conoce como Sincronización y recuperación. 

## Capa de presentación: 
Una capa de presentación se ocupa principalmente de la sintaxis y la semántica de la información intercambiada entre los dos sistemas. Actúa algo así como un traductor de datos para una red, esta capa es una parte del sistema operativo que convierte los datos de un formato de presentación a otro formato. 