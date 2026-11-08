# Infección Astral
[← Wiki](Home)

**Estado: en el juego.** Las cinco etapas están hechas; los valores son un punto de partida y falta jugarlas en cliente.

## La idea

En Calamity, un meteorito infecta el mundo y su biomasa se extiende. Bedrock permite otra cosa que acá encaja mejor: **una dimensión propia de asteroides
flotantes**. La infección queda contenida: un cráter en el Overworld, con una grieta que lleva al lugar de donde vino.

La prueba mínima funcionó en el mundo de pruebas: registrar la dimensión, entrar, colocar una isla, morir, reaparecer, salir y caer al vacío. Falta probarla con
un jugador real y al reabrir un mundo guardado.

## En el lore de Cendra

Las estrellas también mueren, y sus cadáveres se pudren como un dios caído: es lo que en Cendra pudrió el Carmesí, pero en el cielo. Lo que cayó es un trozo de
**estrella muerta con mente propia**. No pertenece a Cendra, y ni Vorhal ni Maese Dorn saben qué es. Dorn mandó una máquina a investigar, **Astrum Aureus**, y
la perdió. Quien guardaba las estrellas, **Astrum Deus**, sigue en el cadáver, infectado también. Por eso la grieta no lleva a un mundo: lleva a **el Cadáver Estelar**,
la estrella muerta por dentro.

Esto mantiene la regla de los dos lugares: **The Sift** está debajo y lo consume el Vacío, y **el Cadáver Estelar** está arriba y lo consume la infección.

## Las etapas

| Etapa | Qué trae | Depende de |
| --- | --- | --- |
| 1. El meteorito | Tras el Golem, una caída anunciada crea un cráter cerca de un jugador, con **Mena Astral** y bloques infectados | Colocar estructuras sin dañar construcciones |
| 2. La grieta | Un portal en el cráter. Al entrar, el script te lleva al Cadáver Estelar y crea las islas de esa zona | La dimensión con jugador real |
| 3. El Cadáver Estelar | Islas de asteroides con enemigos propios y cofres | Generar islas sin bajones |
| 4. Astrum Aureus | Jefe caminante en el cráter: la máquina perdida de Dorn | Las etapas 1 y 3 |
| 5. Astrum Deus | Gusano gigante que nada entre las islas; es el jefe de la dimensión | Las etapas 2 y 3, y lo aprendido con los gusanos |

Cada etapa se juega sola antes de pasar a la siguiente. La 1 no necesita la dimensión.

## El meteorito (ya está)

Tras vencer al Golem, cada noche tiene chances de que caiga una vez por mundo, a 40–70 bloques de un jugador. Elige un lugar en tierra firme y lejos de
construcciones; si no encuentra, espera. Avisa, cae encendido, hace daño al llegar y abre un **cráter fijo** de Piedra Astral con **Mena Astral** (poder de pico 225). La mena
se funde en **Lingote Astral** en la Forja Infernal. Los operadores pueden probarlo con `/cal:meteorito [x y z]`.

## El Cadáver Estelar

- **Terreno:** el generador solo da vacío, así que las islas las coloca el script como estructuras, a medida que el jugador avanza. Son ~8 formas distintas, que se
  repiten giradas, y puentes de cristal entre las grandes.
- **Caer:** el vacío mata, igual que en el End. Por eso conviene dar una salida: las Alas ayudan, y las islas quedan cerca al principio.
- **Salir:** volver por la grieta, o morir: se reaparece en el Overworld.
- **Ambiente:** niebla propia y, con el pack privado, la música de la Infección Astral; paleta de pizarra violácea con turquesa y fuego. El cielo real hay que verlo en cliente.

## Enemigos

Calamity tiene dieciséis; alcanzan **seis**, dibujados con cubos y láminas como el resto:

| Enemigo | Dónde | Idea |
| --- | --- | --- |
| Slime Astral | Cráter e islas | El básico. Slime vanilla recoloreado |
| <img src="https://raw.githubusercontent.com/wiki/rodrigodeff/calamidad-wiki/images/render_astral_mantis.png" height="32"> Mantis Astral | Cráter e islas | Salta y corta |
| <img src="https://raw.githubusercontent.com/wiki/rodrigodeff/calamidad-wiki/images/render_nova.png" height="32"> Nova | Islas | Vuela, se acerca y explota |
| <img src="https://raw.githubusercontent.com/wiki/rodrigodeff/calamidad-wiki/images/render_astralachnea.png" height="32"> Astralachnea | Islas | Araña que trepa y escupe |
| <img src="https://raw.githubusercontent.com/wiki/rodrigodeff/calamidad-wiki/images/render_hadarian.png" height="32"> Hadarian | Islas | Vuela y dispara |
| <img src="https://raw.githubusercontent.com/wiki/rodrigodeff/calamidad-wiki/images/render_atlas.png" height="32"> Atlas | Islas grandes | Cuerpo a cuerpo pesado, casi un minijefe |

## Equipo

- **Materiales:** Mena Astral, Lingote Astral (Forja Infernal) y Polvo Estelar de los enemigos.
- **Pico Astral**, **Armadura Astral** y dos armas con mecánicas propias, sin ser solo más daño.
- Los valores se ubican en [Progresión](PROGRESION), entre lo del Golem y lo del Dragón del End.

## Riesgos

- **API beta:** las dimensiones propias pueden cambiar con una versión de Minecraft.
- **Mundos guardados:** falta comprobar qué pasa al guardar y reabrir. Quitar la dimensión después de usarla también puede dar problemas.
- **Multijugador:** dos grupos en distintas zonas generan islas a la vez.
- **Rendimiento:** colocar islas tiene que repartirse entre ticks.
- **Construcciones:** el cráter no debe caer sobre casas ni estructuras: elegir un lugar libre, o tierra sin construir.
- **Etapa final de Vanilla:** el Wither y el Dragón siguen en su lugar: no se mueven.

## Lo que falta decidir

- Si el meteorito debe volver a caer. Hoy cae una sola vez por mundo.
- Si Astrum Aureus se invoca con un objeto o se despierta en el cráter.
- Cuántas islas por zona y qué tan lejos se puede llegar.
