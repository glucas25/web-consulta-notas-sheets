# Consulta de notas con Google Sheets

Aplicación web estática en español para que estudiantes consulten sus calificaciones por número de identificación. Incluye panel administrativo con estadísticas, modo claro/oscuro y registros ficticios para probarla sin conectar una hoja.

## Requisitos

- Un navegador moderno.
- Python 3 para iniciar el servidor local de prueba (o cualquier servidor web estático).
- Conexión a internet cuando se use una hoja CSV, y para cargar PapaParse desde su CDN.

## Iniciar y probar

1. Descargue o clone este repositorio.
2. Desde la carpeta del proyecto, inicie un servidor estático:

   ```bash
   python3 -m http.server 8000
   ```

3. Abra <http://localhost:8000> en el navegador.
4. Con `dataSource.csvUrl` vacío en `institution.json`, se cargan los registros ficticios de `mock-data.json`. Pruebe las identificaciones `DEMO-0001` y `DEMO-0002`.

No abra `index.html` directamente como archivo: el navegador puede bloquear la lectura de los archivos JSON por seguridad.

## Configuración de la institución

Edite `institution.json`:

- `institution.name`: nombre mostrado en el encabezado y en el título de la pestaña.
- `institution.academicPeriod`: período mostrado en el encabezado.
- `logos.primary` y `logos.secondary`: rutas relativas a imágenes locales (por ejemplo, `assets/logo.png`) o direcciones web de imágenes. Deje `""` para ocultar el logo.
- `contact.address`, `contact.phone`, `contact.email` y `contact.website`: datos opcionales mostrados al pie.
- `dataSource.csvUrl`: déjelo vacío para usar los datos ficticios o configure la URL de exportación CSV de la hoja.

Al publicar logos locales, guarde sus archivos en el repositorio y use rutas relativas. Si se configura una hoja, su CSV debe ser accesible desde el navegador y tener encabezados compatibles con los campos que consume la aplicación, como `ID_STD`, `APELLIDOS Y NOMBRES`, `SUBNIVEL`, `CURSO`, `PARALELO`, `ASIGNATURA`, `DOCENTE`, `PERIODO LECTIVO`, `TRIM-1`, `TRIM-2`, `TRIM-3`, `PROM`, `PROMEDIO` y `ESTADO`.

## Uso del sistema

- Ingrese la identificación del estudiante y seleccione **Buscar Estudiante** para ver sus datos y calificaciones.
- **Nueva Búsqueda** limpia el formulario para consultar a otra persona.
- El botón de engranaje abre el acceso administrativo. Las credenciales de demostración están definidas en `script.js`; el panel permite revisar estadísticas y actualizar los datos.
- El botón de luna/sol cambia el tema y recuerda la preferencia en el navegador.

## Seguridad y privacidad

Esta aplicación funciona íntegramente en el navegador y no tiene autenticación segura ni servidor privado. Las credenciales y los datos que se publican en el sitio pueden ser vistos por cualquier visitante. Cambiar la contraseña en JavaScript no protege los datos. Use los registros ficticios para pruebas y no publique información personal o calificaciones reales sin implementar y revisar una solución de servidor con controles de acceso adecuados.

## Licencia

Este proyecto se distribuye bajo la licencia MIT. Consulte [`LICENSE`](LICENSE).
