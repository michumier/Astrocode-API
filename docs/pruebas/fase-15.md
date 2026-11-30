# Plan de pruebas — Fase 15 (✨ Pulido)

Rama `feature/fase-15-pulido` en Astrocode-web. La API no cambia: en esta rama solo van este plan y el roadmap.

## Qué cambia

- **Scroll vacío en el mapa.**
  - Antes: en un portátil a pantalla completa (por ejemplo, 1366×768 o 1536×730 útiles) el centro del mapa medía como mínimo 720 px. La página crecía unos 90 px más que la ventana y dejaba bajar a un hueco sin nada.
  - Ahora: en escritorio (≥1241 px de ancho) el sistema solar se encoge según la altura: 0,84 hasta 900 px de alto, 0,74 hasta 800, 0,62 hasta 720 y 0,52 hasta 640. La página solo se desplaza si hay contenido de verdad, como la tarjeta del ranking.
- **Movimiento al cambiar de pantalla** (`estilos/movimiento.css`):
  - la barra superior se queda quieta;
  - el contenido entra subiendo 10 px y con fundido (320 ms, escalonado 50 ms entre bloques);
  - la columna derecha del mapa entra un poco después;
  - el sistema solar se acerca (escala 0,96 → 1, 420 ms).
  - Vale para el mapa, las páginas del alumno (Biblioteca, perfil, ranking, lección), el ejercicio y los retos.
  - Solo opacidad y transform, sin rebote.
  - Con «reducir movimiento», solo un fundido de 180 ms.
  - Se usa `backwards`, así que al terminar no queda ningún transform y no se rompe el apilado ni lo que va fijo.
- **Scroll al cambiar de pantalla.** Cada pantalla nueva empieza arriba. Antes, al bajar en la Biblioteca y abrir una lección, esta se abría a media altura. Los enlaces con `#ancla` se respetan, y el índice de la Biblioteca se desliza (`scroll-behavior: smooth`, salvo con «reducir movimiento»).
- **Retoques**:
  - confeti al pulsar un planeta:
    - colores de la marca (oro, turquesa y blanco) en lugar de 12 colores de arcoíris;
    - menos partículas y más pequeñas;
    - el lienzo se mide en cada estallido, porque antes salía desplazado cuando el sistema estaba escalado;
    - no sale con «reducir movimiento»;
  - «+100 pts» del planeta en una sola línea, en oro;
  - brillo turquesa muy tenue arriba en las páginas del alumno;
  - lecciones bloqueadas de la Biblioteca: el candado basta. «Aún no has llegado» queda para lectores de pantalla y como tooltip, y el título usa todo el ancho.

## Pruebas automáticas

| Prueba | Resultado |
|---|---|
| Web: `npx tsc --noEmit` | ✅ |
| Web: pruebas (`window.scrollTo` simulado en `setupTests.ts`) | ✅ **52/52** |
| Web: `CI=true react-scripts build` | ✅ sin avisos |

## Pruebas manuales (pila aislada, web en :3100)

| Paso | Resultado |
|---|---|
| Mapa a 1366×768 antes del cambio | ❌ altura de la página 857 px con 768 de ventana (hueco vacío) |
| Mapa a 1920×1080, 1920×950 y 2560×1300 | ✅ la página mide lo mismo que la ventana |
| Mapa a 1536×730 y 1440×660 | ✅ el sistema se encoge; solo se baja hasta el final del ranking |
| Biblioteca, ranking, perfil y lección a 1440×660 | ✅ sin huecos: solo se baja donde hay contenido |
| Al cambiar de pantalla | ✅ animaciones `ac-entrar` (con retardos 0/50/100 ms) y `ac-acercar` en marcha |
| Biblioteca bajada 1500 px → «Empezar» una lección | ✅ la lección se abre arriba (`scrollY` 0) |
| Índice de la Biblioteca | ✅ salta al tema (el deslizamiento no se ve con el panel del navegador oculto) |
| Pulsar Mercurio con el sistema escalado | ✅ lienzo del confeti 474×474 = tamaño en pantalla |
| «+100 pts» en el mapa | ✅ en una línea |
