# Mocka (GitHub Pages): instrucciones para Claude Code

Sitio estático sin build. Cada push a `main` se publica solo en 1-2 minutos. Los datos viven en Supabase
(`https://tcvffnaqfavhhoijghbz.supabase.co`, proyecto compartido Mocka + MockaBox). Ningún archivo de este repo guarda saldos.

## Páginas (editables)
- `index.html`: menú Mocka (lo único que se edita aquí, junto con sus imágenes en assets/mocka/menu)

## Desvíos (NO editar)
- `caja.html`, `cocina.html`, `tarjeta.html` son solo desvíos a https://mockabox.github.io/ (conservan ?t= y demás parámetros).
  Caja, cocina y tarjeta viven SOLO en el repo MockaBox. Cualquier cambio a esas páginas se hace allá, no aquí.

Cada página es HTML + una plantilla dentro de `<x-dc>` (huecos `{{ nombre }}`, `<sc-if>`, `<sc-for>`) + una clase
`class Component extends DCLogic` en `<script type="text/x-dc">` (como un componente React de clase; `renderVals()` devuelve los
valores de la plantilla). En los huecos solo van nombres, nunca expresiones: calcula en `renderVals()`.
Estilos inline. Runtime: `support.js` + `vendor/` (React local, funciona sin internet). `_ds/` = estilos base. NO borrar ni renombrar estos.

## Reglas
- Antes de publicar: probar con `python3 -m http.server 8000` y abrir `http://localhost:8000/index.html`.
- Lógica de dinero = funciones RPC `mb_*` en Supabase. Nunca cambiar montos/saldos desde el front. Cambios de base = SQL nuevo, revisado por el dueño y corrido a mano en Supabase ANTES del push.
- Nunca correr `reinicio-lanzamiento.sql`. Los movimientos de tarjeta no se editan ni se borran (solo anulaciones).
- Zona horaria America/Guayaquil. Textos en español de Ecuador, tuteo.
- Cambios pequeños y un commit por cambio, con mensaje claro, para poder revertir con `git revert`.
