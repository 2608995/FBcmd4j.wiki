Welcome to the FBcmd4j wiki!

Descripción:

El participante aplicará sus conocimientos obtenidos en el curso para crear un cliente de Facebook en línea de comando en Java con Facebook4J y otras librerías de código libre, donde pueda realizar cuatro operaciones básicas: obtener el newsfeed, obtener el wall y poder guardar la salida en un archivo; publicar estado y publicar un link. Además de configuración de la aplicación en Java y en Facebook.

Objetivo.

Crear un cliente de Facebook en línea de comando en Java con Facebook4j y otras librerías de código libre, donde pueda realizar cuatro operaciones básicas, además de configuración de la aplicación en Java y Facebook. 
3. Investigación.
Para interactuar con Facebook mediante cualquier aplicación, se requiere ser parte de la red de desarrolladores de Facebook (https://developers.facebook.com/ ). Como parte de esta entrega incluirás: 
1. La creación de una aplicación en Facebook. Documentar los pasos a seguir para crear la aplicación llamada “fbcmd4j”.

Documentación de los pasos a seguir para crear la aplicación llamada “fbcmd4j”.

•	Entramos a la página para crear una aplicación de Facebook.

•	Creamos nuestra aplicación en este caso se llama fbcmd4j

3. Investigación.
2. Lista de permisos necesarios de acuerdo a los requerimientos previamente establecidos con base en la documentación del API (https://developers.facebook.com/docs/facebooklogin/permissions/v2.5 ). Investigar y explicar qué son y para qué son los siguientes proyectos de código libre:
• Facebook4J http://facebook4j.org/en/index.html 
• Log4J2 http://logging.apache.org/log4j/2.x/

Para nuestra aplicación requerimos los siguientes permisos:

public_profile (valor predeterminado)
Permite el acceso a un subconjunto de elementos que son parte del perfil público de una persona. De forma predeterminada, el perfil público se refiere a las siguientes propiedades del objeto "User":
 
id
name
first_name
last_name
age_range
link
gender
locale
picture
timezone
updated_time
verified
 
En la web, public_profile queda implícito en todas las solicitudes y no es necesario incluirlo, aunque se recomienda declararlo. En iOS y Android se debe solicitar de forma manual como parte del proceso de inicio de sesión.
Solo se puede acceder a gender y locale, si la persona que es objeto de la consulta es la que usa la aplicación.
La persona que es objeto de la consulta utiliza la aplicación y es amiga de una persona que también la usa.
La persona que es objeto de la consulta utiliza la aplicación y no es amiga de otra persona que la usa, pero la aplicación incluye con la llamada un token de acceso de aplicación o un argumento appsecret_proof.
Solo se puede acceder a timezone y verified, si la persona que es objeto de la consulta es la que realiza la solicitud.
User_friends. 
Permite el acceso a la lista de amigos que también usan tu aplicación. Estos amigos se pueden encontrar en el perímetro "Friends" del objeto "User".
Para que una persona aparezca en la lista de amigos de otra, ambas debieron compartir su lista de amigos con la aplicación y dejar activado este permiso al iniciar sesión. Además, a ambos amigos se les debió solicitar el permiso user_friends durante el proceso de inicio de sesión.
Email
Permite el acceso a la dirección de correo electrónico principal de la persona mediante la propiedad email del objeto user.
No envíes spam a los usuarios. El uso que hagas del correo electrónico debe cumplir tanto las políticas de Facebook como la Ley CAN-SPAM.
Ten en cuenta que solicitar el permiso email no garantiza que obtendrás una dirección de correo electrónico. Por ejemplo, si alguien inicia sesión en Facebook con un número de teléfono en vez de con una dirección de correo electrónico, este campo podría estar vacío.
La aplicación puede utilizar este permiso sin necesidad de que Facebook lo revise.
Propiedades ampliadas del perfil
Estos permisos no son opcionales en el cuadro de diálogo de inicio de sesión durante el proceso de inicio de sesión; es decir, no son opcionales cuando se inicia sesión en la aplicación. Si quieres que sean opcionales, estructura la aplicación de modo que solo los solicite cuando sea absolutamente necesario y no durante el inicio de sesión.

3. Investigación.
Investigar y explicar qué son y para qué son los siguientes proyectos de código libre: 

•	Facebook4J (http://facebook4j.org/en/index.html) Documentar esta investigación.

Es una librería Java opensource (licencia Apache) NO oficial para acceder al API Graph de Facebook. Es una librería Java 100% y sin ninguna dependencia.
Soporta toda el API de Graph Facebook como podéis ver aquí: http://facebook4j.org/en/api-support.html :
· getAccounts()
· getActivities()
· getEvent()
· getFriendlist()
· getGroup()
· getUserLikes()
· …
Para usarla lo primero que debemos hacer es registrarnos como Developers en Facebook en https://developers.facebook.com 
 
Una vez completado el proceso
 
En Apps podré crear una nueva App:
 
Puedo elegir el tipo de aplicación, en nuestro caso seleccionaremos Sitio web.
 
Le daré un nombre y categoría y seleccionaré Skip QuickStart.
En la página principal de Dashboard ya veo mi App ID y mi App Secret que es la información que necesitaré para conectar vía Facebook
Enseguida debemos de obtener los Tokens que usaré, para eso nos dirigimos a Tools.
 
También se debe generar el User Token y darle permisos.
 
Por defecto los User Token generados por la web sólo duran 1 hora, para actualizar su expiración a 60 días puedo seguir los pasos indicados aquí (APIS como RestFB que veremos otro día tienen un API para hacerlo J).
Es importante conocer el significado de los tipos de Tokens: https://developers.facebook.com/docs/facebook-login/access-tokens#step1)
· User Access Token – The user token is the most commonly used type of token. This kind of access token is needed any time the app calls an API to read, modify or write a specific person’s Facebook data on their behalf.
· App Access Token – This kind of access token is needed to modify and read the app settings. It can also be used to publish Open Graph actions. Ç
· Page Access Token – These access tokens are similar to user access tokens, except that they provide permission to APIs that read, write or modify the data belonging to a Facebook Page.
· Client Token – The client token is an identifier that you can embed into native mobile binaries or desktop apps to identify your app. The client token isn’t meant to be a secret identifier because it’s embedded in applications.
https://developers.facebook.com/tools/debug/accesstoken/ en la que veo los permisos.

Para establecer los permisos nos dirigimos al Graph API Explorer de Tools.
 
Donde seleccionaremos el Get Access Token.
 
Y los permisos que deseamos:

•	Log4J2 http://logging.apache.org/log4j/2.x/ Documentar esta investigación.

Log4j para Creación de Eventos de Log
log4j es un framework que ofrece una forma jerárquica de insertar sentencias de log dentro de una aplicación Java. Con él, se tienen disponibles múltiples formatos de salida, y múltiples niveles de información de log.

Usando un paquete dedicado para realizar el log, se elimina la carga de mantener cientos de sentencias "System.out.println", al mismo tiempo que el logging puede ser controlado en tiempo de ejecución por scripts de configuración.

log4j tiene tres componentes principales:
Loggers
Appenders
Layouts

Estos tres tipos de componentes trabajan juntos para permitir a los desarrolladores hacer el log de mensajes de acuerdo al tipo y nivel de mensaje, controlar en tiempo de ejecución como es que estos mensajes son formateados y dónde son reportados.

Loggers
Los loggers son los componentes más esenciales del proceso de logging. Son los responsables de capturar la información de logging.

Los loggers son entidades con nombre. Los nombres de los loggers son case-sensitive y siguen una regla jerárquica de nombres: Se dice que un logger es un ancestro de otro logger si su nombre, seguido de un punto, es un prefijo del nombre del loggerdescendiente. Un logger se dice que es padre de un logger hijo si no hay ancestros entre él mismo y el logger descendiente.

Por ejemplo, el logger "com.foo" es padre del logger "con.foo.Bar". De forma similar, "java" es pariente de "java.util" y ancestro de "java.util.Vector".

Los loggers pueden tener niveles asignados. Los niveles normales que puede tener un logger son, de menor a mayor prioridad:
TRACE: Se usa para información más detallada que el nivel debug.
DEBUG: Se utiliza para mensajes de información detallada que son útiles para debugear una aplicación.
INFO: Se utiliza para mensajes de información que resaltan el progreso de la aplicación de una forma general.
WARN: Se utiliza para situaciones que podrían ser potencialmente dañinas.
ERROR: Se usa para eventos de error que podrían permitir que la aplicación continúe ejecutándose.
FATAL: Se usa para errores muy graves, que podrían hacer que la aplicación dejara de funcionar.

Además hay otros dos niveles especiales que son:
ALL: Tiene el nivel más bajo posible y se usa para activar todo el logging.
OFF: Tiene el nivel más alto posible y se usa para evitar cualquier mensaje de log

Una petición de logging está habilitada si su nivel es mayor que o igual que el nivel de su logger. De otra forma se dice que la petición está deshabilitada. El comportamiento de los loggers es jerárquico. 

Esto quiere decir que si establecemos el nivel de log en "DEBUG" se mostrarán los mensajes de nivel "DEBUG", "INFO", "WARN", "ERROR", y "FATAL". Si, por el contrario, establecemos el nivel en "ERROR", solo se mostrarán los mensajes de nivel "ERROR", y "FATAL".

Appenders
log4j permite a las peticiones de logging envíen sus mensajes a múltiples destinos. En lenguaje de log4j, un destino de salida es llamado un appender. Existen appenders para la consola, archivos, sockets, JMS, correo electrónico, bases de datos, etc. Además también es posible crear appenders propios.

Los appenders disponibles son:
AsyncAppender: Permite enviar los mensajes de log de forma asíncrona. Este appender recolectará los mensajes enviados a los appenders que estén asociados a él y los enviará de forma asíncrona.
ConsoleAppender: Envía los eventos de log a System.out or System.err
FileAppender: Envía los eventos de log a un archivo
DailyRollingFileAppender: Extiende FileAppender de modo que el archive es creado nuevamente con una frecuencia elegida por el usuario
RollingFileAppender: Extiende FileAppender para respaldar los archivos de log cuando alcanza un tamaño determinado
ExternallyRolledFileAppender: Escucha en por un socket y cuando recibe un mensaje, lo agrega en un archivo, después envía una confirmación al emisor del mensaje.
JDBCAppender: Proporciona un mecanismo para enviar los mensajes de log a una base de datos.
JMSAppender: Publica mensajes de log como un tópico JMS.
LF5Appender: Envía los mensajes de log a una consola basada en swing.
NTEventLogAppender: Agrega los mensajes a un sistema de eventos NT (solo para Windows)
NullAppender: Un appender que no envía los mensajes a ningún lugar.
WriterAppender: Envía los eventos de log a un Writer o a un OutputStream dependiendo de la elección del usuario.
SMTPAppender: Envía un e-mail cuando ocurre un evento específico de logging, típicamente errores o errores fatales.
SocketAppender: Envía un objeto LoggingEvent a un servidor remoto, usualmente un SocketNode.
SocketHubAppender: Envía un objeto LoggingEvent a un servidor remoto de log.
SyslogAppender: Envía mensajes a un demonio syslog remoto
TelnetAppender: Es un appender que se especializa en escribir a un socket de solo lectura.

Un logger puede tener asociado más de un appender.

Layouts
Son los responsables de dar formatos a los mensajes de salida, de acuerdo con lo que el usuario quiera.

Permiten presentar el mensaje con formato para mostrarlo en la consola o guardarlo en un archivo de texto, en una tabla HTML, un archivo XML, etc.

Ahora veremos cómo hacer uso de todo esto en un ejemplo. 

Lo primero que debemos hacer es descargar la última versión de log4j, que actualmente es la "1.2.16". Podemos descargarla del sitio de log4j. Una vez que realicemos la descarga extraemos, del archivo comprimido, el jar "log4j-1.2.16.jar" que es el único necesario.

Ahora creamos un nuevo proyecto en NetBeans. Para esto vamos al Menú "File->New Project...". En la ventana que se abre seleccionamos la categoría "Java" y en el tipo de proyecto "Java Application". Le damos una ubicación y un nombre al proyecto, en mi caso será "log4j". Nos aseguramos que las opciones "Create Main Class" y "Set as Main Project" estén habilitadas. Presionamos el botón "Finish" y veremos aparecer en el editor nuestra clase "Main". En mi caso la clase "Main" se llamará "Principal".

Lo siguiente que debemos hacer es agregar el jar de log4j a nuestro proyecto, para esto hacemos clic derecho sobre el nodo "Libraries" de nuestro proyecto y hacemos clic sobre la opción "Add JAR/Folder…" y en la ventana que aparece seleccionamos el jar de log4j.
 
El Java API es un conjunto de componentes y utilerías incluidos en la distribución de Java®, compuestos en librerías. Este es uno de los elementos cruciales para desarrollar aplicaciones en Java®, pues proporciona información acerca de las clases, interfaces, dependencias entre las librerías, errores y excepciones incluidas. En la siguiente tabla, se muestran algunos ejemplos de las librerías del API de Java®.

Java.io: Provee soporte de IO (entrada/salida): archivos, teclado, redes, serialización, sistema de datos.
Java.lang: Funcionalidad básica para el lenguaje de programación Java®.
Java.Util: Contiene los elementos de colecciones y otras utilerías como jar, zip, etc.

Una clase contiene constructores que se invocan para crear objetos del modelo de clases, y normalmente se utilizan para declarar los valores por default de las variables de la instancia. La declaración de los Constructores es similar a las de métodos, pero cuenta con el mismo nombre de la clase y no tiene valores de devolución, por ejemplo:
NetworkCard nic1 = new NetworkCard();
Método “main” (palabra reservada del lenguaje Java®)
El punto de entrada para ejecutar programas se llama método main, el cual puede definirse en cualquier clase y siempre será definido como se muestra a continuación (Baesens, 2015):

public static void main (String[] args){
}
Para iniciar con la exploración de paquetes de Java® SE, java.lang proporciona clases que son fundamentales y de estas se puede resaltar:
•	java.lang.object. Esta clase es la representación mínima de un objeto y todas las clases creadas heredan sus propiedades y métodos, como clone() que crea y regresa  una copia del objeto, equals(Object obj) el cual indica si un objeto es igual a otro, finalize() que se encarga de determinar si no existen más referencias al objeto y es llamado por el gargbage collector,  y el comúnmente usado toString() el cual se encarga de regresar una representación del objeto en String, entre otros.
•	java.lang.String, java.lang.Integer, java.lang.Double, java.lang.Boolean, y todas las demás clases contenedoras de tipos de dato primitivo.
•	java.lang.StringBuilder, java.lang.StringBuffer. Clases para manipular strings; StringBuilder no es thread-safe y StringBuffer sí lo es. Tiene mejor desempeño en operaciones con strings que la misma clase String.
•	java.lang.System. Clase que provee una interfaz para interactuar con el sistema. Proporciona, por ejemplo, propiedades del ambiente, interacción con stdout, stdin y stderr.

Las clases java.io y java.nio contienen todo lo relacionado con entrada/salida de datos, por ejemplo, para leer el contenido de un archivo de texto. La nueva librería para trabajar con entrada y salida de datos, introducida en Java 8, es java.nio o New IO y comparado con las versiones anteriores de Java®.

El paquete java.util contiene un gran número de clases para manejar estructuras de datos en Java® y muchos de estos serán revisados en temas siguientes, por ejemplo, java.util.Collections cuenta con gran número de estructuras de datos que son descritas como alternativas de arreglos según Baesens (2015). 

La sentencia switch evalúa una sola variable y, dependiendo de su valor, ejecuta el bloque código (sentencias) establecido. Se pueden evaluar valores de tipo byte, short, int, char, enumeration y Strings.
En Java® todas las excepciones son representadas por clases, las cuales se derivan de una clase llamada Throwable, por lo tanto, si un error ocurre en el programa, un objeto de algún tipo de clase excepción es generado (Shildt, 2014).
Throw es la sentencia para lanzar la excepción y el objeto a lanzar debe ser una subclase de Throwable. La siguiente tabla, lista algunas de las subclases con su descripción, sin embargo, se recomienda consultar la documentación del API Java SE en la sección java.lang





