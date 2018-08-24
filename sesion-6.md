**Metodos para conexion con serverSockets:**

**Constructores**

-ServerSocket(int puerto)
-ServerSocket(int puerto, int longitudCola)
-ServerSocket(int puerto, int longitudCola, InetAdress direccion)

**Metodos de Instancia**

-Socket accept()

-void close()

-InetAdress getInetAdress()

-int getLocalPort()

-String toString()


***

Para establecer la comunicacion cliente/ servidor con java, se requieren dos partes:

**un componente servidor que debe:**

a) Establecer un ServerSocket asociado al puerto por el cual va a atender.

b) utilizar el metodo accept() para escuchar la solicitudes del cliente y crear un socket asociado a la solicitud.

c) Crear los flujos de entrada y salida que actuaran como canal de comunicaciones del lado del servidor.

d) realizar el proceso solicitado por el cliente.

e) enviar los resultados al cliente.

**un componente cliente debe:**

a) crear un socket asociado al servidor y al puerto donde se encuentra el servicio requerido

b) crear los flujos de entrada y salida que actuaran como canal de comunicacion del lado del cliente

c) enviar al servidor los datos que necesite para procesar su solicitud( si necesita)

d) recibir respuesta del servidor.


***

**Bases teoricas para la comunicacion de datos**

Mediante la variacion de alguna propiedad fisica como el voltaje o la corriente es posible transmitir informacion a través de cables. si representamos el valor de este voltaje o corriente como una funcion simple del tiempo f(t), podemos modelar el comportamiento de la señal y analizarlo matematicamente.


***

**Medios de transmision guiados**

el proposito de la capa fisica es transportar bits de una maquina a otra, se pueden usar varios medios fisicos para la transmision real, cada medio tiene su propio nicho en terminos de ancho de banda, retardo, costo, facilidad de instalacion y mantenimiento. a grandes rasgos , los medios se agrupan en medios guiados( como cable de cobre y fibra optica) y medios no guiados(como transmision inalambrica terrestre, los satélites, y laseres a traves del aire)

-**medios magneticos:** una de las mas comunes para transmitir datos de una computadora a otra es almacenarlos en cinta magnetica o medios removibles, transportar fisicamente la cinta o los discos a la maquina de destino y leerlos de nuevo (DVD) . este metodo es rentable para las aplicaciones en las que el ancho de banda alto o el costo por bit transportado es el factor clave.

-**par trenzado:** Normalmente se les conoce como un par de conductores de cobre aislados entrelazados formando una espiral. Es un enlace de comunicaciones. En estos el paso del trenzado es variable y pueden ir varios en una envoltura.
En este medio de transmisión encontramos a favor el hecho de ser prácticamente el más económico que se puede ubicar en el mercado actual, por otro lado es el más fácil de trabajar por lo que cualquier persona con un mínimo de conocimientos puede adaptarlo a sus necesidades.

-**cable coaxial:** El cable coaxial es un medio de transmisión relativamente reciente y muy conocido ya que es el más usado en los sistemas de televisión por cable. Físicamente es un cable cilíndrico constituido por un conducto cilíndrico externo que rodea a un cable conductor, usualmente de cobre.
Es un medio más versátil ya que tiene más ancho de banda (500Mhz) y es más inmune al ruido. Es un poco más caro que el par trenzado aunque bastante accesible al usuario común.

-**Fibra optica:**  es el mejor medio físico disponible gracias a su velocidad y su ancho de banda, pero su inconveniente es su coste.



