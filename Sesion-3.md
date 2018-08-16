**Redes punto a punto:** en una red punto a punto, cada computador puede actuar como cliente y como servidor, estas redes hacen que compartir datos entre un pequeño grupo de gente sea facil.

**Redes basadas en servidor:** estas redes son mejores para compartir gran cantidad de recursos y datos, basandose en  un servidor central que almacena los datos.

***
**TCP/IP:** conjunto de protocolos que permiten la comunicacion entre los computadores pertenecientes a una red y se compone de 4 capas.

**Capa de acceso a la red:** La capa de acceso a la red es la primera capa de la pila TCP/IP. Ofrece la capacidad de acceder a cualquier red física, es decir, brinda los recursos que se deben implementar para transmitir datos a través de la red.

**capa de internet:** La capa de Internet es la que define los datagramas y administra las nociones de direcciones IP. Permite el enrutamiento de estos paquetes de datos a equipos remotos junto con la administración de su división y ensamblaje cuando se reciben. esta capa contiene los protocolos: **IP, ARP,ICMP, IGMP..**

**Capa de transporte:** Los protocolos de las capas anteriores permiten enviar información de un equipo a otro. La capa de transporte permite que las aplicaciones que se ejecutan en equipos remotos puedan comunicarse.

El problema es identificar estas aplicaciones. De hecho, según el equipo y su sistema operativo, la aplicación puede ser un programa, una tarea, un proceso, etc. esta capa contiene dos protocolos: **TCP Y UDP**

**Capa de aplicacion:**  Contiene las aplicaciones de red que permiten la comunicación mediante las capas inferiores. Por lo tanto, el software en esta capa se comunica mediante uno o dos protocolos de la capa inferior (la capa de transporte), es decir, TCP o UDP. 


***
**TCP:** es un protocolo orientado a la conexion, cuando un maquina A envia datos a una maquina B, la maquina B es informada y debe de confirmar la recepcion de estos paquetes.


**UDP:** es un protocolo no orientado a la conexion, es decir si una maquina A envia paquetes a una maquina B , el flujo es unidireccional y no requiere que la maquina B confirme o acepte el envio, y no es necesario una conexion establecida entre ambas. como consecuencia se puede perder o dañar parte de la informacion.

**ICMP:** se usa para manejar mensajes de error y de control necesarios para los sistemas de la red, informando con ellos a la fuente original para que evite o corrija el problema detectado, este controla si un paquete no puede alcanzar su destino, si su vida ha expirado, si el encabezamiento lleva un valor no permitido, si es un paquete de eco o respuesta, etc. 

***
**Dominios:** son los nombres que permiten identificar a empresas, personas, organizaciones... en Internet. Un dominio permite visitar páginas Web o disponer de cuentas de correo electrónico entre otras funciones.

**Dominios Genericos:** son aquellos que no se ajustan a un pais determinado, como por ejemplo los conocidos dominios .com, .net, o .info, o los menos utilizados .edu o .mil.

**Dominios Territoriales:** son dominios de primer nivel que están asociados a un pais en concreto, como pueden ser el .es de España, el .fr de Francia, el .co de colombia, etc.

**FTP:** es un protocolo para intercambiar archivos en internet, utiliza los protocolos de internet TCP/IP para la transferencia de datos, y se utiliza principalmente para descargar archivos de un servidor o para subir un archivo a un servidor a travez de internet.

**Telnet:** acronimo de Telecomunication Network, se trata de un protocolo utilizado para acceder a una computadora y manejarla de forma remota, el cual se realiza en modo terminal con una serie de comandos. su principal problema es la seguridad de los datos, ya que la informacion viaja por la red sin cifrarse.


***
**Direccionamiento en Internet:**  Para que dos sistemas conectados a Internet se puedan comunicar entre sí, es necesario que puedan ser identificados, y que los sistemas intermedios (routers) sean capaces de transmitir correctamente los paquetes de datos desde el origen hasta el destino.
 
En Internet la identificación se realiza mediante direcciones IP. Por este motivo al modo de identificar a las entidades en Internet se le llama direccionamiento IP.