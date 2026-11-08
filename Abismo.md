# Abismo

El *Abyss* de Calamity: una fosa honda y oscura bajo el [Mar Sulfúrico](Mar-Sulfurico), cada vez con más
presión. Tiene cuatro capas, cada una más oscura y con más presión.

## Dónde está
**Debajo del Mar Sulfúrico**: se entra por una **grieta** larga y angosta en el fondo del mar (unos 56 bloques de largo,
de bordes dentados) que baja a tramos amplios, con cornisas y **grietas laterales inundadas**.
Los tramos principales usan piezas de hasta 63 bloques de ancho; sus salidas laterales
llevan a cámaras irregulares de varias decenas de bloques, bajo y junto al Mar Sulfúrico.
El recorrido vertical mantiene unos **84 bloques** desde el fondo del mar hasta la cámara
con el Cofre Antiguo. En Calamity hay una sola por mundo;
aquí, una por zona de mar. Se encuentran con `/locate structure cal:abyss`.

**Se generan con el mundo** (estructuras jigsaw, una cada 14 × 14 chunks donde cae Mar Sulfúrico, encadenadas de arriba
abajo: la boca, dos tramos y la cámara, con ramales laterales desde los tramos). En los mundos creados antes de que existieran, los chunks que ya estaban
generados reciben del script las fosas de antes (31 bloques de ancho y 45 de hondo) mientras andas por el Mar
Sulfúrico, fuera de tu vista (a más de 30 bloques), en dos pedazos para que no se note el tirón; si cerca ya hay una,
no pone otra. Sus cavidades interiores también se ensanchan, conservando el tamaño de las piezas antiguas para compatibilidad.

Al entrar ves *Abismo — Capa 1*: la zona se reconoce por sus bloques alrededor.

## Bloques
| Bloque | De Calamity | En Minecraft |
|---|---|---|
| **Grava Abisal** | AbyssGravel | La grava vanilla en azul casi negro: las paredes y el fondo. Pide **poder de pico 65** (como en Calamity: el Pico Mortífero o el de diamante) |
| **Musgo Pastoso** | PlantyMush | El bloque de musgo vanilla en verde oliva: las cornisas y el fondo |
| **Pizarra Sulfúrica** | SulphurousShale | La del Mar Sulfúrico, en vetas en las paredes |

## Oscuridad y presión
- **Oscuridad:** una niebla azul casi negra, muy cerca bajo el agua (en Calamity, cada capa es más oscura).
- **Presión:** con la cabeza bajo el agua en el Abismo, un medidor se llena en **16 segundos** (se ve en la HUD:
  *Presión*; pasada la mitad, se te escapan burbujas oscuras). Al llenarse te quita **4 de vida** y vuelve a empezar; fuera del agua se vacía en 3 segundos. Lo frenan
  a la mitad (y se suman) el **Amuleto de las Profundidades** y el **Equipo de Buceo Abisal**. En Calamity el aire baja
  más rápido cuanto más hondo.

## Enemigos
Solo aparecen en la fosa, en el agua, cerca de ti (hasta 6). Con el pack privado toman la paleta de su sprite.

| Enemigo | De Calamity | Base | Qué hace | Botín |
|---|---|---|---|---|
| **Medusa Caja** | Box Jellyfish (100 de vida) | propio: una campana casi cúbica gris azulada con ocho tentáculos enrulados, que late | Te persigue despacio; su toque **electrifica** 2 s | tinta brillante, cristales de prismarina |
| **Medusa Bala de Cañón** | Cannonball Jellyfish (400) | propio: una campana redonda verde que brilla, el cuerpo en franjas azules y tentáculos cortos | Tranquila hasta que la golpeas; entonces te persigue y **estalla** al llegar (7) | pólvora |
| **Pececito Tóxico** | Toxic Minnow (300) | salmón verde con una aleta que brilla | Tranquilo hasta que lo golpeas; **envenena** | pez globo, Escamas Sulfúricas |
| **Morena** | Moray Eel (360) | propio: el cuerpo de la Anguila Ácida, verde oscuro y grande | **Acecha** y muerde fuerte a quien se acerca (a 10 bloques) | bacalao, Escamas Sulfúricas |
| **Cangrejo Losa** | Slab Crab (300) | propio: un caparazón chato de piedra con patas y pinzas | Parece una losa del fondo hasta que te acercas (6 bloques) | Grava Abisal, fragmentos de prismarina |

