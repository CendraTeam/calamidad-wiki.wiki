# Pesca

La pesca de Terraria sobre la caña vanilla. Se pesca como siempre; además, cada captura puede traer algo de Calamidad
según el bioma y el **poder de pesca**, y a veces una **caja**. Las **cañas de Calamity** pescan con más poder. Lo demás
de la pesca de Terraria y Calamity (peces de cada bioma, el Pescador) viene después, sobre esta base
([ROADMAP](ROADMAP#pesca)).

## Poder de pesca
Como en Terraria, decide qué tan raro es lo que sale.

| Qué | Poder |
|---|---|
| Caña de pescar | 20 (la de madera de Terraria con un cebo, porque en Minecraft no hay cebo) |
| [Cañas de Calamity](#cañas) | 25 a 40 |
| Suerte Marina | +10 por nivel |
| <img src="https://raw.githubusercontent.com/wiki/rodrigodeff/calamidad-wiki/images/fishing_potion.png" height="24"> Poción de Pesca | +15 |
| Lluvia | ×1,2 |

Atracción no cambia el poder: hace que piquen antes, como en vanilla.

## Cañas
Se hacen con una caña de pescar y los materiales indicados en [Recetas](Recetas#armas-y-herramientas):
Wulfrum usa 8 chatarras, Garza 8 lingotes de Aerialita y Naval una mezcla de Piedra Naval, Prisma Marino y Fragmento de Perla.
El poder de la tabla es el valor base que usa el addon; no hace falta equipar un cebo. Aceptan los encantamientos de la caña (Suerte
Marina, Atracción, Irrompibilidad, Reparación) y se arreglan en el yunque con otra igual.

| Caña | Poder | Lo suyo |
|---|---|---|
| <img src="https://raw.githubusercontent.com/CalamityTeam/CalamityModPublic/1a8cebd27ec5615316b78f71973446b5528d2b78/Items/Fishing/FishingRods/WulfrumRod.png" height="24"> Caña Wulfrum | 25 | pesca Chatarra Wulfrum (1 de cada 5 capturas) y Núcleos de Energía (1 de 15) |
| <img src="https://raw.githubusercontent.com/CalamityTeam/CalamityModPublic/1a8cebd27ec5615316b78f71973446b5528d2b78/Items/Fishing/FishingRods/NavyFishingRod.png" height="24"> Caña Naval | 35 | el anzuelo electrocuta a los monstruos que tiene cerca (2 de daño por segundo) |
| <img src="https://raw.githubusercontent.com/CalamityTeam/CalamityModPublic/1a8cebd27ec5615316b78f71973446b5528d2b78/Items/Fishing/FishingRods/HeronRod.png" height="24"> Caña de la Garza | 40 | ×1,1 de poder en el cielo (con el anzuelo a la altura de las islas flotantes) |

En Bedrock solo se pesca con la caña vanilla, así que al tomar una de estas en la mano se vuelve una caña de pescar con
su nombre y su poder (en la descripción); al cambiar de casilla vuelve a ser la propia, con su desgaste y sus
encantamientos. Las demás cañas de Calamity llegan con sus materiales ([ROADMAP](ROADMAP#pesca)).

## Pociones
Las tres de pesca de Terraria, con Orbes de Sangre como las demás ([Luna de Sangre](Luna-de-Sangre#pociones-con-orbes-de-sangre)):
un frasco de agua, 2 orbes y su ingrediente. Mientras duran se ven en la HUD.

| Poción | Ingrediente | Qué hace | Dura |
|---|---|---|---|
| Pesca | panal | +15 de poder de pesca | 8 min |
| Sonar | pez tropical | al picar, la barra de acción dice qué vas a pescar (lo de Calamidad, o «algo común» si va a salir lo vanilla), y al recoger sale eso | 8 min |
| Cajas | resina | una de cada 4 capturas es una caja, en vez de 1 de 10 | 4 min |

## Qué sale
Cada captura sortea cuatro rarezas con la probabilidad de Terraria (1 en *base ÷ poder*, como mucho 1 en 2):
poco común (base 300), rara (1050), muy rara (2250) y legendaria (4500). Sale lo de la rareza más alta que haya tocado
y que tenga algo en ese bioma; si no, queda lo vanilla (peces, basura o tesoros). Con la caña sola, algo poco común sale
1 de cada 15 veces; con Suerte Marina III y lloviendo, 1 de cada 5.

| Bioma | Poco común | Rara | Muy rara | Legendaria |
|---|---|---|---|---|
| Océanos (las ostras de Terraria) | 1–2 Fragmentos de Perla | Perla Blanca | Perla Negra | Perla Rosa |
| Mar Sulfúrico | 1–2 Escamas Sulfúricas | 3–5 Escamas Sulfúricas | — | — |
| Carmesí | 1–2 Vértebras | Muestra de Tejido | — | — |

Las muy raras y las legendarias se avisan en el chat a quien las pescó. Las perlas se cambian por esmeraldas
([Recetas](Recetas#materiales)).

## Cajas
Como en Terraria, **una de cada 10 capturas es una caja** (1 de 4 con la [Poción de Cajas](#pociones)). Se abren con clic derecho, como las bolsas del tesoro. Cuál
sale depende de la rareza que tocó: muy rara o legendaria, la **de Oro**; rara, **la del bioma** (o la de Hierro si
el bioma no tiene); poco común, la **de Hierro** (o la del bioma, la mitad de las veces); y si no, la **de Madera**.

| Caja | Dónde | Trae |
|---|---|---|
| De Madera | cualquier lado | pepitas de hierro u oro o lingotes de cobre, esmeraldas, pociones, flechas; a veces una etiqueta, una montura, una rienda o el Paraguas |
| De Hierro | cualquier lado | lingotes de hierro u oro, esmeraldas, pociones, frascos de experiencia |
| De Oro | cualquier lado | lingotes de oro, diamantes, esmeraldas, pociones, experiencia; a veces la Herradura de la Suerte, el Globo Rojo Brillante o la Furia Estelar (los de las islas flotantes), o una manzana de oro encantada |
| Oceánica | océanos y playas | fragmentos de prismarina, Fragmentos de Perla, Restos Marinos; a veces una Perla Blanca, una concha de nautilo o un corazón del mar |
| Carmesí | Carmesí | Vértebras, Carmesita en Bruto, Muestras de Tejido, Lingotes de Carmesita; a veces el Collar del Pánico, la Vara Carmesí o el Tenedor Podrido |
| Congelada | biomas nevados y helados | hielo azul y compacto, Esencia de Eleum, nieve en polvo, pociones (también de Calidez) |
| De la Jungla | junglas | bambú, cacao, sandía, Aguijones, panales |
| Sulfúrica (Calamity) | Mar Sulfúrico | Arena o Arenisca Sulfúrica, Escamas Sulfúricas, troncos de Madera Ácida; a veces una Lágrima Cáustica |

Las pociones que traen son las de Minería, Cazador, Piel de Hierro, Aguante y Arquería. Las cajas de
modo difícil, las de los Riscos (pescando en lava) y las del Mar Hundido vienen después
([ROADMAP](ROADMAP#pesca)).
