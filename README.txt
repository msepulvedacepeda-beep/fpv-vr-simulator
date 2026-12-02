# FPV VR Simulator (PWA)

## Qué incluye
- Simulador 3D básico en primera persona.
- Dos escenarios: isla/montañas y circuito FPV.
- Modo normal y modo VR dividido (estereoscópico lado a lado).
- Controles táctiles y lectura básica de gamepad Bluetooth.
- Activación opcional del giroscopio.
- Manifiesto PWA, iconos y service worker.

## Importante
Es una primera versión beta. La simulación y los controles son básicos, no pretende igualar la física de un simulador profesional. El soporte GameSir Nova 2 Lite depende de cómo iOS exponga el mando como gamepad en Safari; algunos botones/ejes pueden variar.
El modo VR crea dos vistas para Cardboard, pero no usa WebXR. El giroscopio es experimental y depende de permisos de movimiento de iOS.
Three.js se carga desde jsDelivr, por lo que se necesita Internet al abrir la aplicación por primera vez y para cargar el motor 3D.

## Publicar gratis con GitHub Pages
1. Crea una cuenta o inicia sesión en GitHub.
2. Crea un repositorio público llamado `fpv-vr-simulator`.
3. Sube todos los archivos de esta carpeta manteniendo la estructura (index.html, manifest.webmanifest, sw.js, icons/).
4. En Settings > Pages, selecciona Deploy from a branch, `main` y `/ (root)`, y guarda.
5. Espera a que GitHub entregue la dirección HTTPS del sitio.

## Instalar en iPhone 11
1. Abre la dirección HTTPS publicada en Safari (no desde otro navegador).
2. Pulsa Compartir > Añadir a pantalla de inicio.
3. Activa “Abrir como app” si aparece y pulsa Añadir.
4. Abre FPV VR desde el icono de inicio.
5. Pon el iPhone en horizontal. Pulsa “VR dividido” para usar Cardboard.
6. Para seguimiento de cabeza, pulsa “Activar giroscopio” y concede el permiso.

## Mandos
Enlaza el GameSir Nova 2 Lite en Ajustes > Bluetooth antes de abrir la PWA. El simulador lee los ejes estándar de Gamepad API. Si los sticks no responden, prueba desconectar/reconectar el mando y volver a abrir la PWA.
