MyTrainer
Cómo instalarla en tu celular y pasarla a APK
================================================

QUÉ HAY EN ESTA CARPETA
- index.html: la app completa.
- manifest.webmanifest, sw.js e icon-*.png: lo que permite instalarla como app y que funcione sin internet.
- .nojekyll: solo se usa si la subes a GitHub Pages. Déjalo ahí.

PASO 1. PONERLA EN INTERNET (gratis, una sola vez)
Con este ZIP, sin descomprimirlo, entra desde el celular a:
  vercel.com/drop
1. Toca para elegir un archivo y selecciona MyTrainer.zip.
2. Espera a que termine. Te da un enlace que termina en .vercel.app.
3. IMPORTANTE: el sitio sin cuenta es temporal. Toca "Claim your project" y crea una cuenta gratuita
   antes de que termine la cuenta regresiva. Así el enlace queda para siempre.
Alternativa: cloudflare.com/drop (también acepta el ZIP; vista previa de 1 hora y luego "Claim").
Con Netlify Drop (app.netlify.com/drop) conviene descomprimir primero; los sitios sin reclamar se borran en una hora.
El enlace solo muestra la app vacía. Tus datos nunca salen de tu celular.

PASO 2. INSTALARLA EN EL CELULAR (ya funciona como app)
1. Abre el enlace en Chrome.
2. Toca el menú (tres puntos) y elige "Instalar app" o "Agregar a pantalla de inicio".
3. Aparece con tu logo, abre sin la barra del navegador y funciona sin internet.
   Ábrela una vez con internet para que descargue todo lo necesario.

PASO 3 (OPCIONAL). CONVERTIRLA EN UN APK
1. Entra a pwabuilder.com y pega el enlace de tu app.
2. Toca "Package for stores", elige Android y "Generate".
3. Descarga el ZIP. Dentro está el archivo .apk.
4. Para instalarlo, tu celular te pedirá permitir "instalar apps desconocidas".
5. GUARDA el archivo de la firma (signing key) y su contraseña. Sin ellos no podrás actualizar la app.
Para quitar la barra superior del navegador dentro del APK, sube a tu sitio el archivo assetlinks.json que viene
en ese ZIP, dentro de una carpeta llamada .well-known.
Para publicar en Google Play necesitas una cuenta de desarrollador (pago único) y una política de privacidad,
porque la app guarda datos de salud.

PASO 4. PASAR TUS DATOS
Los datos de la app actual no pasan solos, porque MyTrainer vive en otra dirección.
1. En la app actual: Más > Respaldo de datos > Descargar respaldo completo.
2. En MyTrainer: Más > Respaldo de datos > Importar desde archivo, y elige ese archivo.
Importar reemplaza lo que haya en MyTrainer en ese momento. Hazlo antes de empezar a registrar cosas nuevas.

USO DIARIO
- Descarga un respaldo cada semana y guárdalo fuera del celular (Drive, WhatsApp contigo mismo).
- Más > "Compartir al descargar": si lo activas, los PDF, la imagen y el respaldo abren el menú de compartir
  (WhatsApp, Drive...) en vez de guardarse en Descargas.

PARA ACTUALIZAR LA APP
Reemplaza index.html por la versión nueva, cambia el número de versión en sw.js (por ejemplo mytrainer-v2) y vuelve a subir la carpeta.
