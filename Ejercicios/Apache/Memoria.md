# Despliegue y configuración de HTTPS en Apache2 sobre Ubuntu

**Autor:**Migue Aragones Martin - Lorente 
**Centro / Asignatura:** IES Juan Bosco · Desarrollo de Aplicaciones Web · 2º DAW  
**Fecha:** 17 de noviembre de 2026  

## Resumen

Esta memoria detalla el estudio teórico y el despliegue práctico del protocolo HTTPS en un servidor web Apache2 ejecutándose sobre Ubuntu. En el bloque teórico se analiza el funcionamiento de las comunicaciones cifradas mediante TLS, se contrastan los certificados autofirmados con aquellos expedidos por una autoridad de certificación (CA) y se revisan los módulos de Apache involucrados. En la parte práctica se verifica el estado del servidor, se activan los módulos `ssl` y `headers`, se genera un certificado digital autofirmado con OpenSSL, se define un VirtualHost seguro en el puerto 443 y se configura la redirección automática desde HTTP. Finalmente, se valida todo el entorno mediante pruebas con el navegador web y la utilidad `curl`, comentando también cómo funcionaría la alternativa en producción con Let's Encrypt y Certbot.

**Palabras clave:** HTTPS, TLS, SSL, Apache2, certificado autofirmado, OpenSSL, Let's Encrypt, Certbot, VirtualHost, HSTS, Ubuntu.

## Índice

