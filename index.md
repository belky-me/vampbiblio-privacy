# Política de privacidad — VampBiblio

**Última actualización:** 23 de abril de 2026  
**Aplicación:** VampBiblio (Android, versión 1.0.2+)  
**Responsable:** Antonio Hernández ("Belky") / Vampsecure  
**Contacto:** ahernandez@vampsecure.com

---

## Resumen en una frase

VampBiblio **no recoge datos personales**, **no usa analytics**, **no usa
crash reporting de terceros** y **no tiene cuenta de usuario**. Todos tus
libros, notas y valoraciones viven únicamente en tu dispositivo.

---

## Qué datos gestiona la app

VampBiblio almacena **en el dispositivo, de forma local, privada y
cifrada**:

- Metadatos de libros (título, autor, editorial, ISBN, descripción, portada,
  géneros, páginas, fecha, idioma).
- Campos personales que tú añades a cada libro: valoración, notas, estado
  de lectura, favorito, saga/serie.
- Preferencias de la app (tema, toggle de sincronización semanal).
- Cola local de "cambios pendientes" detectados por la sincronización,
  mientras esperan tu revisión.

**Cifrado:** desde la versión 1.0.1, toda la base de datos local está
**cifrada con AES-256** mediante SQLCipher. La clave la genera el
dispositivo de forma aleatoria al primer arranque y se guarda envuelta en
Android Keystore (respaldada por hardware en la mayoría de móviles
modernos). Esto significa que si pierdes el móvil bloqueado o te lo
roban, sin desbloquearlo nadie puede leer tu biblioteca ni tus notas
personales — incluso aunque consigan extraer el fichero `biblioteca.db`
por canales forenses.

**Backups exportados:**
- Por defecto se guardan en JSON portable, sin cifrar (compatible con la
  versión 1.0). Tú decides dónde los pones (Drive, OneDrive, USB, etc.)
  y bajo las políticas de privacidad de ese destino.
- Opcionalmente puedes marcar **«Cifrar con contraseña»** al exportar:
  el archivo resultante (`.vbenc`) se cifra con AES-256-GCM derivando la
  clave de tu contraseña con PBKDF2-HMAC-SHA256 (200 000 iteraciones,
  recomendación OWASP). Sin esa contraseña, ni Vampsecure ni nadie puede
  leerlo. Si la pierdes, el backup queda inservible — no hay puerta
  trasera.

**Todos estos datos permanecen en el dispositivo.** No se suben a ningún
servidor propio ni de terceros. Sólo salen del dispositivo si tú usas
explícitamente la función *Exportar → Backup* y eliges un destino
externo a través del selector del sistema.

## Qué tráfico de red hace la app

La app realiza **exclusivamente** las siguientes peticiones HTTPS:

1. **Consulta de metadatos de libros** en:
   - `www.googleapis.com/books/...` (Google Books API)
   - `openlibrary.org/...` (Open Library API)
   - `covers.openlibrary.org/...` (imágenes de portada)

   Estas peticiones ocurren cuando:
   - Escaneas o introduces un ISBN nuevo.
   - Pulsas *Actualizar desde internet* en la ficha de un libro.
   - Se ejecuta la sincronización semanal (si la has activado) para
     detectar cambios en tus fichas.

   El parámetro de consulta es únicamente el ISBN del libro o el título
   genérico buscado. **Ningún dato personal ni identificador tuyo** se
   envía en estas peticiones.

2. **Descarga del modelo de traducción EN→ES** desde los servidores de
   Google la primera vez que traduces (~30 MB, una sola vez, sólo por
   Wi-Fi). A partir de ese momento, **todas las traducciones son 100%
   locales**: ni un solo carácter de resumen o categoría sale del
   dispositivo.

El tráfico de red está restringido por política
(`android:networkSecurityConfig`) a HTTPS y únicamente a los dominios
listados arriba. No hay conexiones en claro ni a otros hosts.

## Qué datos NO recoge ni envía la app

- Sin analytics (Firebase, Google Analytics, Crashlytics, etc.)
- Sin crash reporting de terceros.
- Sin identificadores de publicidad.
- Sin geolocalización.
- Sin SDKs de publicidad.
- Sin cookies.
- Sin cuenta, login, ni sistema de usuarios.
- Sin historial de qué libros consultas fuera del dispositivo.

## Permisos que pide la app

- **Cámara** (`CAMERA`): para escanear los códigos de barras ISBN. La imagen
  se procesa en memoria con ML Kit y **no se guarda ni se envía**. Puedes
  usar la app sin este permiso (introduciendo los ISBN manualmente).
- **Internet** (`INTERNET`): para consultar metadatos en las fuentes
  abiertas citadas arriba.
- **Notificaciones** (`POST_NOTIFICATIONS`, Android 13+): sólo para el aviso
  *"hay libros con cambios pendientes de revisar"* si activas la
  sincronización semanal. La app funciona sin este permiso; simplemente
  los cambios pendientes se ven solo dentro de la app.

## Cookies y seguimiento

La app **no utiliza cookies**. Los servicios externos (Google Books, Open
Library) pueden registrar la petición anónima en sus propios logs; las
políticas de privacidad de ambos servicios se aplican a ese tramo. VampBiblio
no conserva ni comparte con nadie qué consultas realiza cada usuario.

## Menores

La app no está dirigida específicamente a menores de 13 años, pero no
recoge ningún dato personal por lo que su uso es adecuado a cualquier
edad (siempre que se usen libros apropiados).

## Eliminación de datos

Tus datos residen sólo en tu dispositivo. Para eliminarlos:

- Desinstala la app, o
- Borra los datos de la app desde Ajustes → Aplicaciones → VampBiblio →
  Almacenamiento → Borrar datos.

Al no existir servidor propio, no es necesario ejercer ningún derecho de
supresión ante Vampsecure.

## Cambios en esta política

Cualquier cambio material en esta política se publicará en esta misma
URL y se incluirá en las notas de versión de la app.

## Contacto

Para cuestiones relacionadas con esta política o con la protección de
datos en la app: ahernandez@vampsecure.com

---

*Versión inglesa: disponible bajo petición.*
