# ESTUDIA+ 6.0

Prototipo académico HT-03 · UX · ISO 9241-11. HTML, CSS y JavaScript sin dependencias.

## Ejecutar en VS Code
1. Extraer el ZIP y abrir la carpeta del proyecto en VS Code (Archivo > Abrir carpeta).
2. Abrir index.html con Live Server (extensión de VS Code), o desde una terminal con `python -m http.server 5500` si Python está instalado.
3. Abrir http://localhost:5500 en Chrome o Edge.
4. Ingresar un nombre o usar el código ficticio 000000001.

## Archivos
- index.html: estructura y acceso.
- styles.css: temas, diseño y accesibilidad.
- app.js: sesiones, calendario, temporizador, metas, historial, pruebas UX y almacenamiento local.
- manifest.webmanifest, sw.js e iconos: preparación PWA.

## GitHub Pages (cuando se autorice publicar)
Crear repositorio, subir el contenido de esta carpeta a la raíz, abrir Settings > Pages, elegir Deploy from a branch, main y / (root). Usar la URL que genere GitHub. No publicar el HTML privado ni datos exportados.

## Criterios y límites
Actividad obligatoria, selector de cuatro opciones + escritura en el mismo control, navegación con indicador, texto de objetivo visible y registros parciales diferenciados. ISO 9241-11: medir éxito, tiempo y satisfacción en Pruebas UX; no implica certificación. Los datos quedan en el navegador por perfil local; no hay autenticación real ni sincronización. Recordatorios solo con app abierta. La instalación PWA requiere localhost o HTTPS y depende del navegador.