1. [Introducción](#1-introducción)
2. [Investigación teórica](#2-investigación-teórica)
3. [Implementación paso a paso](#3-implementación-paso-a-paso)
4. [Verificación y resultados](#4-verificación-y-resultados)
5. [Dificultades encontradas](#5-dificultades-encontradas)
6. [Conclusiones](#6-conclusiones)
7. [Bibliografía](#7-bibliografía)
8. [Anexos](#8-anexos)

---

## 1. Introducción

### 1.1 Contexto

Esta práctica se desarrolla en el **IES Juan Bosco**, dentro del módulo profesional de **Desarrollo de Aplicaciones Web (2º DAW)**, como ampliación directa de los ejercicios anteriores de administración de servidores web. Partiendo de un entorno donde ya operaba un sitio alojado mediante un VirtualHost (`gci.example.com`), el objetivo ahora es incorporar seguridad a nivel de transporte cifrando el tráfico entre cliente y servidor.

### 1.2 Objetivos

- Entender la arquitectura interna de HTTPS y su papel en la protección de datos.
- Diferenciar entre certificados autofirmados y certificados emitidos por una CA pública, valorando el escenario adecuado para cada uno.
- Activar los módulos necesarios en Apache2 y configurar un alojamiento virtual seguro.
- Implementar la redirección permanente del tráfico HTTP hacia HTTPS.
- Comprobar el correcto funcionamiento del cifrado tanto de forma visual en un navegador como desde la terminal.

### 1.3 Entorno de pruebas

| Elemento | Especificación |
|---|---|
| Sistema operativo servidor | Ubuntu 24.04.5.1 LTS |
| Servidor web | Apache/2.4.58 (Ubuntu) |
| Infraestructura | Máquina virtual (VirtualBox) sobre equipo anfitrión Linux Mint |
| Nombre de host / Dominio | `gci.example.com` (resolución local mediante `/etc/hosts`) |
| Cliente de pruebas | Navegador web en Linux Mint / Ubuntu y herramienta `curl` |

---

## 2. Investigación teórica

### 2.1 ¿Qué es HTTPS y cómo funciona?

HTTPS (*HyperText Transfer Protocol Secure*) es la variante segura del protocolo HTTP, en la que los datos viajan encapsulados dentro de un túnel cifrado mediante **TLS** (*Transport Layer Security*). Mientras que HTTP emplea por defecto el puerto **80**, HTTPS opera a través del puerto **443**. Aunque de forma coloquial se sigue hablando de «certificados SSL», este protocolo quedó obsoleto por vulnerabilidades de seguridad y en la actualidad se emplean las versiones TLS 1.2 y TLS 1.3.

El uso de HTTPS aporta tres pilares fundamentales de seguridad:

| Pilar | Descripción | Mecanismo técnico |
|---|---|---|
| **Confidencialidad** | Impide que terceros intercepten y lean la información transmitida. | Cifrado simétrico de los datos de sesión. |
| **Integridad** | Garantiza que los paquetes no han sido manipulados durante el tránsito. | Códigos de autenticación de mensajes (MAC / AEAD). |
| **Autenticación** | Confirma que el servidor al que nos conectamos es realmente quien afirma ser. | Certificado digital X.509 respaldado por una CA. |

**Fases resumidas del establecimiento de conexión (*TLS Handshake*):**

1. **ClientHello:** El cliente inicia la conexión indicando qué versiones de TLS y conjuntos de cifrado (*cipher suites*) soporta.
2. **ServerHello y Certificado:** El servidor escoge los parámetros criptográficos compatibles y envía su certificado digital junto con su clave pública.
3. **Validación:** El cliente verifica la firma del certificado, comprueba su periodo de validez y confirma que el dominio coincide con el solicitado.
4. **Intercambio de claves:** Mediante algoritmos como ECDHE, ambas partes negocian de forma segura una **clave de sesión simétrica** temporal.
5. **Transmisión cifrada:** Una vez cerrado el acuerdo, toda la comunicación HTTP se cifra utilizando dicha clave simétrica, optimizando el rendimiento.

### 2.2 Relevancia en la seguridad web moderna

- **Protección contra *sniffing*:** Evita que credenciales, tokens de sesión o datos personales viajen en texto claro por redes compartidas o públicas.
- **Mitigación de ataques *Man-in-the-Middle* (MitM):** Al verificar la identidad del servidor, se bloquea la suplantación de identidad por parte de atacantes intermedios.
- **Estándar web actual:** Los navegadores modernos alertan al usuario cuando un sitio carece de HTTPS y bloquean ciertas APIs avanzadas (geolocalización, Service Workers, cámara) en conexiones no cifradas.
- **Posicionamiento y confianza:** Los motores de búsqueda penalizan las páginas sin cifrar y los usuarios perciben el candado como una garantía básica de seguridad.

Como capa adicional de endurecimiento (*hardening*), se emplea la cabecera **HSTS** (*HTTP Strict Transport Security*), que ordena al navegador recordar durante un tiempo establecido que solo debe comunicarse con ese dominio mediante HTTPS.

### 2.3 Certificados autofirmados frente a Autoridades de Certificación (CA)

| Característica | Certificado Autofirmado | Certificado emitido por CA (ej. Let's Encrypt) |
|---|---|---|
| **Entidad emisora** | El propio administrador del servidor. | Una Autoridad de Certificación reconocida mundialmente. |
| **Confianza en navegadores** | **Nula** por defecto (muestra alerta de seguridad). | **Total** (validado automáticamente sin advertencias). |
| **Coste económico** | Gratuito. | Gratuito en opciones como Let's Encrypt; de pago en CA comerciales. |
| **Requisitos previos** | Ninguno (funciona en redes aisladas o dominios ficticios). | Dominio público registrado y servidor accesible desde Internet. |
| **Periodo de validez** | Configurable libremente (ej. 365 días). | Acotado (90 días en Let's Encrypt, automatizable con Certbot). |
| **Escenario ideal** | Entornos de desarrollo, laboratorios e intranets. | Sitios web y aplicaciones accesibles en producción. |
| **Nivel de cifrado** | Idéntico (depende del algoritmo y tamaño de clave). | Idéntico. |

Es importante destacar que un certificado autofirmado **no cifra peor** que uno comercial; la única diferencia radica en la cadena de confianza. Como ningún tercero de confianza avala la identidad del servidor, el navegador advierte al usuario antes de continuar.

### 2.4 Módulos de Apache2 involucrados

| Módulo | Propósito | Estado / Necesidad |
|---|---|---|
| `mod_ssl` | Provee el soporte criptográfico SSL/TLS y habilita directivas como `SSLEngine` o `SSLCertificateFile`. | Imprescindible |
| `mod_headers` | Permite inyectar y manipular cabeceras de respuesta HTTP (como `Strict-Transport-Security`). | Recomendado |
| `mod_alias` | Habilita la directiva `Redirect` para redirigir peticiones HTTP a HTTPS. | Activo por defecto |
| `mod_rewrite` | Ofrece redirecciones avanzadas mediante expresiones regulares. | Opcional |
| `mod_socache_shmcb` | Gestiona la caché de sesiones SSL en memoria compartida para acelerar reconexiones. | Dependencia de `mod_ssl` |

---

## 3. Implementación paso a paso

### 3.1 Instalación y comprobación inicial de Apache2

En primer lugar, se actualiza el índice de paquetes del sistema y se instala el servidor web Apache2:

```bash
sudo apt update
sudo apt install apache2
```

A continuación, se verifica que el demonio `apache2.service` esté activo, se consulta la versión exacta instalada (`Apache/2.4.58`) y se comprueba mediante `ss` que está escuchando peticiones en el puerto TCP 80:

```bash
sudo systemctl status apache2
apache2 -v
sudo ss -tlnp | grep apache2
```

![Estado de Apache2 activo](https://github.com/user-attachments/assets/d648b4d0-991b-41d5-ae08-64e829cbb15c)

*Figura 1. Verificación del servicio `apache2.service` activo, versión 2.4.58 y escucha en el puerto 80.*

### 3.2 Activación de los módulos SSL y Headers

Para que Apache pueda gestionar conexiones cifradas y enviar cabeceras de seguridad, se habilitan los módulos `ssl` y `headers` y se reinicia el servicio por completo para aplicar los cambios en la arquitectura del servidor:

```bash
sudo a2enmod ssl headers
sudo systemctl restart apache2
```

Se confirma que ambos módulos figuran como cargados (`shared`) en la configuración en ejecución:

```bash
apache2ctl -M | grep -E "ssl|headers"
```

![Módulos habilitados](https://github.com/user-attachments/assets/8f51b7ff-baf9-49f5-b867-fa01dfbf0fab)

*Figura 2. Comprobación de `ssl_module` y `headers_module` cargados tras reiniciar Apache2.*

### 3.3 Generación del certificado digital

#### Opción A: Certificado autofirmado con OpenSSL (implementada)

Dado que el entorno de laboratorio utiliza el dominio ficticio `gci.example.com` sin exposición a Internet, se opta por generar un par de clave privada y certificado autofirmado mediante `openssl`, incluyendo la extensión `subjectAltName` (SAN) exigida por los navegadores actuales:

