# Finly · Finanzas del mes

App para administrar el dinero del mes: sueldo, ingresos extra, gastos con fecha y hora (hora de Lima), pagos fijos, metas de ahorro y préstamos (lo que debes y lo que te deben, con fecha de devolución). Lo que te sobra un mes pasa automáticamente al siguiente.

- Funciona **sin internet** (es una PWA con service worker).
- Se instala en el celular como una app normal.
- Tus datos se guardan **solo en tu dispositivo**. Usa el menú ⋯ → *Descargar respaldo* de vez en cuando.

## Publicar en GitHub Pages

1. Crea un repositorio nuevo en GitHub (por ejemplo `finly`).
2. Sube **todo el contenido de esta carpeta** (index.html, manifest.json, sw.js y las carpetas `icons` y `fonts`) a la raíz del repositorio.
3. Ve a **Settings → Pages**, en *Source* elige **Deploy from a branch**, rama `main` y carpeta `/ (root)`. Guarda.
4. En uno o dos minutos tu app estará en `https://TU-USUARIO.github.io/finly/`.

## Instalarla en el celular

- **Android (Chrome):** abre el enlace → menú ⋮ → *Instalar app* / *Agregar a la pantalla principal*.
- **iPhone (Safari):** abre el enlace → botón Compartir → *Agregar a inicio*.

Ábrela una vez con internet; después funciona sin conexión.

## Actualizar la app

Si cambias algún archivo, edita `sw.js` y sube el número en `const CACHE = 'finly-v1'` (por ejemplo a `finly-v2`). Así los celulares descargan la versión nueva.

> Nota: si abres `index.html` directamente desde tu computadora (doble clic) funciona, pero el modo sin internet y la instalación solo se activan cuando está publicada en una dirección `https://`, como GitHub Pages.
