# INCREASED SECURITY

Actualmente, en un entorno globalizado y siendo la informática la meca del desarrollo tecnológico, social y económico, en todos los niveles, los ataques informáticos de “Hackers” y/o agentes maliciosos automatizados se han popularizado e incrementado, en todos los aspectos, siendo objetivo cualquier entidad y/o persona, desde telefonía celular hasta aplicaciones de alto nivel y/o entidades gubernamentales.

Derivado de una tendencia global a elevar los estándares de protección de la información y al acceso de esta, para evitar ataques y/o “exploits” maliciosos que comprometan la integridad de los datos y valores registrados en nuestra plataforma CloudLoggerSCADA, le garantizamos a nuestros usuarios que se cuentan con las siguientes medidas de seguridad incrementada (a partir de la última versión):


## CERTIFICACIÓN SSL DE 256 BITS DE ENCRIPTACIÓN.

La plataforma cuenta con certificado SSL, que es emitido y firmado por una autoridad reconocida a nivel mundial y con validez oficial, esto actualmente es implementado de manera automática desde el inicio de operación de nuestros servicios en nuestros servidores y el beneficio inmediato ha sido que garantizamos la seguridad de los datos que se transfieren entre su PC / tableta / teléfono inteligente y nuestra Plataforma CloudLogger SCADA gracias a la encriptación de 256 bits de nuestro certificado VIGENTE, además de que de acuerdo a los estándares internacionales actuales y de última generación nuestra Plataforma CloudLoggerSCADA tiene una conexión segura.


## REGISTRO DE GEO POSICIÓN DE USUARIOS OBLIGATORIO

Actualmente los navegadores web de última generación permiten el acceso a la ubicación e IP del usuario únicamente si la plataforma CloudLoggerSCADA cuenta con un certificado SSL vigente y válido, la encriptación de 256 bits que nos otorga el certificado SSL garantiza que la información adquirida de geo posición se registra en nuestra base de datos de forma encriptada y asegurada, sin estar expuesta a ataques maliciosos y/o intercepción de datos.


## AVISO DE NOTIFICACIÓN DE ACEPTACIÓN DE COOKIES

Hoy día las “cookies” son parte fundamental de la experiencia del usuario y siempre han estado presentes en nuestra plataforma CloudLoggerSCADA, aunque no es una medida de seguridad en orden de mantener una línea de transparencia, hacemos de su conocimiento la existencia de las mismas en nuestra plataforma CloudLoggerSCADA mediante un aviso en la interfaz de la aplicación en todas sus versiones (a excepción de la API), siguiendo la normatividad vigente a nivel mundial, tendencia, tales como: RGPD, ePrivacy, Reglamento de la Ley Federal de Protección de Datos Personales en Posesión de los Particulares (México),  Lineamientos del Aviso de Privacidad publicados el 17 de enero del 2013  en el DOF por la Secretaría de Economía (México). Los navegadores web de Última generación permiten tanto conocer, administrar, borrar y bloquear las “cookies” creadas por el sistema, sin embargo, específicamente en nuestra plataforma CloudLoggerSCADA, es un requerimiento su utilización a fin de mantener características como el inicio de sesión prolongado.


## SOP Y CORS VÍA API DE CLOUDLOGGERSCADA

El acceso a CloudLoggerSCADA, a través de la API, actualmente es únicamente posible a través de una conexión segura y cifrada mediante SSL (Certificado SSL) y sujeta a SOP (Same Origin Policy), lo que garantiza que la comunicación entre servidores será originada con recursos del mismo servidor, sin embargo a solicitud de nuestros clientes podemos ofrecer el agregado del control de Acceso CORS, siempre y cuando se evalué y se ratifique que el riesgo de tener origines de fuentes desconocidas es aceptado por el cliente al permitirse “cross origin requests”.


## CONCIENCIA EN CUANTO A VULNERABILIDADES Y/O ATAQUES

Actualmente tenemos 2 clases de ataques a los que CloudLoggerSCADA puede estar expuesto y perpetrados por Hackers, personal malicioso, terceros y/o terroristas informáticos:

1. El ataque donde no se conocen los datos de acceso al sistema (“passwords”) en los diferentes niveles de este (servidor virtual, base de datos, servidor web, microservicios e interfaz de visualización), este tipo de ataques normalmente provienen de entidades “Random” que buscan lograr un ataque y obtener algún beneficio, es también posible que provengan de ex miembros de la organización blanco del ataque, conocidos de la organización, terceros e incluso competencia corporativa. En estos ataques se intenta descifrar los permisivos mediante un diccionario iterando diferentes palabras conocido como ataque de fuerza bruta por diccionario. El certificado SSL es una medida que evita en un % este tipo de ataques dado que para que el atacante pueda intentar descifrar los datos de acceso a cualquier nivel de la aplicación iterar combinaciones de posibles “passwords” de acceso, tendría que contar con un certificado SSL valido para poder establecer una conexión, por lo que podríamos rastrear el origen del ataque con facilidad dado del registro del certificado SSL en una entidad válida. El % restante de ataques de este tipo lo mitigamos mediante la utilización de firewalls físicos en nuestros centros de datos y de software así como una robustez a nivel aplicación que no permite hacer un “browsing” en el sistema por lo que de esta forma garantizamos la seguridad para esta clase de ataques. Adicionalmente ofrecemos a nuestros clientes el filtro de “CloudFlare” mediante un proxy que bloquea / filtra los accesos al sitio web mediante puntos de verificación previos al ingreso, de esta forma se evita por completo un ataque automatizado, esta opción sin embargo representa un costo adicional y es recomendado únicamente en sistemas de gran escala (más de 10,000 tags) y con más de 60 usuarios concurrentes.
 
2. El ataque donde el atacante conoce los datos de acceso al sistema (“passwords”) a nivel aplicación o interfaz de visualización, este tipo de ataques normalmente vienen de ex miembros de la organización blanco del ataque, conocidos de la organización, terceros e incluso competencia corporativa. En estos ataques, utilizando información de acceso privilegiada se pretende borrar y/o dañar la información a la cual se tenga disponibilidad a fin de volverla inutilizable. Para mitigar este riesgo, implementamos el registro de la geo posición como Obligatorio de tal forma que, si los ingresos de usuarios no son dentro de la periferia típica del cliente, podemos detectar un posible acceso no deseado e inmediatamente restringir y ubicar geográficamente al atacante o al origen del ataque.

## CONTEXTO EN MÉXICO Y LA INDUSTRIA PETROLERA NACIONAL

En términos globales siempre han existido los ataques por parte de hackers, no es una novedad, sin embargo, recientemente en México, ha habido ataques a Pemex pilar de la industria petrolera nacional e incluso a la Secretaría de Hacienda, esto revela que cualquier sistema está expuesto. Dado este panorama y en un esfuerzo para brindar a nuestros clientes y clientes finales el mayor % de seguridad en su información implementamos la seguridad incrementada en nuestra plataforma CloudLoggerSCADA, nuestro objetivo es que nuestros clientes y usuarios tengan la certeza y confíen en que cuentan con todos los mecanismos para reducir al máximo posible el riesgo de un ataque y la vulneración de su información.


