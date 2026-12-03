# Diario de aprendizaje — Unidad 3

## Qué he trabajado

En esta unidad he profundizado en la administración y seguridad de servidores web desplegando **Apache2** sobre Ubuntu 24.04.5.1 LTS. He configurado un alojamiento virtual (*VirtualHost*) personalizado para el dominio local `://example.com` y he implementado el cifrado **HTTPS** mediante certificados autofirmados.

## Proceso de la práctica

En primer lugar, creé la estructura del sitio en `/var/www/gci` y configuré su archivo de sitio en `/etc/apache2/sites-available/gci.conf`, asociando el dominio en `/etc/hosts` para resolverlo en local.

Después, activé los módulos `ssl` y `headers`, generé un par de clave y certificado con OpenSSL y configuré el servidor para redirigir todo el tráfico del puerto 80 al puerto 443 con HSTS habilitado. Finalmente, verifiqué la redirección y el cifrado tanto desde el navegador como con el comando `curl`.

## Dificultades y aprendizaje

Los principales retos estuvieron en gestionar los permisos de escritura como `root` en `/var/www` y en incluir la extensión `subjectAltName` al crear el certificado, ya que los navegadores actuales la exigen para validar el dominio.

Con esta práctica he aprendido cómo Apache enruta peticiones hacia distintos sitios web y qué papel juegan los certificados digitales, las claves privadas y el protocolo TLS para proteger la comunicación.

## Qué me llevo de la unidad

Ahora soy capaz de desplegar un servidor web desde cero, estructurar múltiples sitios mediante *VirtualHosts* y asegurar el tráfico frente a interceptaciones forzando conexiones cifradas por HTTPS.

## Ejercicios de la unidad

 1.[Ejercicio Iniciacion Virtualizacion](InicializacionVirtualizacion/Ubuntu.md)

2.[Cuestionario Presentacion](Cuestionario/cuestionarioMiguel.pdf)
