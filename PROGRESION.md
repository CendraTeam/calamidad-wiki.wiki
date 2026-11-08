# Progresión de Calamidad

La guía para que todo lo que se agregue quede en orden: qué se consigue antes y qué después, qué pide cada
bloque y cuánto aguanta cada jefe. Sigue a Calamity y a Terraria, adaptados a Minecraft.

## Reglas
1. **El orden de los jefes es el de Calamity:** el de su lista de jefes (BossChecklist,
   `ModSupport/WeakReferenceSupport.cs`). Los jefes vanilla ocupan el lugar del jefe de Calamity que les
   corresponde, por su potenciador o por su papel. El Guardián Anciano es la excepción: es un jefe propio de
   Minecraft, el de su monumento, y va entre Crabulon y el modo difícil sin reemplazar a nadie.
2. **Ningún jefe es más débil que el anterior.** Si el equipo de una etapa te hace más fuerte, los jefes que
   vienen después lo tienen en cuenta: más vida, más daño o las dos cosas.
3. **El poder de pico es el de Terraria.** Cada bloque pide el MinPick de su tile, y cada pico tiene un poder
   (`PICK_POWER` en `Calamidad_BP/scripts/config/world.js`; el de cada bloque, `pickaxe=` en `tools/blocks.py`). Con
   menos poder, el bloque tarda **cinco veces más** en romperse y **no suelta nada** (como la obsidiana con un pico de
   madera), y un aviso dice qué pico hace falta. Es nativo: la tabla de botín del bloque pide el pico. Con Toque de
   Seda sí sueltan el bloque (Bedrock no deja evitarlo), y con explosiones no sueltan nada.
4. **Cada equipo nuevo es mejor que el anterior:** la Armadura Fundida supera a la netherita, que se consigue
   antes.
5. **Lo vanilla cuenta.** El diamante y la netherita son etapas de la progresión, como las armaduras y los
   picos de Terraria.

## Poder de pico
| Pico | Poder | En Terraria | Pica |
|---|---|---|---|
| Madera, oro | 35 | cobre/estaño | — |
| Piedra | 40 | hierro/plomo | — |
| Hierro | 55 | oro/platino | Mena de Carmesita y Prisma Marino (55) |
| Diamante | 60 | (por debajo del de Pesadilla) | — |
| Netherita | 65 | Pico de Pesadilla | Mena de Piedra Infernal, Piedra Carmesí y Mena de Aerialita (65) |
| **Pico Mortífero** (carmesita) | 70 | Pico Mortífero | lo mismo, sin pasar por el Nether |
| **Pico Franja del Cielo** (Aerialita) | 95 | Skyfringe Pickaxe (Calamity: 105) | lo mismo que el Mortífero; tras el jefe del bioma malvado. Con 105 picaría los Riscos y el Fundido dejaría de hacer falta |
| **Pico Fundido** | 100 | Pico Fundido | Riscos de Azufre: Escoria, Losa y Hueso Calcinado (100); **Mena de Paladio** (100) |
| **Pico de Paladio** | 130 | Palladium Pickaxe | el Basalto del Mar Hundido (110), la **Mena de Oricalco** (130) y lo de arriba, más rápido |
| **Pico de Oricalco** | 165 | Orichalcum Pickaxe | **Suevita Infernal** (150), la **Mena de Titanio** (150) y lo de arriba |
| **Pico de Titanio** | 190 | Titanium Pickaxe | lo de arriba, más rápido |
| **Pico-Hacha Sagrado** | 200 | tras los tres mecánicos | todo lo de arriba, más rápido, y tala; la clorofita (200) |
| **Pico de Clorofita** | 210 | tras picar la clorofita | lo mismo, más rápido; el Ladrillo Lihzahrd (210) |
| **Pico-Sierra** | 230 | el Golem | todo, más rápido |

Cada pico también **mina más rápido** (`minecraft:digger`, con Eficiencia encima): el Mortífero a 8, el Franja del Cielo
a 9, el Fundido a 10 y el de Paladio a 11 (la netherita vanilla, a 9).

