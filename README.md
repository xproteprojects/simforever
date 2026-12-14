# Simulador DPS Forever

Simulador de DPS y pesos de estadísticas para **WoW Forever**, con el motor de [WoWSims Forever](https://github.com/wowsims/forever) (licencia MIT) funcionando en el navegador.

**Abrir el simulador:** https://xproteprojects.github.io/simforever/

## Cómo usarlo
1. Exporta tu personaje en el juego con el addon **WoWSims Exporter** y pega el texto en la página, o elige una plantilla.
2. Ajusta buffs y consumibles y pulsa **Simular**.
3. Mira tu DPS y cuánto vale cada estadística con tu equipo.

16 especializaciones de 9 clases. Todo se calcula en tu navegador; no se envía nada a ningún servidor.

## Créditos
Creado por **xprote**. Gracias a [WoWSims](https://github.com/wowsims/forever) por el motor de simulación y los datos.

## Contenido del repositorio
Solo la web ya generada (se publica con GitHub Pages desde la rama `main`): `index.html`, el código (`app-*.js`), el motor (`motor-*.wasm.gz`, `wasm_exec-*.js`) y los iconos (`iconos-*.jpg`). No editar a mano: se sobrescribe en cada publicación.
