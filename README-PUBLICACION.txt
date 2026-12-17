DLUISTOREBOT - SITIO WEB ESTÁTICO

Archivos:
- index.html: inicio
- privacidad.html: política de privacidad, todavía es BORRADOR
- contacto.html: contacto, todavía tiene campos pendientes
- assets/style.css: diseño responsive oscuro

ANTES DE PUBLICAR:
Completa todos los campos entre corchetes. Confirma el responsable legal,
correo de contacto, proveedores realmente utilizados, finalidades y plazos
reales de conservación. Revisa el texto con una persona adulta responsable.
No publiques ni envíes a Meta una política incompleta o que no refleje la
operación real del bot.

PUBLICAR CON CLOUDFLARE PAGES:
1. Sube estos archivos a un repositorio de GitHub (puede ser privado).
2. En Cloudflare abre Workers & Pages > Create > Pages > Connect to Git.
3. Selecciona el repositorio.
4. Framework preset: None.
5. Build command: vacío.
6. Build output directory: / (si los archivos están en la raíz).
7. Pulsa Deploy.
8. Cloudflare entregará una dirección *.pages.dev.
9. Comprueba /privacidad.html y /contacto.html y copia la URL pública de
   privacidad a la configuración de Meta.

Este sitio solo publica páginas estáticas. NO aloja el Webhook ni ejecuta
DluisStoreBot.
