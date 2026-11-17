# Política de Seguridad del Repositorio

## 1. Protección de datos sensibles
Se ha configurado un fichero `.gitignore` con el propósito explícito de evitar que suban al control de versiones ficheros que no deben compartirse públicamente, tales como:
- Contraseñas y claves de API (*tokens* de acceso).
- Configuraciones locales y variables de entorno privadas.
- Ficheros temporales, binarios o dependencias pesadas compiladas[cite: 8].

## 2. Accesibilidad y gestión de colaboradores
Para garantizar una correcta colaboración en el equipo:
- Se ha configurado el acceso añadiendo a compañeros como **colaboradores** desde los ajustes del repositorio en GitHub[cite: 5, 8].
- **Roles recomendados:**
  - **Lectura (*Read*):** Adecuado para evaluadores, profesores o miembros que solo necesiten auditar la documentación sin modificarla por error.
  - **Escritura (*Write*):** Ideal para desarrolladores activos del equipo que necesiten subir cambios directamente a ramas de trabajo.
  - **Administrador (*Admin*):** Reservado exclusivamente para los responsables principales del proyecto que deban gestionar configuraciones críticas, secretos o permisos de seguridad[cite: 8].

## 3. Buenas prácticas y recuperación
- **Ramas protegidas:** Se prohíben los *commits* directos sobre la rama principal (`main`) para asegurar que todo cambio relevante pase por una fase de revisión[cite: 4, 8].
- **Revisión de Pull Requests:** Cualquier fusión de código debe ser validada previamente por otro miembro del equipo[cite: 4, 8].
- **Recuperación ante errores:** Al utilizar un sistema de control de versiones distribuido como Git, la propia estructura del repositorio en GitHub actúa como una copia de seguridad integral, permitiendo revertir el estado del proyecto a cualquier punto anterior en caso de fallo grave o pérdida de datos local[cite: 8].
