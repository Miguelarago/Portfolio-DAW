# Manual práctico de GitHub: flujos de trabajo y herramientas clave

**Autor:** Miguel Aragonés Martín-Lorente  
**Centro / Ciclo:** IES Juan Bosco · Desarrollo de Aplicaciones Web (2º DAW)  
**Curso académico:** 2025–2026  

---

## 1. Introducción

**GitHub** es la plataforma líder en alojamiento y gestión colaborativa de código fuente en la nube. Construida sobre el sistema de control de versiones distribuido **Git**, permite tanto a desarrolladores individuales como a equipos de ingeniería almacenar proyectos, auditar el historial de modificaciones y coordinar entregas de software.

Entre sus capacidades fundamentales destacan:

| Funcionalidad | Descripción |
|---|---|
| **Control de versiones** | Registro histórico completo de cada cambio realizado sobre los archivos del proyecto. |
| **Trabajo colaborativo** | Desarrollo paralelo mediante ramas independientes, revisión de código y *Pull Requests*. |
| **Alojamiento en la nube** | Gestión de repositorios públicos (código abierto) o privados con control de permisos. |
| **Planificación ágil** | Seguimiento de incidencias y tareas con *Issues*, tableros *Projects* y hitos (*Milestones*). |
| **Automatización (CI/CD)** | Ejecución automática de pruebas, compilaciones y despliegues mediante *GitHub Actions*. |
| **Identidad profesional** | Escaparate técnico para mostrar proyectos reales y contribuciones a la comunidad. |

A lo largo de este documento se detallan los procedimientos esenciales para operar con GitHub, combinando el uso de su interfaz web con los comandos de terminal más habituales.

---

## 2. Operaciones fundamentales paso a paso

### 2.1. Creación e inicialización de un repositorio

