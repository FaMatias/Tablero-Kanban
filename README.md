# Tablero Kanban

Un tablero kanban simple que armé para organizar tareas sin registrarme en ningún lado. Lo abro, muevo tarjetas y listo: todo queda guardado en mi navegador.

**Probalo acá:** https://famatias.github.io/Tablero-Kanban/

## Qué hace

- Tres columnas de ejemplo para arrancar (Por hacer, En curso, Hecho) y podés agregar las que necesites.
- Tarjetas con título, descripción y etiqueta.
- Arrastrar y soltar entre columnas en la compu; en el móvil, botones ◀ ▶ en cada tarjeta, porque arrastrar con el dedo es un plomo.
- Botón para restablecer el tablero de ejemplo si querés empezar de cero.
- Sin cuentas y sin servidor: el estado se guarda en `localStorage`, así que tus tareas quedan solo en tu dispositivo.

## Cómo usarlo

Entrá al enlace de arriba o abrí `index.html` en cualquier navegador. No hay nada que instalar ni compilar: es un solo archivo HTML con el CSS y el JavaScript adentro.

Ojo con una cosa: como los datos viven en el navegador, si borrás los datos del sitio o cambiás de dispositivo, el tablero no te sigue. Para uso personal y rápido me alcanza; no pretende reemplazar a Trello ni a nada parecido.

## Tecnologías

HTML, CSS y JavaScript puro, sin frameworks ni dependencias. Tomé esa decisión a propósito: quería algo que cargue al instante, funcione en GitHub Pages tal cual y no me pida mantenimiento.

## Estado

Funciona y lo uso tal como está. Si algún día me hace falta, lo próximo sería exportar/importar el tablero en JSON para poder pasarlo de un dispositivo a otro.
