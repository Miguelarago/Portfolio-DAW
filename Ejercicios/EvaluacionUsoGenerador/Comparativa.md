# Estudio y selección de herramientas de documentación de software

**Autor:** Miguel Aragonés Martín-Lorente  
**Módulo:** Desarrollo de Aplicaciones Web (2º DAW) — IES Juan Bosco  

---

## 1. Selección final para el proyecto: JSDoc

Para documentar el proyecto de **Buscaminas (HTML, CSS y JavaScript)** desarrollado anteriormente, la herramienta seleccionada es **JSDoc**. Al tratarse de una aplicación web ejecutada íntegramente en el navegador mediante JavaScript puro, JSDoc encaja de forma natural en el flujo de trabajo sin requerir compiladores externos.

* **Integración directa:** Interpreta los bloques de comentarios `/** ... */` escritos sobre funciones, constantes y variables globales sin alterar la ejecución del código.
* **Múltiples salidas:** Genera de serie una web HTML navegable, pero puede combinarse con `jsdoc-to-markdown` para producir ficheros `.md` o imprimirse a PDF.
* **Ecosistema Node.js:** Se instala rápidamente vía `npm` y es gratuita bajo licencia libre.

---

## 2. Clasificación y análisis de alternativas

Antes de tomar la decisión final, se han estudiado seis herramientas habituales en la industria, agrupadas según su enfoque principal:

### A. Generadores basados en comentarios de código fuente
* **JSDoc (JavaScript / Node.js):** Extrae etiquetas estándar (`@param`, `@returns`, `@typedef`) de archivos `.js` para construir manuales técnicos en HTML.
* **Javadoc (Java):** Herramienta oficial incluida en el JDK que transforma anotaciones en clases y métodos Java en páginas web de referencia.
* **Doxygen (C, C++, Java, Python, PHP...):** Analizador multiplataforma muy potente capaz de generar diagramas de clases, sitios HTML y manuales PDF mediante LaTeX.

### B. Documentación técnica y guías de proyecto
* **Sphinx (Python y documentación general):** Procesa *docstrings* junto con archivos redactados en *reStructuredText* o Markdown; es el estándar en el ecosistema Python.
* **MkDocs (Multiplataforma):** Generador de sitios estáticos pensado para convertir manuales escritos a mano en Markdown en portales web limpios y rápidos.

### C. Especificación de servicios web
* **Swagger / OpenAPI (APIs REST):** Utiliza definiciones en formato YAML o JSON para crear interfaces web interactivas desde las que probar peticiones HTTP.

---

## 3. Matriz comparativa técnica

| Herramienta | Curva de aprendizaje | Integración habitual | Formatos exportables | Extracción de código | Licencia |
|---|---|---|---|---|---|
| **JSDoc** | Baja | npm, Node.js, editores JS | HTML, Markdown (vía plugin) | Sí | Libre (Apache 2.0) |
| **Javadoc** | Baja | JDK, Maven, Gradle, IDEs | HTML | Sí | Libre / Gratuita |
| **Doxygen** | Media | CMake, Makefiles, C/C++ | HTML, PDF, LaTeX, XML, man | Sí | Libre (GPL) |
| **Sphinx** | Media-Alta | Python, Read the Docs | HTML, PDF, ePub | Sí (*docstrings*) | Libre (BSD) |
| **MkDocs** | Muy baja | Repositorios Git, CI/CD | HTML (PDF con extensiones) | No (redacción manual) | Libre (BSD) |
| **Swagger** | Media | Frameworks backend REST | HTML interactivo, JSON, YAML | Parcial (anotaciones) | Abierta / Gratuita |

---

## 4. Motivos de descarte del resto de opciones

| Herramienta descartada | Razón principal del descarte en este proyecto |
|---|---|
| **Javadoc / Sphinx / Doxygen** | Están diseñados para otros lenguajes (Java, Python o C/C++); aunque Doxygen soporta JS de forma básica, resulta excesivamente complejo para este proyecto. |
| **MkDocs** | No lee comentarios del código fuente; obligaría a redactar manualmente toda la referencia de funciones y parámetros. |
| **Swagger / OpenAPI** | El Buscaminas funciona localmente en el cliente sin arquitectura cliente-servidor ni *endpoints* REST que documentar. |