#### Opción A: Desde la interfaz web
1. Acceder a [github.com](https://github.com) con tu cuenta de usuario.
2. Desplegar el menú superior derecho (**+**) y seleccionar **New repository**.
3. Completar los parámetros básicos:
   - **Repository name:** identificador único del proyecto.
   - **Description:** breve resumen opcional sobre su finalidad.
   - **Visibilidad:** elegir entre **Public** o **Private**.
   - **Inicialización:** marcar **Add a README file** si se desea crear la portada desde el inicio.
4. Confirmar pulsando **Create repository**.

#### Opción B: Desde la línea de comandos (local a remoto)
```bash
git init mi_proyecto
cd mi_proyecto
git add .
git commit -m "Inicializar estructura base del proyecto"
git branch -M main
git remote add origin https://github.com
git push -u origin main
```

---

### 2.2. Clonación de un repositorio existente

Para descargar en local una copia íntegra de un repositorio remoto junto con todo su historial de commits y ramas:

```bash
git clone https://github.com
cd mi_proyecto
```

---

### 2.3. Gestión de directorios (crear y eliminar carpetas)

Dado que Git rastrea archivos y no directorios vacíos, GitHub no permite crear una carpeta sin contenido en su interior.

#### Crear un directorio
* **Desde la web:** Entrar en **Add file → Create new file**, escribir en el campo de nombre `ruta_carpeta/archivo.md`, añadir un texto breve y confirmar con **Commit new file**.
* **Desde la terminal:** Se emplea por convención un fichero oculto `.gitkeep` para forzar el seguimiento de una carpeta vacía:
  ```bash
  mkdir docs
  touch docs/.gitkeep
  git add docs/
  git commit -m "Crear directorio docs"
  git push origin main
  ```

#### Eliminar un directorio
* **Desde la web:** Abrir la carpeta en cuestión, desplegar el menú de opciones (**…**) arriba a la derecha, pulsar **Delete directory** y confirmar el commit.
* **Desde la terminal:**
  ```bash
  git rm -r nombre_carpeta
  git commit -m "Eliminar carpeta obsoleta"
  git push origin main
  ```

---

### 2.4. Creación y estructuración del archivo `README.md`

El fichero `README.md` actúa como carta de presentación del proyecto y se renderiza automáticamente en la página principal del repositorio.

1. En la raíz del proyecto, pulsar **Add file → Create new file** y nombrarlo exactamente `README.md`.
2. Redactar la documentación utilizando sintaxis **Markdown**:

```markdown
# Título del Proyecto

Descripción general de la aplicación y sus objetivos.

## Instalación

Pasos necesarios para desplegar el entorno en local.

## Uso

Ejemplos prácticos de ejecución.
```

3. Guardar los cambios mediante **Commit new file**.

> **Nota sobre enlaces internos:** Para enlazar otros documentos dentro del mismo repositorio basta con usar rutas relativas (por ejemplo: `[Consultar diario UT1](Diarios/Diario_UT1.md)`), o anclas `#nombre-seccion` para saltar a un apartado concreto dentro del mismo fichero.

---

### 2.5. Gestión de ramas (*Branches*)

Las ramas permiten aislar el desarrollo de nuevas características o correcciones sin poner en riesgo la estabilidad de la rama principal (`main`).

* **Crear y saltar a una nueva rama:**
  ```bash
  git checkout -b feature/nueva-funcionalidad
  ```
  *(Desde la web: desplegar el selector de ramas en la pestaña **Code**, escribir el nuevo nombre y pulsar **Create branch**).*
* **Volver a la rama principal:**
  ```bash
  git checkout main
  ```
* **Borrar una rama local ya fusionada:**
  ```bash
  git branch -d feature/nueva-funcionalidad
  ```

---

### 2.6. Registro y subida de cambios (`commit` y `push`)

El ciclo básico para confirmar modificaciones locales y publicarlas en GitHub consiste en:

```bash
git add .
git commit -m "Implementar validación de formularios en registro"
git push origin main
```

**Recomendaciones para redactar buenos mensajes de commit:**
* Emplear verbos en **infinitivo o imperativo** (*"Añadir..."*, *"Corregir..."*) en lugar de participios (*"Añadido"*).
* Ser concreto y descriptivo respecto al cambio realizado.
* Mantener el título por debajo de los **50 caracteres**.

---

### 2.7. Actualización del entorno local (`pull`)

Antes de comenzar a trabajar o subir nuevos commits, es fundamental sincronizar el repositorio local con los cambios que otros colaboradores hayan subido al servidor remoto:

```bash
git pull origin main
```

Si dos personas han modificado las mismas líneas de un archivo, Git detendrá la fusión y señalará los **conflictos** en el código para que se resuelvan manualmente antes de realizar un nuevo commit.

---

### 2.8. Integración mediante *Pull Requests* (PR)

Un *Pull Request* es una petición formal para revisar y fusionar los cambios de una rama secundaria hacia una rama principal.

1. Acceder a la pestaña **Pull requests** y pulsar **New pull request**.
2. Seleccionar la rama destino (**base**, habitualmente `main`) y la rama origen (**compare**).
3. Revisar línea por línea las diferencias (*diff*) propuestas.
4. Pulsar **Create pull request**, redactar un título claro junto con una explicación de los cambios y asignar revisores si procede.
5. Una vez validado, confirmar la integración pulsando **Merge pull request**.

---

### 2.9. Organización de tareas con *Issues* y *Projects*

* **Issues:** Sistema de registro para reportar errores (*bugs*), proponer mejoras o asignar tareas técnicas dentro del repositorio.
* **Projects:** Tableros visuales de estilo *Kanban* (con columnas como *To Do*, *In Progress* y *Done*) que se vinculan directamente a los *Issues* y *Pull Requests* para monitorizar el avance del proyecto.

---

### 2.10. Automatización básica con *GitHub Actions*

*GitHub Actions* permite definir flujos de trabajo (*workflows*) que se disparan automáticamente ante eventos del repositorio (como un `push` o un *Pull Request*).

1. Crear la ruta de directorios `.github/workflows/` en la raíz del proyecto.
2. Añadir un fichero de configuración en formato YAML (por ejemplo, `ci.yml`):

```yaml
name: Integración Continua

on: [push]

jobs:
  verificacion:
    runs-on: ubuntu-latest
    steps:
      - name: Descargar código del repositorio
        uses: actions/checkout@v4
      - name: Ejecutar comprobaciones
        run: echo "Iniciando pruebas automáticas del proyecto..."
```

3. Subir el archivo con `git push`. A partir de ese momento, cada actualización ejecutará el flujo en los servidores de GitHub.

---

## 3. Conclusiones

GitHub se ha consolidado como una pieza central en el desarrollo moderno de software al integrar control de versiones distribuido, revisión colaborativa y automatización en un único ecosistema. Dominar las operaciones descritas en este manual —desde la gestión de repositorios y ramas hasta la resolución de conflictos, el uso de *Pull Requests* y la configuración de flujos con *Actions*— cubre la práctica totalidad del flujo diario de un desarrollador web y sienta las bases para trabajar con rigor en entornos profesionales.

---

## 4. Bibliografía

* Chacon, S., & Straub, B. (2014). *Pro Git* (2.ª ed.). Apress. Disponible en: https://git-scm.com/book/es/v2
* CommonMark. (s. f.). *CommonMark Specification*. Disponible en: https://commonmark.org
* GitHub, Inc. (2026). *GitHub Documentation*. Disponible en: https://docs.github.com/
