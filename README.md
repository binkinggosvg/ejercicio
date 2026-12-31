# Mi Fitness Tracker (PWA)

Aplicación personal en español para seguimiento de 12 semanas. No usa cuentas, analítica ni servicios externos. Los registros se guardan en `localStorage` del navegador.

## Archivos
- `index.html`: aplicación completa.
- `manifest.webmanifest`: configuración instalable.
- `sw.js`: caché offline.
- `icon.svg`: icono.

## Cómo instalar en Android
Una PWA necesita servirse desde HTTPS (o localhost). La forma gratuita más sencilla:
1. Crea un repositorio en GitHub y sube los cuatro archivos.
2. En Settings → Pages, activa la publicación desde la rama principal y carpeta raíz.
3. Abre la URL HTTPS generada en Chrome en tu Android.
4. Menú ⋮ → Instalar aplicación (o Añadir a pantalla principal).

Después de la primera carga, la aplicación puede abrirse sin conexión. Los datos permanecen en el almacenamiento del navegador del dispositivo.

## Importante
- Exporta una copia JSON desde la pestaña “Datos y copia” periódicamente.
- Borrar los datos del sitio/navegador puede borrar tus registros.
- Los objetivos de 2.150 kcal y macros son estimaciones iniciales, no una prescripción médica. Revisa tendencias durante 2–3 semanas.
- Para privacidad, no compartas el enlace si no quieres que otras personas accedan a la aplicación; cada dispositivo guarda sus propios datos localmente.