## Cofres Antiguos
En una de las cornisas de cada fosa hay un **Cofre Antiguo** (un cofre trampa sobre el Musgo Pastoso). Como en Calamity, **están sellados hasta que el mundo
vence a [Esqueletron](Jefes#esqueletron)** (no se abren ni se rompen). Traen:

- **Uno de los ítems del Abismo** (en Calamity son 11; aquí 6):
  - **Lágrima Torrencial** (*Torrential Tear*): con clic derecho, llama a la lluvia o la corta (10 min).
  - **Amuleto de las Profundidades** (*Depth Charm*, accesorio): la presión, a la mitad, y regeneras en el agua del
    Abismo.
  - **Botas de Hierro** (*Iron Boots*, accesorio): en el agua te hundís rápido (salvo nadando hacia arriba).
  - **Concha de Neptuno** (*Neptune's Shell*, de Terraria; accesorio): en el agua respirás y nadás libre.
  - **Orbe Extraño** (*Strange Orb*): en Calamity, una mascota de luz; aquí, un accesorio que te deja ver bajo el
    agua (Visión Nocturna).
  - **Anuro Negro** (*Black Anurian*): con clic derecho, 2 burbujas y un plancton que persigue al monstruo más cerca de
    la mira (3 de daño cada uno).
- **Pociones**: Respiración Acuática o Teletransporte; Espinas, Piel de Hierro o Velocidad; Curación.
- **Pepinos de mar** (las antorchas de alga de Calamity) y **lingotes de oro**.

## Pendiente
Las capas 2–4 (más hondas y oscuras, con sus enemigos, el Lumenyl y los jefes del Abismo), los otros 5 ítems de los
cofres y la presión por capa están en el ROADMAP.

## Alcance del cambio de terreno

Las nuevas conexiones y cámaras se aplican a estructuras que se generen con esta versión;
no amplían las fosas ya colocadas. La ruta jigsaw dispone de más espacio lateral, pero una
rama puede no colocarse si el terreno, los límites o una colisión impiden su unión.
La continuidad final y la integración con el fondo marino requieren prueba en mundo.

## Las capas
Bedrock termina en -64, así que las capas son más bajas que en Calamity. Solo existen en la grieta generada con el mundo.

| Capa | Dónde | Paredes | Presión | Enemigos propios |
|---|---|---|---|---|
| **1. Las Profundidades Sulfúricas** | la boca y el primer tramo | Grava Abisal y Musgo Pastoso | normal | los de siempre |
| **2. Las Aguas Turbias** | el segundo tramo | Grava Abisal y Tenebris, que brilla, con **Cristales de Lumenilo** | ×1,4 | Pez Víbora y Pez Láser |
| **3. Los Respiraderos Termales** | el tercer tramo | Manto de Fuego y Fundido, magma con burbujas | ×2 | Pez Diablo y Pez Láser |
| **4. El Vacío** | la cámara del fondo | Piedra del Vacío, con Oscuridad | ×3 | Pez Diablo, Pez Láser y **Tiburón Segador** |

- **Pez Láser:** dispara desde lejos.
- **Tiburón Segador:** un minijefe de 450 de vida, solo uno por vez: ruge y te embiste.
- **Cofres:** la cámara del fondo trae, además de lo de siempre, Lumenilo, Celdas Abisales y diamantes.
- **Materiales:** el Lumenilo sale de los cristales; las Celdas, de los enemigos de abajo; los Dientes, del Tiburón.
- **Amuleto Abisal:** la presión sube mucho más lento. **Colmillo Segador:** espada de 25.
