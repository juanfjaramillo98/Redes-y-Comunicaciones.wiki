**Direccion IP:** es un numero que identifica de manera logica a un elemento de comunicación de un dispositivo( tablet, smartphone, portatil), es decir la forma en que se comunican a travéz de internet mediante el protocolo IP.

**Nombre de dominio:** un nombre de dominio es el nombre que identifica a un sitio web el cual debe ser unico en internet. sin nombres de dominio las URL serian una serie de numeros o direcciones IP casi imposibles de recordar.
![](https://4.bp.blogspot.com/-DUBnnT5dez8/TC6EaW718DI/AAAAAAAAB8w/cJ5oQicPdYs/s1600/Dibujo1.jpg)

**puerto:** es una interfaz para comunicarse con un programa a travéz de una red.

**Modelos de referencia(redes basadas en capas):** se habla de 2 arquitecturas de redes importantes tales como: el Modelo de referencia OSI y el modelo de referencia TCP/IP. los protocolos asociados al modelo OSI ya casi no se utilizan, pero el modelo en si es bastante general y valido, pero con el TCP/IP sucede lo opuesto.

**Modelo OSI:**  se basa en una propuesta desarrollada por la organizacion internacional de normas ISO como paso hacia la estandarizacion internacional de los protocolos utilizados en las diversas capas, y se ocupa de la conexion de sistemas abiertos (sistemas que estan abiertos a la comunicacion con otros sistemas). 

el modelo OSI tiene 7 capas.

**La capa fisica:**  se relaciona con la transmision de bits puros a travéz de un canal de trnasmisión. se ocupa de las propiedades fisicas y caracteristicas electricas de los diversos componentes, de la velocidad de transmision, y si esta es unidireccional o bidireccional.

**la capa de enlace de datos:** la principal tarea es transformar un medio de transmision puro en una linea que este libre de errores de transmision, es la encargada de trasladar los mensajes desde la capa fisica hacia la capa de red, y enmascara los errores para que la capa de red no los vea dividiendo los datos entrada en tramas de datos. tambien se encarga de controlar el trafico y el acceso a un canal compartido.

**la capa de red:** se ocupa de la transmision de los paquetes y de encaminar cada uno en la direccion adecuada, haciendo que los datos lleguen desde el origen al destino aun cuando ambos no esten conectados directamente. los dispositivos que facilitan la tarea se llaman enrutadores o routers.
tambien se encarga del manejo de la congestion en la red y la calidad del servicio proporcionado.

**la capa de transporte:** su funcion basica es aceptar datos de la capa superior, dividirlos en partes mas pequeñas si es necesario , pasarlos a la capa de red, y asegurar que todas las piezas lleguen de forma correcta al otro extremo. tambien determina el tipo de servicio que debe proveer a la capa de sesion y a los usuarios.
el tipo mas popular de conexion de transporte es el punto a punto que entrega los mensajes en orden en que se enviaron, y por el otro lado esta el de mensajes aislados que no lleva orden.

**la capa de sesión:** se encarga de mantener y controlar el enlace establecido entre dos computadores que estan transmitiendo datos de cualquier indole, es decir que dada una sesion establecida, la misma se pueda efectuar para la operaciones de principio a fin reanudandolas en caso de interrupcion.
tambien lleva el control de quien va transmitir en la sesion y evita que las dos partes intenten la misma operacion critica al tiempo.

**la capa de presentacion:** se enfoca en los aspectos de sintaxis y semantica de la informacion que se transmite y no en el movimiento de un lugar a otro de ésta. se encarga de la representacion de la informacion de manera que , aunque distintos equipos puedan tener diferentes representaciones internas de caracteres, los datos lleguen de manera reconocible. 
tambien permite cifrar los datos y comprimirlos. se puede decir que esta capa funciona como traductor.

**la capa de aplicación:** ofrece a las aplicaciones la posibilidad de acceder a los servicios de las demas capas y define los protocolos que utilizan las aplicaciones para intercambiar datos, como correo electronico, gestores de bases de datos,etc.

**Internet:** proviene de la palabra Interconected networks que significa redes interconectadas, es decir que es la union de todas las redes y computadoras distribuidas por todo el mundo.

**Firewall:** es un dispositivo de seguridad de la red que monitorea el trafico  entrante y saliente que hay entre dos redes u ordenadores de una misma red, y decide si permite o bloquea el trafico especifico en funcion de un conjunto definido de reglas de seguridad.

**Proxy server:** en una empresa que usa internet, un proxy server es un servidor que funciona como intermediario entre el ordenador de un usuario e internet.


**protocolos no orientados a conexion:** IP, UDP
**orientados a la conexion:** TCP
