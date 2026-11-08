# Inicio de partida y calidad de vida

## Inventario creativo

El equipo con equivalente vanilla conserva sus grupos de espadas, lanzas, herramientas,
armaduras y pociones. El resto de familias se organiza en grupos expandibles de Calamidad:
accesorios, armas a distancia y cañas en **Equipo**; materiales, bolsas y cajas, invocaciones,
utilidades, reliquias de dificultad y mejoras permanentes en **Objetos**. Los títulos están
traducidos al español e inglés. Hongos, flores y hierbas compatibles se suman a sus grupos vanilla.

Los bloques sin un grupo vanilla adecuado y el Escudo de Cthulhu conservan su categoría y aparecen
sueltos. La apertura de los grupos y su orden visual requieren comprobación en cliente; no cambia
el funcionamiento de los objetos ni sus recetas.

## Inicio de partida
Como la *Starter Bag* de Calamity, cada jugador nuevo recibe una **Bolsa de Inicio** al entrar.
Al abrirla da:
- espada de piedra, arco y 64 flechas;
- pico y hacha de piedra;
- 16 escaleras y 25 antorchas;
- 3 **Pociones de Retorno**: te llevan a tu cama o, si no tienes, al punto de aparición del mundo;
- 3 **Pociones de Agujero de Gusano**: eliges a un compañero en un menú y apareces a su lado;
- la **Guía del Despertar**: un menú con una guía rápida del addon: cómo empezar, las dificultades, la Rabia y la
  Adrenalina, los jefes en orden, los **biomas** (dónde están y el comando `/locate` de cada uno), los accesorios y
  las ayudas.

## Calidad de vida
- **Abrevadero del Dinero** (Money Trough de Terraria): clic derecho hace aparecer **tu Alcancía Voladora**, un
  cerdito con alas que flota frente a ti. Interactúa con ella para abrirla: es un cofre de **27 casillas** que va
  contigo a todas partes, como un cofre de Ender. Cada jugador tiene la suya y **solo él la abre**. Otro clic derecho la
  guarda (también se guarda sola a los 45 s, si te alejas más de 10 bloques o si sales del servidor); lo que tiene
  adentro queda guardado y no se puede romper. La sueltan los Zombis Sangrientos y los Goteadores de la Luna de Sangre
  (1 de 50) y el Mercader la vende por 20 esmeraldas.
- **Vida del enemigo al que miras** (hasta 24 bloques): nombre y vida actual/máxima en la HUD, como
  la barra de vida de Calamity. Funciona en cualquier dificultad.
- **Indicador de modo** en la HUD (calavera roja para Revengeance, violeta para Muerte), como el
  indicador de modo de Calamity.
- **Medidor de Estadísticas** (Chatarra Wulfrum, redstone, reloj): abre un menú con cuatro secciones.
  - **Estadísticas:** dificultad, barras, armadura, daño a la defensa y mejoras.
  - **Jefes:** jefes derrotados en el mundo, al estilo de *Boss Checklist*.
  - **Bestiario:** enemigos de Calamidad descubiertos y cuántos eliminaste.
  - **Ajustes:** la HUD en imágenes o en texto.