El plan conserva una mena por escalón (sin las dualidades de Terraria; ver «Plan del modo difícil» en el
ROADMAP). Ya existen el **Paladio**, habilitado por hardmode, el **Oricalco**, tras el primer mecánico, y el **Titanio**, tras
el segundo. Las vetas de Oricalco y Titanio solo aparecen en chunks nuevos. El **equipo Sagrado** usa los Lingotes Sagrados de los mecánicos y sus tres almas, que exigen vencerlos a los tres
aún deben completarse. Las **vetas latentes** de Paladio se revelan en zonas cargadas donde esos bloques ya existen;
no añaden vetas a chunks antiguos generados sin ellas.

Los Restos Calcinados (la tierra de los Riscos) se cavan con cualquier cosa, como la tierra, aunque en Calamity
también piden 100.

## Etapas
| Etapa | Equipo | Jefes (peso en Calamity) | Lo que desbloquea |
|---|---|---|---|
| 1. Inicio | Bolsa de Inicio, piedra, hierro (y el Gancho de Agarre), las [cañas](Pesca#cañas) Wulfrum, Naval (del Mar Hundido) y de la Garza (Aerialita) y las pociones de pesca (Orbes de Sangre), el Guía y el Mercader en tu casa ([NPC del pueblo](NPC-del-pueblo)); la Enfermera con la primera fruta de vida; el Rey del Mar tras la Almeja Gigante y el Desert Scourge, Armadura Wulfrum (tras el Ojo de Cthulhu, la Lluvia Ácida en el Mar Sulfúrico y la Armadura Sulfúrica) | **Rey Slime** (1, Terraria), **Desert Scourge** (1,6), **Almeja Gigante** (1,61, dormida en el Mar Hundido bajo los desiertos y en los océanos tibios), **Ojo de Cthulhu** (2, Terraria: de noche; abre la Lluvia Ácida y la Luna de Sangre, y trae Carmesita), **Crabulon** (2,7, en las Cuevas de Champiñón Brillante), **Cerebro de Cthulhu** (3, Terraria: el jefe del Carmesí), **Perforadores** (3,99, Calamity: también del Carmesí; su invocación lleva Aerialita), **Abeja Reina** (4, Terraria: en una jungla o cerca de una colmena), **Esqueletron** (5, Terraria: de noche; abre los Cofres Antiguos del Abismo), **Guardián Anciano** (jefe propio de Minecraft, el de su monumento oceánico: no ocupa el lugar de ningún jefe de Calamity o Terraria) | sus accesorios y armas; el **Carmesí** con su Carmesita (los abismos llevan bajo la Piedra Carmesí, que pide 65); tras el Cerebro, la **Aerialita** de las islas flotantes y la Armadura Aerospec |
| 2. Diamante y netherita | diamante; en el Nether, netherita (≈ Pesadilla/Carmesí) | — | el pico de netherita pica la **Piedra Infernal** |
| 3. Fundida (fin de antes del modo difícil) | **Armadura y Pico Fundidos** (Piedra Infernal y la plantilla de las ruinas de los Riscos); después, la **Armadura de Estatigel** (por encima de la Fundida) | **Slime God** (6,7, Calamity: con el Gel Contaminado del Carmesí) | el Pico Fundido pica los **Riscos de Azufre**: Núcleo Impío, Espada de Azufre, Hombrera Parteescoria, Antorcha Sombría, Brimrosa; con la Piedra Infernal y los Champiñones Brillantes, la Champiñita (Lanza de Champiñón y Hammush; en Terraria, de modo difícil) |
| 3½. El Muro de Carne | Fundida o Estatigel; un puente sobre un mar de lava del Nether | **Muro de Carne** (7, Terraria: con el Muñeco Vudú del Guía, que suelta el Demonio Vudú) | el **modo difícil**; una de sus armas (Rompedora 20, Carnicería 17, Rifle de Asalto Mecánico), a veces un emblema (+15 % de su clase) y el **Corazón Demoníaco** (una casilla de accesorio más) |
| 4. Modo difícil | Fundida y lo de los jefes anteriores; el **Paladio** (Forja Infernal: pico, armadura, espada, pica y repetidor); las **Almas de Luz** (monstruos del cielo, desde la altura de las islas) y **de Noche** (del Carmesí y del Nether), 1 de 5 de los que mata un jugador | **Cryogen** (8,5), **Aquatic Scourge** (9,5), **Brimstone Elemental** (10,5), **El Destructor** (11, Terraria: el primer jefe mecánico, de noche con el Gusano Mecánico; Almas del Poder y Lingotes Sagrados) | Esencias de Eleum y del Caos, sus armas y accesorios; tras Cryogen, el **Arcimago** congelado (hay que liberarlo); tras la primera raid ganada, el **Goblin Tinkerer** (la reforja); en modo difícil el Rey del Mar vende el Marisco; piden el modo difícil del Muro de Carne, que trae las raids (como la Invasión Pirata) y el **Mar Hundido** (Pescador Cegado, Serpiente Marina; la Almeja suelta la **Armadura de Molusco**, por encima de la Fundida, y sus armas) Alto en el cielo, las **Wyvern** dan Almas del Vuelo para las **Alas de Ángel y de Demonio**, mejores que las de Skyline. |
| 5. Final (por ahora) | lo mejor que haya | **Wither** (12,81, Astrum Aureus: Celda de Combustible Estelar), **Devastador** (16,5, Ravager), **Dragón del End** (18,6, Dragonfolly: Contenedor de Rayo Rojo), **Warden** (20, Polterghast: Ectocorazón) | potenciadores de Rabia y Adrenalina |

## Vida de los jefes
Referencia: espada de netherita con Filo V (15,25 por golpe, 2 golpes por segundo como máximo). La vida de
los jefes vanilla es la efectiva (se divide el daño que reciben, `VANILLA_BOSS_HEALTH`). En Rev y Muerte los de
Calamidad tienen ×1,25.

| Jefe | Vida (Normal) | Golpes seguidos (Normal) | Daño de contacto |
|---|---|---|---|
| <img src="https://raw.githubusercontent.com/wiki/rodrigodeff/calamidad-wiki/images/render_king_slime.png" height="32"> Rey Slime | 600 | 20 s | 5 (solo en el aire) |
| <img src="https://raw.githubusercontent.com/CalamityTeam/CalamityModPublic/1a8cebd27ec5615316b78f71973446b5528d2b78/NPCs/DesertScourge/DesertScourgeHead_Head_Boss.png" width="24" height="24"> Desert Scourge | 900 | 30 s | cabeza 6, cuerpo 3 |
| <img src="https://raw.githubusercontent.com/CalamityTeam/CalamityModPublic/1a8cebd27ec5615316b78f71973446b5528d2b78/NPCs/SunkenSea/GiantClam_Head_Boss.png" width="24" height="24"> Almeja Gigante | 950 | 31 s | 7 al caer en el pisotón |
| <img src="https://raw.githubusercontent.com/wiki/rodrigodeff/calamidad-wiki/images/render_eye_of_cthulhu.png" height="32"> Ojo de Cthulhu | 980 | 32 s | 6 / 7 / 8 según la fase |
| <img src="https://raw.githubusercontent.com/CalamityTeam/CalamityModPublic/1a8cebd27ec5615316b78f71973446b5528d2b78/NPCs/Crabulon/Crabulon_Head_Boss.png" width="24" height="24"> Crabulon | 1000 | 33 s | 6 (el Salto Colosal, 8) |
| <img src="https://raw.githubusercontent.com/wiki/rodrigodeff/calamidad-wiki/images/render_brain_of_cthulhu.png" height="32"> Cerebro de Cthulhu | 1000 + 12 Creepers de 14 | 38 s | 6 / 7; Creepers 4 |
| Perforadores | 600 + gusanos de 135, 160 y 295 | 39 s | Colmena 6 sin gusanos; gusanos 4–6 |
| Guardián Anciano | 1200 | 39 s | vanilla (y su Rayo del Anciano) |
| <img src="https://raw.githubusercontent.com/wiki/rodrigodeff/calamidad-wiki/images/render_queen_bee.png" height="32"> Abeja Reina | 1250 | 41 s | 7 (8 al embestir); abejas 2, aguijones 3 |
| <img src="https://raw.githubusercontent.com/wiki/rodrigodeff/calamidad-wiki/images/render_skeletron.png" height="32"> Esqueletron | 1400 + 2 manos de 140 (casi inmune con manos) | 46 s | 7 (9 girando, 30 de día); manos 6 |
| <img src="https://raw.githubusercontent.com/CalamityTeam/CalamityModPublic/1a8cebd27ec5615316b78f71973446b5528d2b78/NPCs/SlimeGod/SlimeGodCore_Head_Boss.png" width="24" height="24"> Slime God | 820 + 780 (Paladines; se dividen a la mitad) | 52 s | Paladines 6 en el aire (las mitades 5); bolas 3 |
| <img src="https://raw.githubusercontent.com/wiki/rodrigodeff/calamidad-wiki/images/render_wall_of_flesh.png" height="32"> Muro de Carne | 1700 | 56 s | el anillo 10; rayos 5; Hambrientos 4; la lengua 6 |
| <img src="https://raw.githubusercontent.com/wiki/rodrigodeff/calamidad-wiki/images/render_queen_slime.png" height="32"> Reina Slime | 1750 | 57 s | 9 en el aire; la onda al caer 10; púas 6 |
| <img src="https://raw.githubusercontent.com/CalamityTeam/CalamityModPublic/1a8cebd27ec5615316b78f71973446b5528d2b78/NPCs/Cryogen/Cryogen_Phase1_Head_Boss.png" width="24" height="24"> Cryogen | 1800 | 59 s | 8 (escudo 5) |
| <img src="https://raw.githubusercontent.com/CalamityTeam/CalamityModPublic/1a8cebd27ec5615316b78f71973446b5528d2b78/NPCs/AquaticScourge/AquaticScourgeHead_Head_Boss.png" width="24" height="24"> Aquatic Scourge | 2100 | 69 s | cabeza 9, cuerpo 5 |
| <img src="https://raw.githubusercontent.com/CalamityTeam/CalamityModPublic/1a8cebd27ec5615316b78f71973446b5528d2b78/NPCs/BrimstoneElemental/BrimstoneElemental_Head_Boss.png" width="24" height="24"> Brimstone Elemental | 2400 | 79 s (más su 20 % de reducción) | 10 |
| <img src="https://raw.githubusercontent.com/wiki/rodrigodeff/calamidad-wiki/images/render_destroyer.png" height="32"> El Destructor | 2600 | 85 s (cualquier segmento cuenta) | cabeza 10, cuerpo 6; láseres 6 |
| Los Gemelos | 1330 cada uno | 87 s entre los dos | contacto 9 y 12 en la fase 2; láseres y Llamas Malditas 7 |
| <img src="https://raw.githubusercontent.com/wiki/rodrigodeff/calamidad-wiki/images/render_skeletron_prime.png" height="32"> Esqueletron Mayor | 1700 + 245 por brazo | 88 s con sus cuatro brazos | cabeza 9 (13 girando), sierra 10, prensa 9; rockets 7 y 5 de explosión; láseres 6 |
| <img src="https://raw.githubusercontent.com/wiki/rodrigodeff/calamidad-wiki/images/render_plantera.png" height="32"> Plantera | 2680 + 8 tentáculos de 14 | 88 s (más lo que tarden sus tentáculos) | 11 / 15 con la flor; tentáculos 8; semillas 6–8 |
| Wither | 2700 | 89 s | vanilla |
| <img src="https://raw.githubusercontent.com/wiki/rodrigodeff/calamidad-wiki/images/render_ashka_echo.png" height="32"> Eco de Ashka | 2720 + 2 ecos de 300 (invulnerable con ellos) | 90 s (más los ecos) | contacto 11; rayos 9; ecos 9 |
| <img src="https://raw.githubusercontent.com/wiki/rodrigodeff/calamidad-wiki/images/render_golem.png" height="32"> Golem | 2750 + 2 puños de 240 (la mitad de daño con puños) | 90 s (más los puños) | 12 en el aire; onda 11; puños 13; fuego 8, láseres 9 |
| <img src="https://raw.githubusercontent.com/CalamityTeam/CalamityModPublic/1a8cebd27ec5615316b78f71973446b5528d2b78/NPCs/AstrumAureus/AstrumAureus_Head_Boss.png" width="24" height="24"> Astrum Aureus | 2850 | 93 s | 13 en el aire; rayos 10 |
| <img src="https://raw.githubusercontent.com/CalamityTeam/CalamityModPublic/1a8cebd27ec5615316b78f71973446b5528d2b78/NPCs/PlaguebringerGoliath/PlaguebringerGoliath_Head_Boss.png" width="24" height="24"> Plaguebringer Goliath | 3100 | 102 s | 13 (16 al embestir); misiles 10, aguijones 7, bombas 8 |
| <img src="https://raw.githubusercontent.com/CalamityTeam/CalamityModPublic/1a8cebd27ec5615316b78f71973446b5528d2b78/NPCs/AstrumDeus/AstrumDeusHead_Head_Boss.png" width="24" height="24"> Astrum Deus | 3800 (cualquier segmento cuenta) | 125 s | cabeza 14, cuerpo 8; rayos 10 |
| Dragón del End | 5000 | 164 s | vanilla |
| Warden | 5500 | 180 s | vanilla |

Para un jefe nuevo: se ubica por su peso en la lista de Calamity, y su vida y su daño quedan entre los del
anterior y el siguiente.

## Lo que todavía no cierra
Pendientes de balance con el Muro de Carne y el Paladio ya implementados (ver también el ROADMAP):
- **Balance de jefes vanilla:** revisar el daño efectivo del Wither, Dragón y Warden con los multiplicadores
  de dificultad y sus ataques por script; no basta comparar su vida.
- **La Brimrosa en Calamity es de muy al final** (Bloodstone, después de Providence); aquí sale con Núcleos
  Impíos, después de la Fundida. Se acepta como montura temprana de los Riscos.
- **La Champiñita es de modo difícil en Terraria** (clorofita, tras los tres mecánicos): aquí sale con la Fundida.
  Cuando lleguen los mecánicos y la clorofita, pasará a esa etapa (ROADMAP, V7).

## Escalado de la vida del tramo final
Hasta la 0.26 la vida subía de a 20–100 puntos por jefe desde Plantera, y entre Aureus y Deus quedaban 120 puntos para cuatro jefes de
Calamity. Se abrió el tramo a partir del Golem, con saltos que se noten. Aplicado con Plaguebringer Goliath; los que faltan (Fishron, el
Cultista y el Señor de la Luna) tienen su lugar reservado:

| Jefe | Peso en Calamity | Antes | Ahora |
|---|---|---|---|
| <img src="https://raw.githubusercontent.com/wiki/rodrigodeff/calamidad-wiki/images/render_golem.png" height="32"> Golem | 12,8 | 2750 | 2750 (sin cambio) |
| <img src="https://raw.githubusercontent.com/CalamityTeam/CalamityModPublic/1a8cebd27ec5615316b78f71973446b5528d2b78/NPCs/AstrumAureus/AstrumAureus_Head_Boss.png" width="24" height="24"> Astrum Aureus | 12,85 | 2780 | 2850 |
| <img src="https://raw.githubusercontent.com/CalamityTeam/CalamityModPublic/1a8cebd27ec5615316b78f71973446b5528d2b78/NPCs/PlaguebringerGoliath/PlaguebringerGoliath_Head_Boss.png" width="24" height="24"> Plaguebringer Goliath | después del Golem | — | 3100 |
| Duke Fishron (falta, opcional) | después del Golem | — | 3300 (reservado) |
| Lunatic Cultist (falta) | antes de Astrum Deus | — | 3500 (reservado) |
| <img src="https://raw.githubusercontent.com/CalamityTeam/CalamityModPublic/1a8cebd27ec5615316b78f71973446b5528d2b78/NPCs/AstrumDeus/AstrumDeusHead_Head_Boss.png" width="24" height="24"> Astrum Deus | 17 | 2900 | 3800 (las dos mitades, una sola barra) |
| Señor de la Luna (falta) | después de Astrum Deus | — | 4500 (reservado) |
| Dragón del End (Dragonfolly) | 18,6 | 2800 | 5000 |
| Warden (Polterghast) | 20 | 3000 | 5500 |

- El Dragón y el Warden suben con `VANILLA_BOSS_HEALTH` (`config/bosses.js`), y su daño se revisa junto con la vida (ver arriba).
- El daño sube igual que la vida: cada jefe nuevo pega entre lo que pega el anterior y el siguiente.
- El equipo acompaña: después de la Armadura Astral (44 de protección) viene la Armadura de la Plaga, de Plaguebringer Goliath.
- Los números son una primera estimación, para ajustar con partidas.

## Lo que falta en el camino (comparado con Calamity)
Revisado contra la guía de progresión de la wiki de Calamity (escrita para su versión 2.1.2) y el código de Calamidad. **Adaptado** es
una diferencia a propósito y no se corrige; **falta** es contenido que no existe todavía.

**Antes del modo difícil:** completo salvo detalles. Adaptado: el Guardián Anciano agregado, la Brimrosa temprana y la Champiñita con
la Fundida (arriba). Falta: el Bandido (NPC de armas arrojadizas) y las clases propias de Calamity, que no se van a copiar.

**Modo difícil temprano:**
- Adaptado: **una mena por escalón** (Paladio → Oricalco → Titanio) en vez de las parejas de Terraria; Cobalto, Mitrilo y Adamantita no
  existen.
- Falta: **Mena Criónica** de Cryogen y el **Arcimago** (M13 y N8 del ROADMAP); la **Esencia de Luz Solar** (Calamity la da en el espacio).

**Después de Plantera:**
- Falta: **Mena Perenne** (necesita a Plantera y al Eco de Ashka, que reemplaza a la Calamitas Clone), los **Núcleos de Calamidad** y las
  **Cenizas de Calamidad** que suelta la Calamitas Clone: el Eco de Ashka tendría que dar algo que cumpla ese papel.
- Falta: **Gran Tiburón de Arena** (Tormenta de Arena, ya existe el evento) y **Leviathan y Anahita**. Los dos van antes de Astrum Aureus.
- Adaptado: Astrum Aureus se pelea después del Golem (en Calamity, antes), porque el meteorito cae tras el Golem.

**Después del Golem:**
- Falta: **Plaguebringer Goliath** y sus enemigos en la jungla, **Duke Fishron** (opcional) y la **Escoria del Abismo** con su armadura.
  El Ravager está como el devastador vanilla de las raids, sin pelea de jefe.
- Falta: **Lunatic Cultist**, el paso previo a Astrum Deus.
- Adaptado: la **Mena Astral** se pica desde el meteorito, no después de Astrum Deus (en Calamity, antes solo da hollín).

**Después de Astrum Deus:** falta todo el cierre del modo difícil.
- **Señor de la Luna**, el último jefe del modo difícil. Con él llegarían la **Luminita**, la **Exodio** y la armadura siguiente.
- Después: enemigos profanados, Necroplasma y la Esencia Impía; **Guardianes Profanados**, **Providence**, los tres de la Marca (Storm Weaver,
  Ceaseless Void, Signus), **Polterghast** y el **Old Duke**. Hoy el Dragón del End y el Warden ocupan los lugares de Dragonfolly y Polterghast.
- Más lejos: Devorador de Dioses, Yharon, Mecas Exo y Calamitas Suprema (el horizonte del ROADMAP y el [Lore](Lore)).

**Orden propuesto para seguir:** Plaguebringer Goliath, con el escalado de arriba y un escalón de equipo después de la Armadura Astral;
el Cultista y el Señor de la Luna para cerrar el modo difícil; Fishron, el Gran Tiburón y Leviathan cuando haya lugar.

## Apariciones y materiales adaptados

El Brujo Renegado se desbloquea en modo difícil; el Congelamiento Infernal, tras vencer
a Brimstone Elemental. Estos filtros se aplican a nuevas apariciones y no borran enemigos
ya guardados al recargar. La Babosa Criogénica y Rimehound conservan acceso temprano a
Eleum para fabricar la Llave Criogénica. La Esencia del Caos sigue disponible antes del
modo difícil para las recetas de los Riscos de esa etapa, como la Hombrera Parteescoria.
Son rutas adaptadas a Bedrock, no los requisitos exactos de Terraria/Calamity.
