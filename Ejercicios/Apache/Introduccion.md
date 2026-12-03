# Apache: despliegue, arquitectura y documentación de un servidor web

**Palabras clave:** Apache HTTP Server, servidor web, protocolo HTTP, módulos,
virtual hosts, código abierto, Nginx, IIS, Tomcat.

## 1. Introducción

### 1.1 Contexto

Este proyecto se enmarca dentro de la actividad académica de \[nombre del
centro educativo\], concretamente en el módulo de \[nombre de la
asignatura\], como parte de las prácticas evaluables del curso
\[curso\]. Se trata de un trabajo individual con un enfoque totalmente
práctico y educativo: la finalidad no es poner en marcha un servicio en
producción, sino entender desde dentro cómo opera uno de los pilares de
Internet y documentar paso a paso toda la experiencia.

### 1.2 Entorno: Apache HTTP Server

Un servidor web es un software que permanece a la escucha de las solicitudes
de los clientes (por lo general, navegadores web), las procesa bajo el
protocolo HTTP y devuelve el recurso pedido: ya sea un documento HTML, una
imagen, un fichero descargable o la salida generada tras ejecutar código en
el lado del servidor. Dentro de este ámbito, Apache HTTP Server es una de
las soluciones más veteranas, populares y extendidas en la historia de la red.

Su función principal es servir páginas y aplicaciones web, manejando tanto
recursos estáticos como contenido dinámico gracias a su compatibilidad con
intérpretes como PHP, Python o Perl. Sus puntos fuertes más destacados son:

-   **Diseño modular:** características clave como la redirección y
    reescritura de rutas (`mod_rewrite`), el cifrado mediante HTTPS (`mod_ssl`)
    o el soporte para PHP se añaden o quitan fácilmente mediante módulos.
-   **Alojamiento virtual (Virtual Hosts):** ofrece la posibilidad de gestionar
    múltiples dominios o sitios web independientes desde un único servidor físico.
-   **Configuración versátil:** su comportamiento se define a través de
    archivos de texto plano, permitiendo ajustes locales por carpeta mediante
    ficheros `.htaccess`.
-   **Compatibilidad multiplataforma:** se ejecuta sin problemas en sistemas
    Linux, Windows y macOS, siendo una pieza central en entornos tan conocidos
    como LAMP o XAMPP.
-   **Licencia libre:** es software de código abierto publicado bajo los
    términos de la licencia Apache 2.0.

Respecto a su origen, el desarrollo arrancó en 1995 a raíz de que varios
programadores decidieran mantener y parchear el antiguo servidor NCSA HTTPd,
que había sido abandonado. De aquella colaboración surgió el proyecto Apache
y, más adelante, en 1999, se fundó la Apache Software Foundation, una entidad
sin ánimo de lucro que hoy respalda tanto a este servidor como a decenas de
herramientas libres. Al haber liderado el mercado mundial durante décadas,
cuenta con una documentación inmensa y una comunidad de soporte muy sólida.

### 1.3 Alternativas

Aunque Apache es un estándar, existen otras tecnologías muy relevantes en el
sector que vale la pena mencionar:

-   **Nginx:** servidor web libre lanzado en 2004, concebido para gestionar
    miles de conexiones concurrentes manteniendo un uso muy bajo de memoria y
    CPU. Hoy en día es habitual verlo actuando como proxy inverso o
    balanceador de carga.
-   **IIS (Internet Information Services):** solución propietaria desarrollada
    por Microsoft e integrada en Windows Server. Destaca por su excelente
    acoplamiento con tecnologías de la misma casa, como ASP.NET, pero tiene la
    limitación de funcionar exclusivamente en entornos Windows.
-   **Apache Tomcat:** pese a compartir organización con Apache HTTP Server,
    cumple un rol diferente. Se trata de un contenedor de servlets y páginas JSP
    especializado en desplegar aplicaciones basadas en Java. En entornos reales
    suele trabajar junto a Apache o Nginx, dejando que estos sirvan los
    archivos estáticos mientras Tomcat procesa la lógica en Java.

### 1.4 Motivación

El propósito principal de esta práctica es puramente didáctico: asimilar la
arquitectura y el ciclo de vida de un servidor web mientras se elabora una
guía técnica estructurada. La elección de Apache responde a su madurez, su
filosofía de código abierto, la facilidad para encontrar guías y, sobre todo,
a que los fundamentos que utiliza (gestión de peticiones HTTP, carga de
módulos, hosts virtuales y directivas de configuración) son extrapolables a
cualquier otro servidor moderno. Dominar esta herramienta sienta las bases
para manejar con soltura cualquiera de las alternativas anteriores.

Por último, este ejercicio permite entrenar la redacción de documentación
técnica formal —organizada en introducción, desarrollo práctico, resultados
y conclusiones—, fomentando el buen hábito de registrar y citar las fuentes
bibliográficas a lo largo de todo el proceso.
