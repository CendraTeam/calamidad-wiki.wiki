# Mar Sulfúrico

El *Sulphurous Sea* de Calamity: un mar de arena sulfúrica y agua verdosa que envenena, donde se invoca al
**Aquatic Scourge**. Reemplaza cerca de un 60 % de los océanos tibios y templados y de sus playas (con el mismo ruido: la mancha que toma el mar toma su
orilla, así también en la costa es grande), en zonas **muy grandes**
(como en Calamity, donde es un mar entero al costado del mundo), sin experimentos. Solo aparece en chunks nuevos; se puede buscar con `/locate biome cal:sulphurous_sea`.

En los chunks del bioma, el pasto y la tierra de la superficie también se vuelven Arena Sulfúrica, así la orilla entra
unos bloques tierra adentro en vez de quedar en la franja de la playa vanilla.

Tiene el agua verde amarillenta y turbia, el cielo amarillento y una bruma sulfúrica.

Debajo, cada tanto, baja una fosa: el [Abismo](Abismo).

## Bloques
Los bloques de arena y piedra vanilla con los colores de Calamity (`Tiles/Abyss`).

| Bloque | De Calamity | En Minecraft |
|---|---|---|
| **Arena Sulfúrica** | SulphurousSand | La arena vanilla en marrón dorado: la orilla y el fondo del mar. Cae como la vanilla (los bloques de los addons no tienen gravedad: la hace un script) |
| **Arenisca Sulfúrica** | SulphurousSandstone | La arenisca vanilla marrón grisácea, bajo la arena |
| **Pizarra Sulfúrica** | SulphurousShale | Violeta, sobre la toba vanilla: el fondo hondo del mar y la roca de debajo (casi toda, con algo de arenisca) |
| **Tronco y Hojas de Madera Ácida** | AcidWoodTree | Las palmeras violetas de la orilla, sobre el tronco y las hojas de la jungla vanilla. El tronco da 4 tablones de jungla |

## Agua sulfúrica
Como en Calamity, el agua del Mar Sulfúrico envenena. **En el agua** (también nadando en la superficie: en
Calamity cuenta la cabeza bajo el agua, pero en Minecraft se nada con la cabeza afuera), un medidor se llena en
**12 segundos** (se ve en la HUD: *Agua sulfúrica*; a la mitad suena un siseo). Al llenarse te quita **un cuarto de
la vida máxima** y vuelve a empezar. Fuera del agua se vacía en 2,5 segundos. En el [Abismo](Abismo), debajo, se
llena a un tercio de la velocidad (ahí está la presión).

Lo que lo frena (cada uno a la mitad, y se suman):
- la **Poción de Piel Sulfúrica** (Sulphurskin de Calamity, 4 minutos): en el soporte para pociones, Poción Rara +
  Arena Sulfúrica. La HUD muestra cuánto le queda;
