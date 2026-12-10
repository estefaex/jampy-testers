# Brief: Jampy (comparador de precios para Colombia)

Read AGENT_BRIEF.md first: its tools, rules, final report and findings.json all apply.
Only the goal and the limits below change.

## Qué es la app
Jampy busca un producto (tenis, ropa, tecnología) y muestra su precio en varias
tiendas de Colombia, si el precio de hoy es bueno según su historial, y deja
verificar si una tienda de Instagram es confiable. La app está SOLO en español a
propósito: el idioma del teléfono no cambia los textos. No reportes eso como un
bug; sí reporta textos que salgan en inglés o mezclados.

## Fuera de alcance (no lo hagas)
- No entres con Google ni con Apple, y no crees cuentas. Si un botón lo pide,
  anótalo como hallazgo si confunde, y sigue sin cuenta.
- No envíes reportes de tiendas ni comentarios.
- "Verificar una tienda" consulta Instagram y tiene un cupo diario pequeño:
  verifica como máximo DOS tiendas en toda tu prueba.
- Toca "Ver en la tienda" (el botón que lleva a comprar) UNA sola vez en toda la
  prueba. Cada toque cuenta como una visita a la tienda.
- No actives notificaciones si el sistema lo pide: responde "No permitir".

## Tu objetivo, como tu persona
1. Abre la app y llega a la pantalla principal.
2. Busca "tenis nike" y abre un producto. Mira si entiendes el precio, en qué
   tiendas está y si el precio de hoy es bueno.
3. Vuelve, busca "audífonos" y recorre la lista bajando varias veces. Fíjate si
   la lista se traba, si las fotos cargan, si algo se ve cortado.
4. Entra a una marca desde la pantalla principal.
5. Verifica la tienda de Instagram "newbalance" (y si quieres otra más).
6. Abre Perfil y lee "Privacidad y datos" sin entrar con cuenta.

## Qué mirar con atención
- Velocidad: pantallas que tardan más de 3 segundos, listas que se traban al
  bajar, fotos que no cargan.
- Tamaño de letra y pantalla de ESTE teléfono: textos cortados, botones tapados
  por el teclado, la barra inferior o la muesca.
- Modo oscuro si tu persona lo usa.
- Red lenta si tu persona la tiene: mensajes de error claros, nada en blanco.
- Botones sin nombre para lectores de pantalla.

## Informe
Escribe `report.md` en ESPAÑOL (el equipo de Jampy lee en español). El
`findings.json` sigue el formato de AGENT_BRIEF.md; los títulos también en español.
