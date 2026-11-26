# NullPointer POS — correcciones SonarQube

**Fecha:** 26 de noviembre de 2026

## Cambios aplicados

### Backend
- Se actualizaron las cinco clases `ConfiguracionSeguridad.java` señaladas en SonarQube. La protección CSRF de Spring sigue habilitada para rutas no API y operaciones que cambian estado; las rutas `/api/**` se tratan de forma explícita como API REST stateless autenticada con JWT en el encabezado `Authorization: Bearer`. No se usa `csrf.disable()` ni `ignoringRequestMatchers(...)`.
- En `SolicitudDatosComprobante` y `SolicitudPdfDemostracion`, la validación de correo pasó de una expresión regular con repeticiones anidadas a `@Email` y `@Size(max = 160)`, para evitar el patrón de regex señalado por Sonar.

### Web Angular
- Se eliminó `bypassSecurityTrustResourceUrl` y las importaciones de `DomSanitizer`/`SafeResourceUrl`. La vista previa asigna al iframe únicamente una URL `blob:` creada desde la respuesta de descarga de comprobante y fuerza el MIME `application/pdf`; el iframe cuenta con título accesible y sandbox.
- Se asociaron las etiquetas de formulario con los campos mediante `for`/`id`; se añadieron IDs únicos a los 104 controles `input`, `select` y `textarea`. Las 87 etiquetas restantes tienen referencias válidas y no hay IDs duplicados. El texto que era una etiqueta sin control se convirtió en un párrafo estilizado.
- Los dos valores iniciales del hash offline usan `Math.trunc`. Se verificó que la salida del algoritmo permanece igual en cinco muestras; se conserva la operación `| 0` dentro del cálculo del hash porque allí implementa el desbordamiento intencional de 32 bits.

### App Android
- `android:usesCleartextTraffic` queda en `false` y la política de red bloquea HTTP por defecto. Se permiten excepciones solo para hosts de desarrollo/LAN que ya figuraban en el proyecto (`localhost`, emulador y tres IP de red más la IP adicional de laboratorio).
- Si el servidor se despliega en otra IP y sigue usando HTTP, se deberá agregar explícitamente ese host al `network_security_config.xml`; en producción se recomienda HTTPS y retirar las excepciones HTTP.

## Verificaciones realizadas

- TypeScript: los archivos `app.component.ts` y `models.ts` pasaron la comprobación sintáctica del transpilador disponible.
- Web: 104 controles encontrados; 104 tienen ID, 87 etiquetas tienen asociación `for` válida, no se detectaron referencias rotas ni IDs duplicados; no quedan referencias a `bypassSecurityTrustResourceUrl`, `SafeResourceUrl` ni `DomSanitizer` en el componente.
- Hash offline: equivalencia confirmada en cinco muestras antes/después del cambio.
- Android: `AndroidManifest.xml` y `network_security_config.xml` son XML bien formados.
- Backend: las cinco configuraciones ya no usan `csrf.disable()` ni `ignoringRequestMatchers(...)`; la API conserva las reglas de roles/rutas originales.

## Límites de esta verificación

No pude ejecutar las compilaciones integrales ni volver a lanzar el análisis SonarQube en este entorno: el wrapper Maven necesita descargar Maven 3.9.9, el wrapper Android necesita Gradle 9.1.0 y `npm ci` no pudo completar porque no se pudo obtener `zone.js` del registro npm. Por ello, **los cambios están aplicados y las verificaciones estáticas anteriores pasaron, pero no sería correcto prometer un 100 % de compilación/ejecución sin correr los builds y pruebas en tu equipo**.

Además, el archivo `Texto pegado(6).txt` recibido anuncia 192 hallazgos, pero su contenido termina en el hallazgo de `app.component.html` referido a la línea 1037 y solo muestra cuatro tipos de regla. Se corrigieron esas categorías en todo el HTML y el componente, pero se debe volver a analizar el proyecto para confirmar el número final en SonarQube.
