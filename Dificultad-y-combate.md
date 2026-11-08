# Dificultad y combate

Los modos de Calamity, la vida de los jefes, Rabia y Adrenalina, el daño a la defensa y las mejoras permanentes.

## Dificultades
Revengeance y Muerte requieren la dificultad del mundo **Difícil**. No se pueden cambiar con un jefe vivo.
Si bajas la dificultad del mundo, sus modificadores quedan en pausa. La Reliquia de Muerte puede activar Muerte
directamente; al desactivarla vuelves a Revengeance. **Hardmode es otra cosa:** es la etapa de progresión abierta por el Muro de Carne.
Se activan con las reliquias ([Recetas](Recetas#dificultad-y-mejoras)), para todo el mundo: la **Reliquia de
Revengeance** prende o apaga Revengeance, y la **Reliquia de Muerte** pasa a Muerte (o vuelve a Revengeance).

| | Calamity (oficial) | Calamidad (Bedrock) |
|---|---|---|
| Enemigos | IA nueva, más agresiva | +10 % / +20 % de velocidad y ×1,2 / ×1,4 de daño (Rev / Muerte) para compensar la IA |
| Armadura | la defensa **resta** daño, así que rinde poco contra golpes fuertes | los golpes enemigos **ignoran** el 25 % / 40 % de la armadura y de la Protección |
| Apariciones | `spawnRate × 0.85` (+17,6 %) | +17,6 %: cada hostil natural puede traer un compañero (máx. 12 cerca) |
| Jefes | ataques nuevos | ×1,25 / ×1,5 de daño (Warden ×1 / ×1,1), más vida y dos ataques nuevos cada uno |
| Debuffs (Muerte) | "especialmente letales" | duran un 50 % más |

### Jefes en multijugador
Como en Calamity, los jefes aguantan más con más jugadores cerca (a menos de 128 bloques): ×1,75
con 2 jugadores, ×2,25 con 3 y +0,5 por cada jugador extra. Vale en cualquier dificultad y también
para los jefes vanilla, porque se aplica dividiendo el daño que reciben.

### Vida de los jefes vanilla
En Minecraft los jefes vanilla caen rápido con equipo bueno. Calamidad les sube la vida (dividiendo el
daño que reciben, así que la barra baja más despacio) para que cada uno quede en su lugar del orden de
progresión, nunca más débil que el jefe anterior ([Progresión](PROGRESION)):

| Jefe | Normal | Rev | Muerte |
|---|---|---|---|
| Guardián Anciano (80) | ×15 | ×18 | ×22 |
| Wither (600) | ×4,5 | ×5,5 | ×6,5 |
| Dragón del End (200) | ×14 | ×17 | ×20 |
| Warden (500) | ×6 | ×7,5 | ×9 |

Se suma al escalado por jugadores. Los jefes de Calamidad tienen su propia vida (en Rev/Muerte, ×1,25).

La tabla completa y actualizada de vida está en [Progresión](PROGRESION#vida-de-los-jefes).
Los tiempos de golpes continuos son referencias teóricas; no predicen la duración real de una pelea.

### Tótem de la inmortalidad
Funciona como el vanilla (animación, partículas y efectos): deja muy poca vida y el resto llega con la Regeneración.
Calamidad agrega:
- Cuando se activa, quita los debuffs de Calamidad (Quemadura de Escarcha, Llamas de Azufre, Descarga
  Estática...), que el tótem vanilla no conoce y que seguían haciendo daño con el jugador en 1 de vida.
- **Gracia propia de medio segundo (10 ticks):** empieza al confirmar que se consumió el tótem y
  bloquea los golpes siguientes salvo el vacío o `/kill`. Durante el tick en que el addon vuelve a aplicar
  el golpe mortal también protege frente a otros golpes simultáneos. Si el consumo solo se detecta al revisar
  las manos, el plazo cuenta desde esa detección. Sustituye los 2 segundos anteriores; es un ajuste del addon,
  no una reproducción demostrada de todas las reglas de inmunidad vanilla. Queda por validar en juego.
- **Aviso en el chat** para todos: el ícono del tótem, el nombre de quien lo usó y la causa (por ejemplo,
  "un golpe de Zombi", "un disparo de Esqueleto", "la lava", "una caída"). El ícono se ve con el pack
  privado (es el de Minecraft).

### Marchitamiento más fuerte (Rev/Muerte)
En Revengeance el Marchitamiento hace el doble de daño que el vanilla, y en Muerte el triple. Sube
con el nivel del efecto: el Marchitamiento III de las calaveras gigantes es muy peligroso, así que
conviene llevar leche.

### Por qué se perfora la armadura
En Minecraft la armadura y la Protección reducen un porcentaje del golpe (en Terraria la defensa resta un número fijo): con diamante completo y Protección IV llega apenas el 7 % del
golpe, y el juego deja de ser hardcore. En Revengeance y Muerte los golpes enemigos ignoran parte
de la armadura y de la Protección. A un jugador sin armadura no le cambia nada.

Daño por golpe (vida de 20; las frutas de vida suben el máximo hasta 36):

| Golpe | Equipo | Normal | Rev | Muerte |
|---|---|---|---|---|
| Zombi (4) | sin armadura | 4 | 4,8 | 5,6 |
| Zombi (4) | diamante + Protección IV | 0,3 | 1,1 | 1,9 |
| Cráneo del Wither (8) | diamante + Protección IV | 0,8 | 2,5 | 4,4 |
| <img src="https://raw.githubusercontent.com/CalamityTeam/CalamityModPublic/1a8cebd27ec5615316b78f71973446b5528d2b78/NPCs/Crabulon/Crabulon_Head_Boss.png" height="24"> Crabulon (6) | hierro | 3,1 | 5,0 | 6,7 |
| Dragón (15) | diamante + Protección IV | 1,9 | 5,3 | 9,1 |

### Ataques nuevos de los jefes vanilla (Rev/Muerte)
Como en Calamity, que rehace los jefes en Revengeance, cada jefe vanilla gana ataques nuevos que
rota con el original. En Muerte los usa más seguido. No aparecen títulos en pantalla: cada ataque se anuncia con
su sonido.

| Jefe | Ataque | Qué hace |
|---|---|---|
| Wither | Ráfaga de cráneos | Cada 8 s (5 s en Muerte) dispara un abanico de 5 cráneos (7 en Muerte). Por debajo de la mitad de vida, además invoca esqueletos wither |
| Dragón del End | Lluvia de llamas | Cada 12 s (8 s en Muerte) caen 4 llamas (6 en Muerte) alrededor del jugador y dejan nubes de aliento de dragón |
| Guardián Anciano | Llamado del monumento | Cada 15 s (10 s en Muerte) invoca guardianes (hasta 6) y renueva la Fatiga Minera |
| Wither | Embestida sombría | Se lanza en línea recta contra ti; si te alcanza hace 7 de daño y aplica Marchitamiento |
| Wither | Calaveras rastreadoras | Dispara 3 calaveras (4 en Muerte) en abanico que te siguen girando de a poco, como en órbita. Si corrés siempre hacia el mismo lado te alcanzan; un quiebre brusco cuando están cerca les hace perder el rastro y siguen derecho |
| Wither | Calavera del Juicio (rara) | Cada tanto (enfriamiento de 45 s, 30 s en Muerte) carga 2 s juntando almas y dispara una calavera azul gigante y rápida que te persigue. Explota con mucho radio sin romper bloques, aplica Marchitamiento III y deja una nube de Descomposición |
| Wither | Calavera Final (una vez) | Al bajar del 15 % de vida (después de cargar al aparecer: mientras carga no ataca) deja todo y carga 4 s juntando un torbellino de almas, con su grito de aparición. Después dispara una calavera el doble de grande que la del Juicio, más lenta pero que te sigue 6 s: 16 de daño, una explosión enorme (sin romper bloques), Marchitamiento III y una nube de Descomposición de 7 bloques. Hay que alejarse mientras carga y esquivarla con un quiebre cuando está cerca |
| Dragón del End | Ráfaga de fuego | Escupe 5 llamas en abanico directo hacia ti |
| Dragón del End | Tornados de aliento | Como los tornados de Yharon: aparecen 2 (3 en Muerte) embudos animados de aliento de dragón que giran por capas y te persiguen durante 8 s. Cada uno sale de un tamaño al azar: chico, normal, grande o **gigante** (~30 bloques de alto, más seguido en Muerte); los grandes atraen desde más lejos, van más lento y queman un poco más. Te atraen desde unos 9 bloques, cada vez más fuerte al acercarte; adentro te levantan y te queman. Con el pack privado, su textura es el remolino del Flarenado de Yharon en violeta |
| Dragón del End | Embestida en cadena | Se frena, te apunta y se lanza en línea recta (10 de daño y gran empuje); repite 2 veces (3 en Muerte) |
| Dragón del End | Asedio del Vacío | Aparecen 2 shulkers (3 en Muerte, hasta 4 vivos) en el suelo a tu alrededor, que se van solos a los 40 s y no sueltan caparazones. A la vez suelta un anillo de 6 balas del vacío (8 en Muerte) que se abren y después te persiguen girando de a poco. Cada bala hace 4 de daño y te hace levitar 3–4 s (en el End, la caída mata). Se destruyen de un golpe o una flecha |
| Guardián Anciano | Torbellino | Te arrastra hacia él desde hasta 20 bloques y te ralentiza |
| Guardián Anciano | Rayo del Anciano | Te apunta 2 s con una mira de chispas que te sigue; medio segundo antes de disparar se fija (la mira se vuelve azul) y suelta un rayo recto de hasta 32 bloques que atraviesa el agua pero no los bloques: 8 de daño (10 en Muerte). En Muerte son 3 rayos en abanico. Hay que moverse de costado en cuanto la mira se pone azul |
| Guardián Anciano | Marea curativa | Por debajo del 70 % de vida, cada 30 s (22 s en Muerte) se rodea de burbujas y corazones durante 3 s y recupera el 15 % de su vida. Si en ese tiempo le sacás un 6 % de su vida, se corta |
| Warden | Pulso sísmico | Cada 12 s (8 s en Muerte) lanza una onda que empuja, ciega y ralentiza. No hace daño, porque el Warden ya es letal |
| Warden | Brotes de sculk | Marca con partículas el suelo bajo tus pies y 3 puntos cercanos; 1,5 s después estallan (10 de daño) |

### Pulmones Congelados (agua helada)
Como en Calamity: con la cabeza bajo el agua en un bioma nevado (océanos y ríos helados, llanuras nevadas, taigas frías,
arboledas…), el aire se gasta **4,5 veces más rápido** (unos 3 s en vez de 15). No pasa con Respiración Acuática o Poder
del Conducto, ni con la Concha de Neptuno o el Equipo de Buceo Abisal puestos. Valores en `FROZEN_LUNGS`
(`config/world.js`).

## Rabia y Adrenalina
Se liberan con **doble agachado** (Calamity usa teclas; Bedrock solo expone saltar y agacharse).
Al llenarse y al liberarse suena un aviso; no aparecen títulos en pantalla.
El panel de información se coloca abajo a la izquierda. Cada jugador puede elegir con `/cal:hud`:

- `imagenes` (por defecto): las barras, arriba a la derecha. Debajo, en filas como la lista de efectos vanilla, las
  pociones propias con su tiempo.
- `texto`: nombres y números en el panel.

También puedes cambiar el modo desde los Ajustes.

| | Cómo funciona |
|---|---|
| Rabia: carga | por cercanía a los enemigos: al máximo a 6 bloques, nada a 30 (en Calamity, 10 y 50 casillas); se llena en 45 s con un enemigo y en 15 s con un jefe |
| Rabia: se pierde | tras 10 s sin combate, en 30 s |
| Rabia: efecto | +35 % de daño con todas las armas, 9 s (+1 s por potenciador) |
| Adrenalina: carga | solo con un jefe vivo, en 30 s; sin jefe se vacía en 2 s |
| Adrenalina llena | 50 % de reducción de daño (+5 % por potenciador) |
| Golpe recibido | la carga se pausa 1 s y pierde al menos el 25 % (todo, si estaba llena) |
| Adrenalina: efecto | +150 % de daño (+20 % por potenciador), 5 s |

El cuerpo a cuerpo puro recibe el beneficio entero, porque en Minecraft es el combate base (Calamity lo reduce a la
mitad para el "true melee").

## Daño a la defensa
Cuando un enemigo te golpea, **1/3 del daño que absorbió tu armadura**
se descuenta temporalmente de tu armadura.
- Se recupera de forma lineal: 1 s por golpe, acumulable hasta un máximo de 15 s.
- Con un jefe vivo hay un mínimo por golpe: 16 % de tu armadura en Revengeance y 20 % en Muerte.
- Con un jefe vivo, cada golpe enemigo gasta solo 1 de durabilidad por pieza.
- Usa la fórmula real de armadura de Bedrock y aparece en la HUD como un escudo con el número perdido.
- Vale para toda la armadura: la vanilla y la de Calamidad.

**Dureza de las armaduras de Calamidad.** La dureza resta en los golpes grandes (la netherita vanilla tiene 3 por pieza).
Bedrock no se la da a las armaduras de los addons y además cuenta la armadura solo hasta 20 puntos; Calamidad lo corrige
por script en todos los modos: las armaduras que pasan la netherita (Fundida, Estatigel, Molusco y Paladio) tienen
**3 de dureza por pieza**, y lo que pasa de 20 puntos también cuenta. Contra un golpe de 16 en Difícil, la de Paladio
deja pasar 5, la de netherita 7,4 y la de diamante 8,6.

Ejemplo con armadura completa de diamante contra un zombi en Revengeance: el primer golpe hace 1,3 HP,
y tras cuatro golpes seguidos hace 1,9 HP.

## Mejoras permanentes (una vez por jugador)
**Frutas de vida**: +2 corazones cada una. En Calamity cada fruta da +25 de vida; en Bedrock lo
mínimo es +2 corazones, y como vanilla no tiene cristales de vida, las frutas son toda la progresión.

| Fruta | Tier en Calamity | Receta (manzana dorada en el centro) |
|---|---|---|
| <img src="https://raw.githubusercontent.com/CalamityTeam/CalamityModPublic/1a8cebd27ec5615316b78f71973446b5528d2b78/Items/PermanentBoosters/SanguineTangerine.png" height="24"> Mandarina Sanguínea | post-jefes mecánicos | 4 lágrimas de ghast, 4 verrugas del Nether |
| <img src="https://raw.githubusercontent.com/CalamityTeam/CalamityModPublic/1a8cebd27ec5615316b78f71973446b5528d2b78/Items/PermanentBoosters/MiracleFruit.png" height="24"> Fruta Milagrosa | post-Plantera | 4 diamantes, 4 bayas luminosas |
| <img src="https://raw.githubusercontent.com/CalamityTeam/CalamityModPublic/1a8cebd27ec5615316b78f71973446b5528d2b78/Items/PermanentBoosters/TaintedCloudberry.png" height="24"> Mora Nubosa Corrompida | post-Providence | 4 fragmentos de eco, 4 de amatista |
| <img src="https://raw.githubusercontent.com/CalamityTeam/CalamityModPublic/1a8cebd27ec5615316b78f71973446b5528d2b78/Items/PermanentBoosters/SacredStrawberry.png" height="24"> Fresa Sagrada | post-Yharon | estrella del Nether en el centro y la manzana abajo, 3 alientos de dragón, 4 caparazones de shulker |

**Corazón Demoníaco** (Muro de Carne, en su bolsa): una **casilla de accesorio más**, la cuarta de la fila de arriba
del inventario (en Terraria, la ranura de Experto).

**Potenciadores**: solo caen en Revengeance o Muerte, una vez por jugador. Los de los jefes con bolsa
del tesoro vienen en ella; el del Devastador cae al lado de cada jugador cercano.

| Potenciador | Efecto | Jefe vanilla | En Calamity |
|---|---|---|---|
| <img src="https://raw.githubusercontent.com/CalamityTeam/CalamityModPublic/1a8cebd27ec5615316b78f71973446b5528d2b78/Items/PermanentBoosters/MushroomPlasmaRoot.png" height="24"> Raíz de Plasma Fúngica | Rabia +1 s | **Crabulon** | Crabulon |
| <img src="https://raw.githubusercontent.com/CalamityTeam/CalamityModPublic/1a8cebd27ec5615316b78f71973446b5528d2b78/Items/PermanentBoosters/InfernalBlood.png" height="24"> Sangre Infernal | Rabia +1 s | Devastador | Ravager |
| <img src="https://raw.githubusercontent.com/CalamityTeam/CalamityModPublic/1a8cebd27ec5615316b78f71973446b5528d2b78/Items/PermanentBoosters/RedLightningContainer.png" height="24"> Contenedor de Rayo Rojo | Rabia +1 s | Dragón del End | Dragonfolly |
| <img src="https://raw.githubusercontent.com/CalamityTeam/CalamityModPublic/1a8cebd27ec5615316b78f71973446b5528d2b78/Items/PermanentBoosters/ElectrolyteGelPack.png" height="24"> Paquete de Gel Electrolítico | Adrenalina +20 % / +5 % | **Slime God** | Slime God |
| <img src="https://raw.githubusercontent.com/CalamityTeam/CalamityModPublic/1a8cebd27ec5615316b78f71973446b5528d2b78/Items/PermanentBoosters/StarlightFuelCell.png" height="24"> Celda de Combustible Estelar | Adrenalina +20 % / +5 % | Wither | Astrum Aureus |
| <img src="https://raw.githubusercontent.com/CalamityTeam/CalamityModPublic/1a8cebd27ec5615316b78f71973446b5528d2b78/Items/PermanentBoosters/Ectoheart.png" height="24"> Ectocorazón | Adrenalina +20 % / +5 % | Warden | Polterghast: azul petróleo, almas cian, costillas pálidas y sus tentáculos turquesa |
