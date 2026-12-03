# 2. Desarrollo práctico

## 2.1 Entorno de trabajo

Para la realización de esta práctica se parte de una máquina virtual con **Ubuntu 24.04.5.1 LTS** (con nombre de equipo `dd-ubuntu-DAW2`), ejecutándose sobre un sistema anfitrión **Linux Mint**, en la que ya se encuentra instalado y operativo el servidor web Apache2. Todas las pruebas de acceso y verificación se realizan desde el navegador web y la terminal del equipo cliente.

## 2.2 Creación del sitio web personalizado

En su configuración inicial, Apache sirve los archivos alojados en `/var/www/html` a través del sitio definido en `000-default.conf`. En lugar de sobrescribir esa página base, la buena práctica consiste en crear un directorio y una configuración independientes. De este modo, el sitio por defecto permanece intacto y el servidor queda preparado para alojar múltiples webs simultáneamente.

**1. Creación del directorio raíz del proyecto:**

```bash
sudo mkdir -p /var/www/gci/
```

El nombre de la carpeta (`gci`) es totalmente arbitrario; lo fundamental es que coincida exactamente con la ruta que especificaremos más adelante en la directiva `DocumentRoot`.

**2. Creación del documento HTML principal:**

```bash
cd /var/www/gci/
sudo nano index.html
```

Es imprescindible anteponer `sudo` porque el directorio `/var/www` pertenece al usuario `root`. Sin privilegios de administración, el editor abriría el fichero en modo solo lectura y no permitiría guardar los cambios.

**3. Redacción del contenido de prueba:**  
Se escribe una estructura HTML5 válida corrigiendo el cierre de las etiquetas `<p>` e incluyendo la codificación UTF-8 para evitar problemas visuales con tildes o caracteres como la «ñ»:

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <title>Web de Miguel Aragonés Martín-Lorente</title>
</head>
<body>
  <h1>Bienvenido a la web de Miguel Aragonés Martín-Lorente</h1>
  <p>Esta página se sirve desde Apache2 en Ubuntu 24.04.5.1.</p>
  <p>Práctica de despliegue web — 2º DAW (IES Juan Bosco).</p>
</body>
</html>
```

## 2.3 Configuración del VirtualHost

Un *VirtualHost* (alojamiento virtual) permite que Apache identifique qué carpeta debe mostrar en función del nombre de dominio que solicite el cliente. Para agilizar el proceso, se duplica el archivo de configuración por defecto como plantilla:

```bash
cd /etc/apache2/sites-available/
sudo cp 000-default.conf gci.conf
sudo nano gci.conf
```

Dentro del fichero `gci.conf`, se ajustan las siguientes directivas principales:

| Directiva | Valor asignado | Función |
|---|---|---|
| `ServerAdmin` | `miguel.aragones@iesjuanbosco.es` | Dirección de contacto mostrada en las páginas de error del servidor. |
| `DocumentRoot` | `/var/www/gci/` | Ruta absoluta del directorio donde residen los archivos del sitio web. |
| `ServerName` | `gci.example.com` | Nombre de dominio por el cual Apache reconocerá este alojamiento virtual. |

La directiva `ServerName` no figura en la plantilla original, por lo que debe añadirse manualmente. Sin ella, Apache no sabría diferenciar este sitio del alojamiento por defecto y serviría siempre el primero que encuentre.

## 2.4 Activación del sitio y resolución local

Una vez guardado el archivo de configuración, se habilita el sitio y se recarga el servicio:

```bash
sudo a2ensite gci.conf
sudo apache2ctl configtest
sudo systemctl reload apache2
```

* El comando `a2ensite` crea un enlace simbólico desde `/etc/apache2/sites-available/` hacia `/etc/apache2/sites-enabled/`, que es el directorio que Apache lee realmente al arrancar.
* Antes de aplicar los cambios, `apache2ctl configtest` comprueba que no haya errores de sintaxis (devolviendo `Syntax OK`). Si aparece la advertencia `AH00558` indicando que no se ha podido determinar el nombre de dominio completo del servidor, puede ignorarse o silenciarse añadiendo `ServerName localhost` en `/etc/apache2/apache2.conf`.
* El comando `reload` aplica la nueva configuración sin interrumpir las conexiones activas.

**Configuración de la resolución de nombres (`hosts`):**  
Dado que `gci.example.com` es un dominio de prueba que no existe en los servidores DNS públicos de Internet, es necesario asociarlo manualmente a la dirección del servidor en el archivo `hosts` del equipo cliente (Linux Mint / Ubuntu):

* **Ruta en Linux / macOS:** `/etc/hosts`
* **Ruta en Windows:** `C:\Windows\System32\drivers\etc\hosts` (abierto como administrador)

```text
<direccion-del-servidor>   gci.example.com
```

Sin esta entrada, el navegador devolverá un error de resolución DNS al intentar localizar el dominio.

## 2.5 Problemas encontrados

| Problema | Causa | Solución |
|---|---|---|
| **Error de permisos al guardar `index.html`** | El directorio `/var/www` es propiedad de `root` y se intentó editar como usuario estándar (`vboxuser`). | Abrir el editor con privilegios mediante `sudo nano /var/www/gci/index.html`. |
| **El navegador no encuentra `gci.example.com`** | El dominio de ejemplo no está registrado en DNS públicos y el cliente no sabía a qué máquina dirigir la petición. | Añadir la asociación entre la dirección del servidor y `gci.example.com` en el archivo `/etc/hosts` del cliente. |
| **Aviso `AH00558` al recargar Apache** | Apache no tiene definida una directiva `ServerName` global en su configuración principal. | Comprobar que `configtest` devuelve `Syntax OK` y definir `ServerName localhost` en `apache2.conf`. |

## 2.6 Banco de pruebas

| Nº | Prueba realizada | Resultado esperado | Resultado obtenido |
|---|---|---|---|
| 1 | Acceder mediante la dirección del servidor por HTTP | Se muestra la página por defecto de Apache2 (*It works!*). | `[X] Correcto` |
| 2 | Acceder a `http://gci.example.com` con el fichero `hosts` configurado | Se carga la web personalizada de Miguel Aragonés Martín-Lorente. | `[X] Correcto` |
| 3 | Acceder a `http://gci.example.com` sin la entrada en `hosts` | El navegador muestra un error de resolución de nombre (`DNS_PROBE_FINISHED_NXDOMAIN`). | `[X] Correcto` |
| 4 | Ejecutar `sudo apache2ctl configtest` en la terminal | La salida confirma que la sintaxis es válida (`Syntax OK`). | `[X] Correcto` |
| 5 | Comprobar acceso desde el equipo anfitrión (Linux Mint) | Resolución correcta del VirtualHost desde fuera de la máquina virtual. | `[X] Correcto` |
