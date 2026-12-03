# Diario de aprendizaje — Unidad 3

## Qué he trabajado

En esta unidad me he centrado en la administración de **Apache HTTP Server**, realizando prácticas de despliegue, configuración y seguridad sobre Ubuntu. He comprendido cómo gestiona el servidor las peticiones HTTP y cómo estructura su funcionamiento a través de módulos, directivas y alojamientos virtuales (*VirtualHosts*).

## Proceso de los ejercicios

Comencé analizando la base teórica: qué es un servidor web, cuáles son los puntos fuertes de Apache y en qué se diferencia de otras soluciones como Nginx o Tomcat.

A continuación, publiqué una web propia en un directorio independiente dentro de `/var/www`, creando su archivo `index.html` y configurando un *VirtualHost* específico sin alterar el sitio por defecto. Durante esta fase fue clave controlar los permisos de escritura como administrador y verificar la sintaxis de las rutas.

Para cerrar la práctica, configuré el cifrado **HTTPS** activando los módulos `ssl` y `headers`, generando un certificado autofirmado y definiendo un bloque para el puerto 443 con redirección automática desde HTTP. Finalmente, validé que todo funcionara correctamente mediante el navegador y `curl`.

## Dificultades y aprendizaje

El mayor reto fue cuidar al detalle la sintaxis de los ficheros de configuración y gestionar los permisos en `/var/www`. También he aprendido la diferencia práctica entre un certificado autofirmado (válido para pruebas locales, aunque genere aviso de seguridad en el navegador) y uno emitido por una Autoridad de Certificación (CA) como Let's Encrypt con Certbot para entornos reales.

## Qué me llevo de la unidad

Ahora domino la diferencia entre servir contenido en texto plano y protegerlo mediante TLS, entendiendo qué papel juega cada elemento: módulos, *VirtualHosts*, certificados y claves privadas. Además, he comprobado lo útil que es ir documentando y verificando cada paso para detectar fallos rápidamente.

## Ejercicios de la unidad

1. [Apache: instalación, funcionamiento y conceptos](../Ejercicios/Apache/introduccion_apache.md)
2. [Desarrollo: creación de una web personalizada](../Ejercicios/Apache/desarrollo_apache.md)
3. [Memoria: implementación de HTTPS en Apache2](../Ejercicios/Apache/memoria_https_apache2.md)