- **Mensajes de estado de Calamity** ([la lista de la wiki](https://calamitymod.wiki.gg/wiki/Status_messages)), en
  su color, de lo que ya existe:
  - la primera vez que cae el Desert Scourge: *"Las profundidades de los océanos tibios retumban..."* (empieza a
    aparecer la Almeja Gigante);
  - la Lluvia Ácida: *"¡Un aguacero tóxico cae sobre los mares baldíos!"* y *"Los cielos sulfúricos empiezan a
    despejarse..."*;
  - al cambiar de modo: *"Revengeance está activo."*, *"Muerte está activa."*… y, con un jefe vivo, *"¡No puedes
    cambiar las reglas ahora!"*;
  - las frutas de vida ya consumidas, con su frase (*"…te espesaría tanto la sangre que dejaría de correr"*);
  - las despedidas de los jefes que se van (las de Boss Checklist): Desert Scourge, Almeja Gigante, Crabulon,
    Cryogen, Aquatic Scourge y Brimstone Elemental;
  - y, 1 de cada 100 veces que Cryogen llega a su última fase, *"¡Cryogen está desvariando!"*.

  Los de lo que todavía no existe (la Mena Criónica de Cryogen, los niveles posteriores de la Lluvia Ácida…) se suman cuando llegue cada cosa (`STATUS_MESSAGES` en `config/ui.js`).
- **Mascotas** (como en Terraria): con su ítem, **clic derecho** la llama y otra vez la guarda. Te sigue flotando
  detrás del hombro, no choca ni recibe daño, y si te alejas mucho o cambias de dimensión aparece a tu lado. Queda
  guardada: vuelve cuando vuelves a entrar al mundo.
  - **Ojo con Sonrisa Sospechosa** (*Suspicious Grinning Eye*, la mascota del Ojo de Cthulhu): un ojito con el iris
    azul y una sonrisa de dientes. Sale en la bolsa del Ojo de Cthulhu, 1 de 4.
- Coordenadas y dimensión al morir, y recordatorio al reaparecer.
- **Nombre del bioma**, chico arriba al centro, 4 s al entrar a uno, vanilla o de Calamidad, como en Terraria. El mismo bioma no se repite antes de 90 s.
- **Descripciones:** los materiales, accesorios, pociones, invocaciones y armas con algo propio dicen qué son y para
  qué sirven, en gris debajo del nombre (`tools/lore.py`).
- **En el creativo**, las armaduras, espadas, lanzas, picos, hachas y pociones están en su grupo junto a las vanilla.
- **Mano rápida para el tótem** (como la tecla de cambiar de mano de Java): con un tótem de la inmortalidad
  en la mano, **clic derecho** (o mantener pulsado en táctil) lo pasa a la segunda mano, y lo que hubiera ahí
  vuelve a la mano. Bedrock no deja agregar teclas propias, por eso es con el clic.

## Comandos
| Comando | Qué hace | Quién |
|---|---|---|
| `/cal:musica [on\|off]` | Activa o apaga la música (jefes, zonas y eventos; la de los biomas propios suena sola). Sin nada, la alterna | todos |
| `/cal:hud [imagenes\|texto]` | La HUD de Rabia, Adrenalina y demás: imágenes arriba a la derecha o texto en el panel (cada jugador la suya; sin modo, pasa al otro) | todos |
| `/cal:evento <lluvia_acida\|luna_de_sangre\|tormenta_de_arena> <inicio\|fin>` | Empieza o termina un evento. La Luna de Sangre, si es de día, hace de noche primero | operadores, con trucos |
| `/cal:modo_dificil [on\|off]` | Pone o saca a mano el modo difícil del mundo (el del Muro de Carne). Sacarlo solo deshace el puesto a mano | operadores, con trucos |
| `/cal:kit <totems\|inicio\|carmesi\|fundida\|modo_dificil\|mecanicos\|clorofita> [jugadores]` | Kits para las pruebas beta, en cajas de shulker con nombre: **totems** (54 tótems) o el equipo de una etapa de la [progresión](PROGRESION) (la armadura, las armas, las herramientas y los accesorios de esa etapa y lo que sigue sirviendo de antes, comida, curación, las pociones que ya se pueden hacer, las frutas de vida y los potenciadores ya conseguidos y la invocación de los jefes que siguen). Todo lo encantable, al máximo: Protección IV, Filo V, Eficiencia V, Poder V, Irrompibilidad III, Reparación… Lo que hay en cada uno, en `config/kits.js` | operadores, con trucos |

En los celulares y tabletas, las armas y herramientas que se usan con clic derecho muestran el botón de **usar**.


Los modos de HUD son opciones de la beta: imágenes y glifos aún requieren validación visual. Si fallan, usa `/cal:hud texto`.
El aviso de bioma está diseñado para verse arriba al centro durante 4 s; no debe mostrar el prefijo `calhud.b:`.