- la **Espina Corrosiva** (accesorio del Aquatic Scourge);
- el **Equipo de Buceo Abisal** (accesorio: además respiras, nadas rápido y ves bajo el agua);
- la **Armadura Sulfúrica** completa ([Armaduras](Armaduras-y-monturas#armadura-sulfúrica-calamity)).

## Enemigos
Solo aparecen en el Mar Sulfúrico. Con el pack privado toman la paleta de su sprite de Calamity.

| Enemigo | De Calamity | Qué hace | Botín |
|---|---|---|---|
| **Gnasher** | Gnasher (50 de vida, defensa 30) | La tortuga vanilla en marrón sulfúrico con una cresta de púas de hueso. Camina por la orilla y corre hacia ti | hueso, escama de tortuga (30 %) |
| **Trasher** | Trasher (200 de vida) | El salmón vanilla, enorme, como un pez cocodrilo: hocico con dientes, ojos verdes y cresta de púas. Nada, y si estás en el agua cerca **te embiste** cada 3 s. Su mordida da **Irradiado** 3 s. Fuera del agua se ahoga | salmón crudo, hueso |
| **Erizo Acuático** | Aquatic Urchin | Bola de púas violeta (modelo propio) que **rueda** por el fondo del mar. Su golpe da **Irradiado** 2 s | fragmentos de prismarina |

**Irradiado** es un daño en el tiempo nuevo (el *Irradiated* de Calamity): 0,17 de vida por segundo, en verde en la
HUD.

## Lluvia Ácida
El evento del Mar Sulfúrico (*Acid Rain* de Calamity, `Events/AcidRainEvent.cs`). Mientras dura, llueve y aparecen
sus enemigos alrededor de quienes estén en el mar (hasta 6 por jugador, en tierra, flotando, bajo el agua o en el
fondo). La HUD muestra el progreso (*Lluvia Ácida 12/25*).

- **Requisito:** como en Calamity, haber vencido al **Ojo de Cthulhu**.
- **Cómo empieza:**
  - Obligada la **primera vez** que alguien entra al Mar Sulfúrico después de eso.
  - Sola: cuando **empieza a llover** con alguien en el mar, 1 de 3 hasta completarla por primera vez y después 1 de 30.
  - Con la **Lágrima Cáustica** (3 Escamas Sulfúricas y un frasco): fuerza la lluvia y empieza el evento.
- **Cómo termina:** se gana al matar **25 enemigos del evento** (más con varios jugadores: × ln(jugadores + e − 1),
  como en Calamity). Se pierde si deja de llover o nadie está en el mar durante 2 minutos.

| Enemigo | De Calamity | Qué hace |
|---|---|---|
| **Sapo Nuclear** | NuclearToad | La rana vanilla en marrón con bultos radiactivos verdes que brillan. En tierra o flotando; si te acercas **explota** en baba ácida: 5 de daño e Irradiado 3 s a su alrededor |
| **Anguila Ácida** | AcidEel | Anguila segmentada que ondula al nadar y muerde (modelo propio) |
| **Radiador** | Radiator | Montículo del fondo con musgo radiactivo y una antena que brilla. Su **aura irradia** a quien esté a menos de 6 bloques |

Los tres sueltan **Escamas Sulfúricas** (1 de 2, de 1 a 3), con las que se hace la Lágrima Cáustica.

### Nivel 2
Tras vencer al **Aquatic Scourge**, a los de siempre se suman cuatro enemigos y hacen falta **40 bajas** en vez de 25.

| Enemigo | De Calamity | Qué hace |
|---|---|---|
| **Cangrejo Flak** | FlakCrab | Su **coraza** casi no recibe daño hasta que 4 golpes la rompen. Te tira ácido en arco y al morir deja una nube tóxica |
| **Skyfin** | Skyfin | Vuela sobre el mar y te **embiste**; su golpe irradia 2 s |
| **Trilobites** | Trilobite | Nada hacia ti, y al recibir un golpe **dispara una púa** contra quien le pegó; su golpe irradia 2 s |
| **Ortocera** | Orthocera | Te escupe chorros de ácido desde el agua |

Además de las escamas sueltan **Fósil Corroído**, con el que se hace el **Cañón Tóxico Flak** (3 Fósiles, 3 de hierro y una
Escama): clic derecho, tres metrallas de 9 de daño en abanico.

## Aquatic Scourge
<img src="https://raw.githubusercontent.com/CalamityTeam/CalamityModPublic/1a8cebd27ec5615316b78f71973446b5528d2b78/NPCs/AquaticScourge/AquaticScourgeHead_Head_Boss.png" width="48" height="48"> <img src="https://raw.githubusercontent.com/wiki/rodrigodeff/calamidad-wiki/images/render_aquatic_scourge.png" height="160">

El **Marisco** solo lo atrae en el Mar Sulfúrico. Si su objetivo sale del Mar Sulfúrico y no está en el agua, se
enfurece. Ver [Jefes](Jefes#aquatic-scourge).

## Pendiente
El Sulphurous Skater, el nivel 3 de la Lluvia Ácida con el Old Duke y más enemigos del mar (Toxicatfish, Sulflounder,
Anthozoan Crab) están en el ROADMAP.
