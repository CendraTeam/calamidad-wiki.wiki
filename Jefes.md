# Jefes

En el orden de progresión de Calamity: Rey Slime, Desert Scourge, Almeja Gigante, Ojo de Cthulhu, Crabulon, Cerebro de
Cthulhu, los Perforadores, la Abeja Reina, Esqueletron, el Slime God, el **Muro de Carne** (el puente al modo difícil) y
después Cryogen, Aquatic Scourge y Brimstone Elemental. El orden completo, con los jefes
vanilla, está en [Progresión](PROGRESION).


**Tamaños:** grandes, como en Terraria: la Abeja Reina (unos 3 bloques) de referencia, el Rey Slime de unos 6, el Ojo de
4, el Cerebro de 5,4, Esqueletron de casi 4 (con manos de dos tercios de la cabeza), los Paladines del Slime God de 7,
Crabulon de 5 de ancho y los gusanos más gruesos (los de los Perforadores, ×3,3).

**Retirada:** un jefe se va sin dejar botín si caen todos los que peleaban (los que lo invocaron, le pegaron o recibieron
sus golpes), salvo que quede alguien más a menos de 32 bloques. También se va tras 30 s sin nadie cerca, o al volver a
cargarse si estuvo más de 30 s descargado.

## Rey Slime
<img src="https://raw.githubusercontent.com/wiki/rodrigodeff/calamidad-wiki/images/render_king_slime.png" height="160">

El primer jefe (King Slime de Terraria), con la IA que le da Calamity (`NPCs/VanillaNPCAIOverrides/Bosses/KingSlimeAI.cs`).

**Modelo:** el **slime vanilla**, con sus dos capas (el cubo de adentro con ojos y boca, y la capa traslúcida de
afuera), en el azul de Terraria, con la **corona de Terraria** encima: dorada, con una aguja al centro, puntas en las
esquinas, un rubí grande al frente, esmeraldas y zafiros que brillan. Se aplasta al caer y se estira al saltar.

- **Invocación:** usa la **Corona de Slime** en el Overworld (5 lingotes de oro y 4 bolas de slime; en Terraria,
  gel y una corona de oro). Cae del cielo cerca de ti.
- **Saltos:** en el suelo espera y salta hacia ti en ciclos de 3: uno normal, uno rápido y uno alto. Cuanta menos
  vida, menos espera, y por debajo del 75 % salta más lejos. **Solo hace daño en el aire.** En el aire te sigue.
  En Muerte, con menos del 20 % de vida, solo saltos rápidos.
- **Teletransporte:** si no te alcanza (estás muy arriba o abajo, o lejos), un contador sube más rápido. Al
  llenarse, se encoge, aparece junto a ti y vuelve a crecer.
- **Tamaño:** se achica a medida que pierde vida, de unos 6 bloques a la mitad.
- **Slimes:** cada 3 % de vida perdida suelta 1 o 2 slimes vanilla (1 en Muerte), medianos con menos de la mitad
  de vida. Como mucho 6 a la vez (8 en Rev, 10 en Muerte).
- **Joya Rubí:** con menos del 50 % de vida (75 % en Rev/Muerte) se desprende de la corona. Flota sobre ti, gira y
  te dispara un **Rayo Rubí** cada 1,5 segundos (cada 0,9 s en Muerte). Mientras vive, el Rey Slime se teletransporta más
  lento y salta menos lejos. Tiene 30 de vida.
- **Vida:** 600 (750 en Rev/Muerte): el primero de la progresión, menos que el Desert Scourge.
- **Botín:** su **Bolsa del Tesoro**: bolas y bloques de slime, lingotes de oro y esmeraldas.
- **Pack privado:** el slime y la corona toman la paleta de los sprites de Terraria (NPC_50 y Extra_39); la joya, la
  de Calamity. La corona y la bolsa usan sus sprites de Terraria.

## Desert Scourge
<img src="https://raw.githubusercontent.com/CalamityTeam/CalamityModPublic/1a8cebd27ec5615316b78f71973446b5528d2b78/NPCs/DesertScourge/DesertScourgeHead_Head_Boss.png" width="48" height="48"> <img src="https://raw.githubusercontent.com/wiki/rodrigodeff/calamidad-wiki/images/render_desert_scourge.png" height="160">

El segundo jefe de Calamity: un gusano gigante del desierto, con modelo propio (cabeza con
mandíbulas, segmentos con púas y cola). Su IA sigue `NPCs/DesertScourge/DesertScourgeHead.cs`.

- **Invocación:** usa el **Medallón del Desierto** en el desierto. Se craftea con 4 Mandíbulas de
  Hormiga León (las sueltan los Stormlions), 4 de arenisca y un lingote de oro.
- **Cuerpo:** tiene cabeza, 10/12/14 segmentos (Normal/Rev/Muerte) y cola. **Atraviesa el suelo**, y
  golpear cualquier segmento le quita vida a la cabeza, que es la que tiene la barra de jefe.
- **Persecución:** te sigue girando suavemente y acelera a medida que pierde vida. Al alcanzarte,
  mantiene una pasada de 1,2 s antes de volver a perseguir, para dejar espacio al esquive.
- **Daño por contacto:** tocar la cabeza hace 6 de daño y cualquier segmento 3, con empuje. Mientras
  los segmentos tienen las púas puestas, su zona de daño es más ancha: rozar los costados también
  duele. Los Desert Nuisances hacen 4 con la cabeza y 2 con el cuerpo.
- **Embestida:** cada 10 s **se entierra** 30 bloques debajo de ti y **embiste hacia arriba**. Al pasar
  por encima escupe un **abanico de 18/21/24 bolas de arena** que llueven sobre la zona si sigues cerca.
  Fija el destino al iniciar el ascenso: esquivarlo no desplaza continuamente su objetivo. Después
  desciende y sigue avanzando durante la recuperación, aunque hayas ganado altura o cambiado de lado.
- **Tormenta de arena:** por debajo de la mitad de vida, cada 15 s cae una lluvia de 14 bolas de arena
  en un radio de 7 bloques a tu alrededor.
- **Erupción de espinas:** cada 16 s (13 en Rev, 10 en Muerte) los segmentos traquetean y disparan sus
  púas a los costados (4 de daño cada una). En Normal dispara uno de cada dos segmentos y en Muerte
  también suelta una hacia arriba. Las púas desaparecen del cuerpo y vuelven a crecer a los 5 s.
- **Emboscada (enfurecido):** por debajo del 50 % de vida (60 % en Rev, 80 % en Muerte), una de cada
  dos embestidas se cambia por una emboscada. Ruge, la cámara tiembla y se zambulle **rompiendo el
  suelo**. Después acecha bajo tus pies (3 s; 2,5 en Rev y 2 en Muerte) y, justo antes de salir, el suelo
  tiembla y suelta polvo. Entonces emerge de golpe a tu lado abriendo un cráter: 9 de daño y te lanza
  por el aire. Solo rompe terreno natural (arena, arenisca, tierra, grava, piedra, terracota, plantas),
  nunca menas, madera ni construcciones, y no rompe nada si la regla `mobGriefing` está desactivada.
- **Desert Nuisances:** al bajar de la mitad de vida invoca 2 gusanos chicos que persiguen y,
  al acercarse, mantienen una pasada de 0,9 s antes de volver a buscarte.
- **Modelo:** sigue al sprite. Tiene una cabeza que se afina hasta un pico de hueso, con dos pares de ojos de topo (rendijas oscuras bajo un párpado, como en el sprite), con cresta y mandíbulas largas de hueso
  curvadas hacia adentro. Los segmentos son anillos de quitina con púas curvas a los costados, y la
  cola termina en un aguijón con el vientre rojizo.
- **Animaciones:**
  - las mandíbulas mastican y se abren de par en par al excavar y embestir;
  - las púas de cada segmento se mueven desfasadas;
  - el aguijón de la cola se agita.
- **Vida:** 900 (1125 en Rev/Muerte), escalada por jugadores como todos los jefes. Los Desert
  Nuisances tienen 80.
- **Botín:** cada jugador que le hizo daño recibe su **Bolsa del Tesoro del Desert Scourge**. Trae el
  **Escarbadesiertos**, la **Cresta Oceánica** (accesorio), **8 Fragmentos de Perla** (en el soporte para pociones, con una Poción Rara,
  dan Pociones de Retorno), arenisca, conchas de nautilo y prismarina.
- **Música:** su tema original con el pack privado.

## Almeja Gigante
<img src="https://raw.githubusercontent.com/CalamityTeam/CalamityModPublic/1a8cebd27ec5615316b78f71973446b5528d2b78/NPCs/SunkenSea/GiantClam_Head_Boss.png" width="48" height="48">

El jefe del Mar Hundido de Calamity (Giant Clam, `NPCs/SunkenSea/GiantClam.cs`), justo después del Desert Scourge.
Vive en las **Madrigueras del [Mar Hundido](Mar-Hundido)** y en el fondo de los **océanos tibios y tibios
templados**.

**Modelo:** el **shulker vanilla** como una concha de almeja ancha y chata, en el gris verdoso con musgo del sprite de
Calamity: costillas en la tapa, el labio ondulado azul que brilla y, adentro, la carne azul con vetas cian y una
perla. La tapa se abre como una bisagra.

- **Aparición:** no se invoca. Después de vencer al **Desert Scourge**, aparece sola, **dormida y cerrada**, en el
  fondo del mar cerca de quien nade en esos océanos (una por zona). Si nadie anda cerca, se va.
- **Despertarla:** dormida no recibe daño y es **sólida** como una roca: te puedes parar encima. Con **5 golpes** se despierta y aparece la barra de jefe.
- **Abierta:** después de cada ataque se queda abierta y vulnerable unos 4 segundos.
- **Esconderse:** se cierra y no recibe daño durante 1,5 s. Al abrirse suelta **3 Almejas** que saltan hacia ti y
  muerden (30 de vida; cada cuarto salto es más largo).
- **Pisotón:** se desvanece, aparece 12 bloques sobre ti, vuelve a verse y **cae encima** (7 de daño, 10 en modo
  difícil). Mientras se desvanece y flota no recibe daño.
- **Modo difícil:** si el mundo ya venció a un jefe de modo difícil (como las raids), tiene 2000 de vida, el pisotón
  es más rápido y cada 3 s dispara **Perlas**: una ráfaga (una hacia ti y 8 en anillo) o una fila de 11 que cae
  sobre ti.
- **Vida:** 950 (1188 en Rev/Muerte), entre el Desert Scourge y Crabulon.
- **Botín:** lo suelta al morir, sin bolsa (en Calamity es un jefe menor): 30–40 de **Piedra Naval**, perlas (Blanca 1 de 2, Negra 1 de 4, Rosa 1 de 10),
  fragmentos y cristales de prismarina,
  Fragmentos de Perla (1 de 2), concha de nautilo (1 de 4), corazón del mar (1 de 10) y, 1 de 3 cada uno, la
  **Perla Gigante** y el **Colgante de Amidias** ([Accesorios](Armas-y-accesorios#accesorios)). En lugar de las
  perlas de Terraria van las cosas del mar vanilla. En **modo difícil**, además 25–30 **Cáscaras de Molusco** y sus
  armas (Triturador de Almejas, Rifle Clamor, Poseidón y Báculo de Mariscos: cada una 1 de 4, al menos una).
- **Pack privado:** la concha toma la paleta de su sprite de Calamity, y los accesorios, sus sprites.

## Ojo de Cthulhu
<img src="https://raw.githubusercontent.com/wiki/rodrigodeff/calamidad-wiki/images/render_eye_of_cthulhu.png" height="160">

El segundo jefe de Terraria (*Eye of Cthulhu*), con la IA que le da Calamity
(`NPCs/VanillaNPCAIOverrides/Bosses/EyeOfCthulhuAI.cs`). Es de noche: al amanecer se va volando.

**Modelo propio al estilo Minecraft:** un ojo cúbico blanco con venas rojas que brillan en la oscuridad, el iris azul
de Terraria con la pupila oscura al frente y venas rojas que cuelgan atrás como tentáculos y se mueven. Te mira
siempre. En la fase 2 se le cae el iris y aparece una boca con dientes.

- **Invocación:** usa el **Ojo de Aspecto Sospechoso** de noche en el Overworld (6 **Lentes**, que sueltan los
  **Ojos Demoníacos** de la noche, 1 de 3, como en Terraria). Llega desde lejos, alto y a un costado.
- **Aparición natural:** como en Terraria, al caer la noche, si nadie lo venció y alguien tiene al menos 10 de
  armadura, 1 de 3 de que el chat avise *"Sientes una presencia malvada observándote..."*. A los 10 s aparece.
- **Fase 1:** flota arriba de ti, en diagonal, y suelta **Siervos de Cthulhu** (ojos chicos que te persiguen,
  hasta 3; si ya están, un **Disparo de Sangre**). Cada 3 s, **3 embestidas** seguidas, cada una más rápida.
- **Transformación:** con menos del 60 % de vida (75 % en Muerte) gira soltando Siervos y a la mitad **muestra los
  dientes**.
- **Fase 2:** flota más lento pero sus 3 embestidas son mucho más rápidas, y pega más fuerte.
- **Fase 3:** con menos del 30 % (40 % en Muerte) se pone arriba o a un costado, suelta 2 Siervos y **embiste en
  línea**: 3 embestidas cortas que apuntan adonde vas, o una larga desde el costado.
- **Vuela atravesando los bloques**, como en Terraria, pero no se mete bajo tierra: las embestidas hacia abajo siguen
  de costado a tu altura.
- **Vida:** 980 (1225 en Rev/Muerte), entre la Almeja Gigante y Crabulon. Contacto: 6, 7 y 8 según la fase.
- **Botín:** su **Bolsa del Tesoro**: el **Escudo de Cthulhu** (embestida con clic derecho), el **Hacha Lágrima** (Calamity), flechas, Lentes, a veces (1 de 4) su mascota, el
  **Ojo con Sonrisa Sospechosa**, y 20–40 de **Carmesita en Bruto**, la mena del [Carmesí](Carmesi) (como en Terraria).
- **Desbloquea la Lluvia Ácida**, como en Calamity ([Mar Sulfúrico](Mar-Sulfurico#lluvia-ácida)).
- **Pack privado:** el ojo, los Siervos y los Ojos Demoníacos toman la paleta de sus sprites de Terraria; los ítems
  usan sus sprites.

## Los Gemelos
El segundo jefe mecánico (*The Twins*): dos ojos de metal que pelean juntos. Su IA sigue
`NPCs/VanillaNPCAIOverrides/Bosses/TwinsAI.cs`, adaptada a Bedrock.
- **Invocación:** el **Ojo Mecánico**, de noche, en el Overworld y en modo difícil. Llegan los dos.
- **Vida:** 1330 cada uno (1662 en Rev/Muerte). Atraviesan los bloques volando.
- **Retinazer** (rojo): flota arriba de ti disparando láseres y embiste dos veces. En la fase 2 dispara en ráfaga y, con poca
  vida, encadena cuatro embestidas.
- **Spazmatism** (verde): flota al costado tirando Llamas Malditas y embiste cuatro veces. En la fase 2 te persigue con el
  lanzallamas, que quema y marchita a corta distancia; con poca vida, tres embestidas muy rápidas.
- **Cambio de fase:** al 70 % de vida (85 % en Muerte) gira, se le abre la cara y muestra el arma. El que cambia primero recibe
  un 95 % menos de daño hasta que cambie el otro. La fase final empieza al 25 % (40 % en Muerte).
- **Juntos:** se ponen de lados opuestos, no embisten a la vez, se frenan y brillan antes de embestir, y apuntan a donde vas
  a estar.
- **Si cae uno,** el otro se acelera. Se van los dos juntos si nadie sigue peleando, y de día se enfurecen.
- **Botín:** una sola bolsa por jugador, del último en caer, con **Almas de la Vista** y **Lingotes Sagrados**.

## Esqueletron Mayor
<img src="https://raw.githubusercontent.com/wiki/rodrigodeff/calamidad-wiki/images/render_skeletron_prime.png" height="160">

El tercer jefe mecánico (*Skeletron Prime*): una calavera de metal con cuatro brazos articulados. Su IA sigue
`NPCs/VanillaNPCAIOverrides/Bosses/SkeletronPrimeAI.cs`, adaptada a Bedrock.
- **Invocación:** la **Calavera Mecánica**, de noche, en el Overworld y en modo difícil.
- **Vida:** cabeza 1700 (2125 en Rev/Muerte); cada brazo, 245. Mientras le quede un brazo, la cabeza recibe un 60 % menos.
- **Cañón:** rockets que zigzaguean en el aire y estallan al chocar, sin romper bloques. **Láser:** disparos seguidos y, cada tanto, un anillo.
- **Sierra:** se lanza hacia ti dos veces; es la que más duele. **Prensa:** tres zarpazos seguidos.
- **Cuantos menos brazos quedan, más rápido atacan los otros.** Sin brazos, la cabeza gira casi sin parar.
- **Con poca vida** (50 %, 66 % en Muerte) dispara misiles guiados; en Rev/Muerte suelta calaveras mientras gira.
- **De día** se enfurece. **Botín:** **Almas del Terror** y **Lingotes Sagrados**.

## Crabulon
<img src="https://raw.githubusercontent.com/CalamityTeam/CalamityModPublic/1a8cebd27ec5615316b78f71973446b5528d2b78/NPCs/Crabulon/Crabulon_Head_Boss.png" width="48" height="48"> <img src="https://raw.githubusercontent.com/wiki/rodrigodeff/calamidad-wiki/images/render_crabulon.png" height="160">

Uno de los primeros jefes de Calamity, después del Desert Scourge. Su IA sigue `NPCs/Crabulon/Crabulon.cs`.

**Excava (propio de Calamidad):** si pasa 3 s sin verte o se traba contra las paredes, ruge, se agacha y abre un túnel de su
tamaño recto hacia ti, y te hace daño si te alcanza. Termina al llegar a ti, salir a un lugar abierto o chocar con algo
que no puede romper. Rompe solo bloques naturales y respeta `mobGriefing`; sin esa regla no excava.

**Modelo:** sigue al sprite actual. Mide unos 5 bloques de ancho y 3,7 de alto. Es un cangrejo de carne fúngica beige con fibras, dos garras
enormes curvadas delante de la cara, cuatro patas oscuras en punta por lado, y hongos y venas cian que
brillan en la oscuridad. La textura está pintada al estilo de los mobs vanilla con la paleta del sprite.

**Animaciones:**
- camina moviendo las patas en alternancia;
- se agacha y tiembla antes de cada salto;
- abre patas y garras en el aire y levanta las garras al caer en picada;
- los hongos del lomo se mecen y las pinzas se abren al caminar.
- abre las pinzas de par en par antes de atacar, las cierra de golpe y sostiene en alto a quien agarra.

- **Invocación:** usa el **Brote de Decapodita** en las [Cuevas de Champiñón Brillante](Cuevas-de-Champinon-Brillante)
  (o en un campo de champiñones). Se craftea con 8 Champiñones Brillantes y liquen luminoso. Crabulon emerge del
  suelo delante de ti.
- **Ciclo:**
  1. Se queda **quieto** y no hace daño de contacto, igual que en Calamity.
  2. **Camina** hacia ti (sube escalones y te persigue por tierra) con daño de contacto y dispara
     ráfagas de **Bombas de Hongo**.
  3. Hace una serie de **3 saltos** (4 en fase 2) para aplastarte.
  4. **Salto Colosal:** cada 3 series de saltos (cada 2 por debajo del 33 %) se agacha, salta muy alto,
     te sigue en el aire y cae en picada. Al aterrizar sacude la cámara y lanza una onda de 8 bloques
     que hace 8 de daño y empuja a quien esté en el suelo (saltar a tiempo la esquiva), más un anillo
     de 16 bombas.
- **Rompe bloques:** si se traba contra una pared o un desnivel (o te escondés detrás), rompe los bloques naturales
  que tiene delante (tierra, piedra, arena, hojas, los de las cuevas) y sigue; nunca lo construido. Respeta la regla
  `mobGriefing`.
- **Tenazas:** mientras camina, si estás delante y al alcance de las garras, se planta y las abre bien
  separadas (aviso de medio segundo). Después hace una de dos cosas:
  - un **tijeretazo doble**: dos cierres de 6 de daño cada uno;
  - te **agarra** (4 de daño), te levanta, te aprieta 1 s (1 de daño cada medio segundo) y te **lanza**
    lejos y alto. Por debajo del 66 % de vida agarra más seguido.

  Las vuelve a usar a los 6 s (4,5 en Rev).
- **Fases:**
  - Por debajo del **66 %** de vida dispara más bombas, salta más y es más rápido.
  - Por debajo del **33 %**, más todavía.
  - Por debajo del **15 %** (solo en Muerte) dispara 6 bombas por ráfaga, pero se cansa mucho más.
- **Vida:** 1000; en Revengeance, 1260 (×1,26, como en Calamity). Al aterrizar suelta una
  **lluvia de bombas** hacia arriba.
- **Crab Shrooms:** cada 5 % de vida perdida suelta 3 hongos que flotan hacia ti cayendo despacio.
- Tiene barra de vida de jefe y no recibe daño de caída. Si no queda nadie a menos de 128 bloques
  durante 30 s, vuelve a enterrarse.
- **Botín:** no suelta nada al suelo. Cada jugador que le hizo daño recibe su **Bolsa del Tesoro de
  Crabulon** (ver *Bolsas del tesoro*). Trae las **Garras Miceliales**, el **Grumo Fúngico** (accesorio), luz de hongo, micelio y
  hongos.
  Si murió en Revengeance o Muerte, también trae la **Raíz de Plasma Fúngica**.

## Cerebro de Cthulhu
<img src="https://raw.githubusercontent.com/wiki/rodrigodeff/calamidad-wiki/images/render_brain_of_cthulhu.png" height="160">

El jefe del [Carmesí](Carmesi) (*Brain of Cthulhu* de Terraria), con lo esencial de la IA de Calamity 2.2.2
(`NPCs/VanillaNPCAIOverrides/Bosses/BrainOfCthulhu`, que tiene una docena de ataques).

**Modelo propio:** dos hemisferios rosados con circunvoluciones, los lóbulos rojos de abajo, el tronco de vértebras
y venas que cuelgan y se mueven. En la fase 2 los hemisferios se abren y asoma el núcleo rojo con el ojo naranja.

- **Cómo aparece:** al romper **3 Corazones Carmesí** (en el fondo de los abismos del Carmesí), como en Terraria; o
  con la **Espina Sangrienta** en el Carmesí (6 Vértebras y 3 de Piedra Carmesí).
- **Fase 1:** lo rodean **12 Ojos del Cerebro** (18 en Muerte; los *Creepers* de Terraria), ojos con el iris naranja. **Mientras vivan no recibe daño.**
  Flota cerca de ti; cada poco un Ojo te embiste, más seguido cuantos menos quedan. Cada 15 s los Ojos te
  rodean a ti y embisten de a 3 (4 en Muerte) hacia adentro.
- **Aturdido:** sin Ojos queda quieto 6 s y **recibe daño**. Si todavía tiene más del 70 % de vida, vuelve la mitad
  de los Ojos; si no (o la segunda vez), se abre.
- **Fase 2:** te persigue y **se teletransporta** a tu alrededor (se achica y aparece en otro lado). Alterna:
  - **Sangría:** desde un costado dispara **Icor** en abanico y **Disparos de Sangre**, y después te embiste dos veces;
  - **Ilusiones:** aparecen 4 cerebros iguales a él en círculo a tu alrededor, giran y **embisten uno por uno**, en
    un orden al azar (cada uno sigue de largo hasta terminar su embestida). Las
    ilusiones mueren de un golpe; el verdadero es uno de los cinco.
- **Vuela atravesando los bloques**, como en Terraria, sin bajar de tu altura.
- **Vida:** 1000 (1250 en Rev/Muerte), más sus Ojos (14 cada uno). Contacto: 6 y 7 en la fase 2.
- **Botín:** su **Bolsa del Tesoro**: el **Cerebro de la Confusión**, 10–20 **Muestras de Tejido**, 20–40 de
  Carmesita en Bruto y Vértebras.
- **Pack privado:** el cerebro y sus Ojos toman la paleta de sus sprites de Terraria; los ítems, sus sprites.

## Perforadores
El jefe de Calamity del [Carmesí](Carmesi) (*The Perforators*, `NPCs/Perforator/`): la Colmena de los Perforadores
y sus tres gusanos. Los gusanos mantienen su vaivén habitual, con una pasada de un segundo al
alcanzarte para dejar espacio al esquive; el grande conserva sus disparos de Icor durante ella.

**Modelos propios:** la Colmena, un amasijo de carne con grietas de Icor que brillan, garras grises que se mueven,
ojos en rendija y un ojo gris al centro, que late y gotea por un tallo; y los gusanos, de carne roja con placas,
garras grises como mandíbulas y ojos naranjas (el mismo modelo en tres tamaños, como en Calamity).

- **Invocación:** la **Comida de Gusano Sangrienta** (Vértebras, Lingotes de Aerialita y de Carmesita, como en
  Calamity) en el Carmesí. Como la Aerialita se encanta al vencer al Cerebro de Cthulhu, los Perforadores vienen
  después de él.
- **Colmena:** flota sobre ti, más alto cuantos más gusanos viven. Cada tanto, estando por encima, lanza un **géiser**
  de Icor y sangre en abanico que sube y cae.
- **Gusanos:** al 75 %, 50 % y 25 % de vida se detiene, sangra y suelta un gusano: **chico**, **mediano** y
  **grande** (en Muerte, dos chicos). Atraviesan los bloques y te persiguen con un vaivén; el grande dispara Icor desde
  el cuerpo. **Mientras viven, la Colmena recibe la mitad del daño por gusano** (casi nada con dos o tres) y no hace
  daño de contacto.
- **Sin gusanos:** baja, gira a tu alrededor y **embiste**. Con menos del 70 % de vida, cada 10 s sube y hace
  **llover Icor** sobre ti.
- **Vida:** la Colmena 600 (750 en Rev/Muerte) y los gusanos 135, 160 y 295 (la proporción de Calamity): contando los
  gusanos, 1190, entre el Cerebro de Cthulhu y el Guardián Anciano.
- **Botín:** su **Bolsa del Tesoro**: el **Diente de Gusano Sangriento**, una de sus armas (**Revientavenas** o
  **Embutidora**), Lingotes de Carmesita y Vértebras.
- **Pack privado:** la Colmena y los gusanos toman la paleta de sus sprites de Calamity; los ítems, sus sprites.

## Abeja Reina
<img src="https://raw.githubusercontent.com/wiki/rodrigodeff/calamidad-wiki/images/render_queen_bee.png" height="160">

El jefe de la jungla de Terraria (*Queen Bee*, con la IA de Calamity: `NPCs/VanillaNPCAIOverrides/Bosses/QueenBeeAI.cs`),
después de los Perforadores.

**Modelo:** el mismo de Plaguebringer Goliath, sin los lanzamisiles y pintado como abeja: pelaje amarillo con franjas oscuras, ojos
grandes, alas claras, un aguijón oscuro y una **corona** dorada (unos 3 bloques). Sus abejas son las vanilla.

- **Invocación:** la **Abeeminación** (panales, una botella de miel y un bloque de miel), en una **jungla** o **cerca de
  una colmena** (a 16 bloques de un nido de abejas o una colmena). En Terraria, en la jungla.
- **Ataques**, que alterna al azar:
  - **Abejas:** flota sobre ti soltando abejas desde el abdomen (hasta 12 vivas; 9 en Muerte), de tres tamaños
    (las chicas, más rápidas; las grandes, más lentas). Cada una **te rodea en su lugar** y cada tanto **se lanza a
    picarte** y vuelve por otro lado, así que no se amontonan; con varios jugadores **se reparten entre todos**. Se
    van solas a los 20 s.
  - **Aguijones:** se pone a un costado y te dispara **aguijones que envenenan** (4 s). De a dos con menos del 85 % de
    vida, más rápidos desde el 70 % y de a tres desde el 10 %.
  - **Lluvia de aguijones** (propia de Calamidad): sube sobre ti, zumba y durante 3 s **hacen llover aguijones** a tu
    alrededor (de a dos, de a tres desde el 30 %). Cada uno marca antes en el suelo, con chispas amarillas, dónde va a
    caer: hay que moverse entre las marcas.
  - **Embestida:** se pone a un costado, a tu altura, y te cruza volando, 3 veces. Desde el 30 %, 5 más cortas y
    rápidas.
- **Desde el 50 %** ya no se queda a soltar abejas: las suelta **mientras embiste**.
- **Vida:** 1250 (1563 en Rev/Muerte), entre los Perforadores y Esqueletron. Contacto 7 (8 al embestir).
- **Botín:** su **Bolsa del Tesoro**: una de sus armas (**Guardián de Abejas**, **Rodillas de Abeja** o **Pistola de
  Abejas**), el **Panal**, 8–12 **Aguijones** (Calamity), panales y bloques de miel
  ([Armas](Armas-y-accesorios#abeja-reina-y-esqueletron-terraria)).
- **Pack privado:** toma la paleta de su sprite de Terraria.

## Esqueletron
<img src="https://raw.githubusercontent.com/wiki/rodrigodeff/calamidad-wiki/images/render_skeletron.png" height="160">

El guardián de la mazmorra de Terraria (*Skeletron*, con la IA de Calamity: `SkeletronAI.cs`), después de la Abeja
Reina.

**Modelo:** la **calavera del esqueleto vanilla** (la cabeza y su capa, con la textura vanilla), **mucho más grande**
(unos 3,75 bloques) y en el hueso amarillento de Terraria; las **manos**, huesos propios al mismo estilo. Al girar, la
cabeza da vueltas sobre sí misma.

- **Invocación:** el **Muñeco Vudú del Sastre** (lana roja, hilo y un hueso), **de noche**. En Terraria se lo invoca
  en la mazmorra (con el Anciano o el muñeco); aquí todavía no hay mazmorra.
- **Flota** sobre ti, con una mano a cada lado; cada tanto una mano va a **cachetearte** y vuelve.
- **Giro:** cada 9 s la cabeza gira y te persigue 4 s, pegando más (más rápido desde el 70 %).
- **Calaveras:** desde el principio, abanicos de 3 calaveras todo el tiempo y al teletransportarse. Desde el 30 %, mientras
  gira, **calaveras malditas** que debilitan (en Terraria, la Maldición no deja usar ítems).
- **Teletransporte:** con humo de aviso, cada 14 s con manos, 7 s sin ellas y 2,5 s en el **frenesí** del 10 %, en el
  que gira sin parar.
- **Las manos:** mientras tiene manos **casi no recibe daño** (Calamity: la reducción sube a medida que pierde vida,
  hasta el 92 % cerca del 50 %). **Al 50 % le vuelven a crecer.** Mano: 140 de vida, contacto 6.
- **De día se enfurece:** gira sin parar, el doble de rápido, y pega muchísimo (30), como en Terraria.
- **Vida:** 1400 (1750 en Rev/Muerte), entre la Abeja Reina y Cryogen. Contacto 7 (9 girando).
- **Botín:** su **Bolsa del Tesoro**: huesos y bloques de hueso (Calamity: 70–100 huesos) y,
  1 de 7, la **calavera de esqueleto** (la máscara de Terraria).
- **Pack privado:** las manos toman la paleta de su sprite de Terraria; la cabeza conserva la calavera vanilla.

## Slime God
<img src="https://raw.githubusercontent.com/CalamityTeam/CalamityModPublic/1a8cebd27ec5615316b78f71973446b5528d2b78/NPCs/SlimeGod/SlimeGodCore_Head_Boss.png" width="48" height="48"> <img src="https://raw.githubusercontent.com/wiki/rodrigodeff/calamidad-wiki/images/render_slime_god.png" height="160">

El último jefe de Calamity antes del Muro de Carne (*The Slime God*, `NPCs/SlimeGod/`): el **Núcleo** y sus dos
**Paladines**, el Ebonian y el Crimulan.

**Modelos:** los Paladines son el **slime vanilla** (sus dos capas), unos 4 bloques, en el **violeta del Ebonian**
(con púas de la Corrupción) y el **rojo del Crimulan** (con bultos de carne). El Núcleo es propio: un orbe de gel
oscuro con dos ojos celestes y un anillo de gel que gira.

- **Invocación:** el **Lodo Sobrecargado** (Gel Contaminado y Piedra Carmesí), en el Overworld. El Gel Contaminado lo
  sueltan los **Slimes Contaminados Crimulan** del Carmesí ([Enemigos](Enemigos)).
- **El Núcleo** flota sobre los Paladines y **no recibe daño**. Les tira **bolas de gel** a ti (la del Ebonian debilita
  y la del Crimulan te frena), más seguido si cae uno de los dos tipos. Cada 14 s **se mete dentro de un Paladín**,
  que salta más seguido y más lejos. Su barra de vida muestra la que les queda a los Paladines.
- **Los Paladines** saltan hacia ti sin parar (cada 0,7 s), en ciclos de 3 (el tercero, grande), **apuntando a caer
  donde estás** (hasta unos 9 bloques, 13 el grande). Cada caída es un **pisotón** que daña y empuja a quien esté cerca
  (4 de daño en 4 bloques; el salto grande, 6 en 6; las mitades, algo menos). Al caer del grande, además, el **Crimulan hace llover gel** a su
  alrededor y el **Ebonian te dispara** tres bolas. Si te alejás (o cada 12 s), se teletransportan junto a ti, con humo
  de gel antes. Por contacto, solo hacen daño en el aire.
- **A la mitad de su vida, cada Paladín se divide en dos** más chicos y rápidos (cada uno, un cuarto de la vida del
  grande).
- **Cuando no queda ninguno**, el Núcleo **huye** hacia arriba soltando gel (como en el lore de Calamity, no muere) y,
  ya lejos, cuenta como vencido y suelta el botín.
- **Vida:** Ebonian 820 y Crimulan 780 (×1,25 en Rev/Muerte): 1600 en total, entre Esqueletron y Cryogen.
- **Botín:** su **Bolsa del Tesoro**: **Gel Purificado** (para la [Armadura de Estatigel](Armaduras-y-monturas#armadura-de-estatigel-calamity))
  y bolas de slime; en Rev/Muerte, el **Paquete de Gel Electrolítico** (antes lo daba el Evocador).
- **Pack privado:** toma la paleta de sus sprites de Calamity.

## Muro de Carne
<img src="https://raw.githubusercontent.com/wiki/rodrigodeff/calamidad-wiki/images/render_wall_of_flesh.png" height="160">

El puente al modo difícil de Terraria (*Wall of Flesh*). En Terraria es una pared que cruza el Inframundo y te
persigue; en tres dimensiones una pared se rodea, así que aquí es un **anillo de carne que se cierra** alrededor de los
jugadores.

- **Invocación:** el **Muñeco Vudú del Guía** (lo suelta siempre el **Demonio Vudú**, raro en el Nether) tirado a un
  **mar de lava abierto** del Nether, con tu Guía vivo: el Guía muere y aparece el Muro. Si alrededor está muy cerrado,
  el muñeco se quema sin efecto y avisa (el Guía sigue vivo). Como en Terraria, vale también si el Demonio muere sobre la
  lava y el muñeco cae. Se pelea como allá: con un puente o una plataforma sobre la lava.
- **El anillo:** 18 tramos de pared de carne con costillas de hueso, del piso al techo del Nether, que atraviesan el terreno,
  del tamaño del espacio libre (de 25 a 40 bloques de radio). Cada tramo se estira lo justo para que el anillo quede
  cerrado, sin huecos. Delante de la pared hay cuatro **ojos** y cuatro **bocas** más, de tamaño fijo. Se cierra despacio (unos 4 minutos hasta el mínimo); con la mitad de vida, el doble de rápido, y
  con un cuarto, el triple. **Tocarlo hace 10 de daño** y te empuja adentro. Si sales, **la lengua te arrastra** de
  vuelta; con el anillo en el mínimo (8 bloques), la lengua tira cada 3 s contra la Boca.
- **Al despertar** ruge, la carne revienta alrededor del anillo y tiembla la cámara de todos; mientras dura la pelea hay
  **niebla roja** y se oye **su latido**, cada vez más rápido cuanto menos vida le queda (en el último tercio, cada
  latido sacude la cámara).
- **Tres fases** (a los dos tercios y al tercio de vida): al pasar de una a otra **ruge**, tiembla todo, el anillo da
  un **tirón hacia adentro** y suelta enseguida una tanda de Sanguijuelas.
- **Puntos débiles:** la **Boca** (tiene la vida del Muro), los dos **Ojos** a sus costados y los ojos y bocas de la pared (el daño que reciben va a
  la Boca). La pared no recibe daño. Los Ojos se **cargan** (chispas violetas y un sonido que sube, como en Calamity) y
  tiran una **ráfaga de rayos** (5 de daño) al mismo jugador, apuntando adelante de donde va: 3 rayos, 4 en la fase 2 y
  5 en la última, cada vez más seguido. La Boca escupe **Hambrientos** (hasta 6), bolas de carne con dientes atadas a
  ella que muerden.
- **Sanguijuelas** (Calamity): tandas de 2 (3 en la última fase, hasta 10 a la vez) que salen de la Boca, gusanos de
  carne que ondulan y **te persiguen** girando de a poco (4 de daño); se van solas a los 20 s. Desde la fase 2, con cada
  una sale una **Hoz Demoníaca** violeta que arranca despacio hacia ti y **acelera** (5 de daño).
- **Más ataques (propios de Calamidad):** con dos tercios de vida, los ojos de la pared disparan rayos junto con los
  Ojos; con la mitad, las bocas de la pared escupen **bolas de carne** que caen en arco (4 de daño); con un cuarto, los
  Ojos disparan **abanicos de 5 rayos**.
- **Si mueren todos, o se van, el Muro se va.**
- **Al morir**, el anillo **se desarma reventando tramo por tramo** alrededor tuyo, con estallidos y la cámara temblando.
- **Vida:** 1700 (2125 en Rev/Muerte), entre el Slime God y Cryogen.
- **Al vencerlo:** el mundo pasa a **modo difícil**: Cryogen, el Aquatic Scourge y el Brimstone Elemental se pueden
  invocar, y llegan el Mar Hundido de modo difícil y las raids de modo difícil. Su **Bolsa del Tesoro** trae una de sus
  armas (la **Rompedora**, la **Carnicería** o el **Rifle de Asalto Mecánico**), a veces (1 de 4) un **emblema** (del
  Guerrero, del Tirador, del Hechicero o del Pícaro), el **Corazón Demoníaco**, Lingotes de Piedra Infernal, Paladio en Bruto (para arrancar el modo difícil), chatarra
  de netherita, diamantes, oro, esmeraldas y experiencia ([Armas y accesorios](Armas-y-accesorios#muro-de-carne-terraria-y-calamity)).
- **Pack privado:** la paleta de sus sprites de Terraria.

## Cryogen
<img src="https://raw.githubusercontent.com/CalamityTeam/CalamityModPublic/1a8cebd27ec5615316b78f71973446b5528d2b78/NPCs/Cryogen/Cryogen_Phase1_Head_Boss.png" width="48" height="48"> <img src="https://raw.githubusercontent.com/wiki/rodrigodeff/calamidad-wiki/images/render_cryogen.png" height="160">

El tercer jefe de Calamity: un cubo de hielo vivo que vuela sobre la nieve, con un escudo de esquirlas
que lo vuelve invulnerable. Su IA sigue `NPCs/Cryogen/Cryogen.cs`.

- **Invocación:** usa la **Llave Criogénica** en un bioma nevado (llanuras nevadas, picos helados,
  taigas frías, arboledas...). Se craftea con 4 Esencias de Eleum, 4 de hielo azul y una lágrima de
  ghast (en Calamity, almas de luz y de noche: hay que haber pasado por el Nether). La **Esencia de
  Eleum** la sueltan los enemigos de la nieve: el Sabueso de Escarcha (50 %), la Babosa Criogénica
  (33 %) y los Esqueletos Glaciales (25 %). Al aparecer empieza a nevar.
- **Modelo:** un cubo de hielo de 3 bloques con un núcleo luminoso adentro. Su caparazón está hecho de
  placas, aristas y esquinas que **se van cayendo en cada fase** (como sus 6 sprites, cada vez más
  rotos), hasta que en la última se ve el núcleo por todos lados. Flota, gira y tiene carámbanos
  colgando. Para que combine con Minecraft está hecho de los **bloques de hielo vanilla**: placas de
  hielo compacto y hielo azul, aristas de hielo azul oscuro y el núcleo de hielo que brilla; su escudo
  y sus proyectiles también. Con el pack privado lleva las texturas de esos bloques (en el público,
  sus colores) y suenan sus golpes, la grieta al cambiar de fase y el escudo al romperse.
- **Escudo:** un anillo de 16 esquirlas de hielo que gira a su alrededor. Mientras esté entero,
  Cryogen **no recibe daño**. Su caja abarca el anillo: los golpes y flechas dirigidos a Cryogen pegan
  primero en el escudo. Tocar el anillo hace 5 de daño y da Escalofrío. Se regenera al empezar y en las
  fases 2 y 3 (y en la 5 en Muerte).
- **Fases** (según la vida; más pronto en Rev y en Muerte):
  1. Te **persigue** con inercia y suelta **ráfagas de esquirlas**: dos anillos que se cruzan apuntando
     hacia ti, uno vertical y otro horizontal.
  2. **Sobrevuela** unos 9 bloques arriba tuyo con ráfagas. Cada 6 s se frena **girando cada vez más
     rápido** (es el aviso), suelta conos de **lluvia de hielo** que aceleran y **embiste**.
  3. Persigue más rápido, con avisos más cortos y **dos embestidas** seguidas.
  4. Ráfagas más seguidas y, cada 3 s, **se desvanece** (copos de nieve marcan dónde va a estar) y
     **reaparece a tu alrededor** soltando anillos de lluvia de hielo.
  5. **Frenesí:** si te acercas a menos de 5 bloques, embiste sin parar.
  6. Solo en Rev y Muerte: **tres embestidas seguidas**, cada una suelta esquirlas a los costados que
     **te persiguen**. Después sobrevuela tirando bombas, y repite.
- **Bombas de hielo:** cada 12 s (cada 3 s desde la fase 5) suelta estrellas de hielo que derivan
  frenando. A los 2 s **se arman** (crecen y suenan) y a los 5 s, o al acercarte, **revientan en 8
  esquirlas**.
- **Carámbanos** (no están en Calamity): desde la fase 2, cada 10 s (8 en Rev, 6 en Muerte) cuelga 2 (3, 4)
  Carámbanos de un bloque de hielo compacto unos 7 bloques arriba tuyo. La escarcha que sueltan avisa durante 1,5 s y
  después **caen** como un trozo de hielo cada vez más rápido (4 de daño). Solo aparecen donde hay aire, y el hielo se
  quita solo. Son un bloque propio: el carámbano de Minecraft 26.60 todavía no tiene textura y se veía sin ella.
- **Daño:** solo hace daño de contacto **al embestir** (8 + Escalofrío). Las esquirlas y la lluvia
  hacen 4 y dan **Quemadura de Escarcha**, que además **congela** (el Congelamiento vanilla: tiemblas, saltas
  menos y se escarcha la pantalla; con armadura de cuero, no).
- **Hielo que se rompe:** recibe un 30 % menos de daño en la fase 1, y la reducción baja con cada
  fase hasta 0 en la 5. El **fuego le hace un 50 % más** (Aspecto Ígneo, Fuego en flechas, lava).
- **Vida:** 1800 (2250 en Rev/Muerte), escalada por jugadores. El escudo tiene 140 (175).
- **Botín:** su **Bolsa del Tesoro**, con 10–12 Esencias de Eleum, una de sus armas (el **Alud** o
  el **Arco de Escarcha**), uno de sus accesorios (la **Piedra Criogénica** o la **Bengala Helada**) y
  hielo azul. Con el pack privado, la bolsa es la de Cryogen.
- **El Arcimago:** donde cae queda **Permafrost congelado** en una caja de hielo; rómpela para liberarlo y llega a tu
  casa al amanecer ([NPC del pueblo](NPC-del-pueblo)).
- **Música:** su tema original con el pack privado.

## Aquatic Scourge
<img src="https://raw.githubusercontent.com/CalamityTeam/CalamityModPublic/1a8cebd27ec5615316b78f71973446b5528d2b78/NPCs/AquaticScourge/AquaticScourgeHead_Head_Boss.png" width="48" height="48"> <img src="https://raw.githubusercontent.com/wiki/rodrigodeff/calamidad-wiki/images/render_aquatic_scourge.png" height="160">

Un gusano marino enorme de escamas turquesa, con colmillos curvos de hueso. Sus segmentos alternan uno
con aletas de hueso y uno liso. Su IA sigue `NPCs/AquaticScourge`. En Calamity vive en el Mar
Sulfúrico, y aquí también: en el [Mar Sulfúrico](Mar-Sulfurico).

- **Invocación:** usa el **Marisco** en el Mar Sulfúrico. Se craftea con 4 peces tropicales, 2 bacalaos,
  2 salmones y una concha de nautilo (la suelta el Desert Scourge).
- **Cuerpo:** cabeza, 20/24/28 segmentos (Normal/Rev/Muerte) y cola. Atraviesa el agua y el suelo, y
  golpear cualquier segmento le quita vida. Los segmentos y la cola siguen el recorrido de la cabeza
  a lo largo de sus curvas, en lugar de acortar camino hacia la pieza anterior.
- **Persecución:** te sigue cada vez más rápido y, al alcanzarte, **sigue de largo** y vuelve a buscarte (no se queda
  mordiendo en el lugar). Cada 12 s puede cambiar a otro jugador cercano. Sus **segmentos con aletas te disparan
  dientes de arena**, escalonados, que **se guían apenas** hacia ti: si te movés de golpe, los esquivás.
  La pasada mantiene su rumbo durante 1,4 s aunque cambies de dirección; se cancela al perder objetivo
  o iniciar la espiral. El aviso de espiral ocupa esa transición, sin iniciar otra pasada ni un vómito simultáneo.
- **Vómito:** con menos del 75 % de vida, si estás lejos, vomita **nubes de arena venenosa** en todas
  direcciones (el doble con menos del 50 %).
- **Súper giro** (Rev y Muerte): tras un rato cerca tuyo, **ruge y se sacude** un segundo y después da **dos vueltas
  violentas en sacacorchos** a tu alrededor, con la cámara temblando. Mientras gira escupe **niebla ácida** hacia
  adelante (se guía apenas), sus segmentos con aletas **sueltan púas hacia los costados** y, con menos del 50 %,
  deja anillos de **nubes tóxicas**.
- **Veneno:** todo lo que toca envenena (el Irradiado de Calamity). Contacto: 9 la cabeza, 5 el cuerpo.
- **Debilidad:** los rayos le hacen un 50 % más (la Canalización de un tridente o de la Plaga de los Mares).
  Si sales del Mar Sulfúrico (y no estás en el agua) se enfurece y va más rápido.
- **Vida:** 2100 (2625 en Rev/Muerte).
- **Botín:** su **Bolsa del Tesoro**, con la **Plaga de los Mares** o el **Electrocutor Submarino**, el
  **Emblema Acuático**, a veces la **Espina Corrosiva**, prismarina, conchas de nautilo y, a veces, un
  corazón del mar.
- **Música:** su tema original con el pack privado.

## Brimstone Elemental
<img src="https://raw.githubusercontent.com/CalamityTeam/CalamityModPublic/1a8cebd27ec5615316b78f71973446b5528d2b78/NPCs/BrimstoneElemental/BrimstoneElemental_Head_Boss.png" width="48" height="48"> <img src="https://raw.githubusercontent.com/wiki/rodrigodeff/calamidad-wiki/images/render_brimstone_elemental.png" height="160">

La elemental del azufre: una mujer de piel carmesí y pelo de llamas que emerge de un nido de rocas,
con cristales de azufre colgando abajo. Su IA sigue `NPCs/BrimstoneElemental/BrimstoneElemental.cs`. En
Calamity vive en los Riscos de Azufre del Infierno; aquí también, en los **Riscos de Azufre** del Nether
(ver abajo), donde andan sus enemigos (el Espíritu de Calor y el Congelamiento Infernal). Los **Deltas de
basalto** también sirven, para el Nether que ya exploraste antes de que existieran los Riscos.

- **Invocación:** usa el **Ídolo Calcinado** en los Riscos de Azufre o en los Deltas de basalto. Se craftea con 4 Esencias del
  Caos, 4 de piedra negra pulida y una vara de blaze. La **Esencia del Caos** la sueltan el Espíritu de
  Calor y el Congelamiento Infernal (35 %).
- **Modelo:** propio, según el sprite. Tiene un nido de rocas de azufre oscuras, el cuerpo carmesí, el
  pelo de llamas que flota hacia atrás, los ojos encendidos y los cristales de azufre que cuelgan
  abajo. Tiene poses para conjurar (brazos en alto), apuntar el rayo y desvanecerse, y un **capullo** de
  roca con grietas brillantes y un ojo que se cierra a su alrededor.
- **Turnos** (elige al azar, sin repetir el anterior):
  - **Teletransporte:** te persigue y se desvanece (llamas marcan dónde va a aparecer) dos veces
    seguidas alrededor tuyo. En Revengeance deja un **Brimling** donde estaba (hasta 2; 1 en Muerte).
  - **Bombardeo:** flota 6 bloques arriba tuyo y dispara **bolas de fuego infernal** que aceleran (con menos de la mitad de vida, se parten en cinco dardos a mitad de camino) y, una
    de cada dos veces, un **abanico de dardos de azufre**.
  - **Capullo** (uno de cada 3 turnos): se encierra en la roca (**60 % menos de daño**) y dispara arcos de
    **estallidos infernales** con forma de calavera y anillos de dardos (dobles en Muerte).
  - **Rayo de azufre** (con menos de la mitad de vida, en Rev y Muerte): extiende el brazo, suena una carga y
    apunta una **línea guía** fina que **te sigue adelantándose a tu movimiento**. Medio segundo antes se **fija**:
    suena un aviso, la guía titila más gruesa y echa chispas. Entonces dispara el **rayo** grueso (con un temblor de
    cámara cerca) que llega hasta 48 bloques o hasta chocar con un bloque: 7 de daño y Llamas de Azufre. Lo hace dos
    veces (una en Muerte).
- **Brimlings:** trozos de roca con un ojo encendido y cola de llamas que siguen a su madre. Disparan
  dardos mientras ella dispara y una bola de fuego justo antes de que se teletransporte.
- **Daño:** contacto 10 (salvo mientras se desvanece). Todo da **Llamas de Azufre**.
- **Enfurecida:** fuera de los Riscos de Azufre y de los Deltas de basalto se mueve más rápido y dispara más seguido.
- **Resistencias:** recibe un 20 % menos de daño (60 % en el capullo). Es inmune al fuego y el **hielo le
  hace un 50 % más** (por ejemplo, las bombas del Alud de Cryogen).
- **Vida:** 2400 (3000 en Rev/Muerte), escalada por jugadores.
- **Botín:** su **Bolsa del Tesoro**, con 10–12 Esencias del Caos, la **Lanza de
  Azufre**, el **Caparazón Lamido por Llamas**, a veces la **Piedra Rosa**,
  crema de magma y varas de blaze.
- **Música:** su tema original con el pack privado, y sus sonidos (bolas de fuego, dardos, capullo,
  teletransporte).


## El Destructor
<img src="https://raw.githubusercontent.com/wiki/rodrigodeff/calamidad-wiki/images/render_destroyer.png" height="160">

El primer jefe mecánico de Terraria (*The Destroyer*), con la IA de Calamity: un **gusano de metal gigante**, el más
grande y largo de todos (44, 52 o 60 segmentos según el modo, cada uno más grande que los del Aquatic Scourge).

- **Invocación:** el **Gusano Mecánico** (6 Almas de Noche, 3 Vértebras y 2 lingotes de hierro), **de noche** y en
  **modo difícil**, en el Overworld. Sale de la tierra delante tuyo.
- **Persecución:** te sigue cada vez más rápido, sigue de largo al alcanzarte y vuelve; cada tanto cambia de jugador.
  Atraviesa el suelo. Contacto: 10 la cabeza, 6 el cuerpo.
- **Láseres:** cada segmento del cuerpo brilla en un color y te dispara un **láser** de 6 de daño, escalonados y más seguido
  con menos vida. Los **rojos** salen siempre; con menos del 85 %, también **malditos** (verdes, dejan **Fuego Maldito**) y con
  menos del 70 %, **eléctricos** (cian, dejan **Descarga Estática**). En Muerte, los tres desde el principio.
- **Vuelo:** con menos de la mitad de vida, cada 24 s sube y da vueltas sobre ti durante 8 s, disparando más seguido.
- **Sondas:** al pegarle a un segmento, a veces **suelta su Sonda** (su luz roja se apaga): una esfera de metal que
  vuela a tu alrededor y te dispara láseres (hasta 10 a la vez, se van a los 40 s).
- **De día se enfurece:** más rápido y los láseres el doble de seguido.
- **Vida:** 2600 (3250 en Rev/Muerte), entre el Brimstone Elemental y el Wither. Golpear cualquier segmento le quita vida.
- **Botín:** su **Bolsa del Tesoro**, con **Almas del Poder** y **Lingotes Sagrados** (para el equipo Sagrado, más
  adelante), redstone, hierro y experiencia.
- **Música:** su tema de Terraria (pack privado). **Pack privado:** la paleta de sus sprites de Terraria.
## Bolsas del tesoro
Como en el modo Experto de Terraria, los jefes no sueltan su botín al suelo: ni los de Calamidad ni
los vanilla (Guardián Anciano, Wither, Dragón del End y Warden).
- **Quién la recibe:** cada jugador que le hizo daño al jefe (con cualquier arma, también flechas, y
  golpeando cualquier segmento del gusano). Si nadie le pegó (por ejemplo, murió por un comando), la
  reciben los que estaban a menos de 128 bloques.
- **Entrega:** va directo al inventario (o a tus pies si está lleno), estés donde estés. Si estabas
  desconectado, la recibes al volver.
- **Apertura:** se abre con clic derecho y el botín se sortea en ese momento.
- **Modo:** la bolsa recuerda el modo en que murió el jefe (sale en su descripción). Las de
  Revengeance y Muerte traen el potenciador del jefe si todavía no lo consumiste.
- **Textura:** con el pack privado, las de Crabulon y el Desert Scourge son las de Calamity. Las de los
  jefes vanilla son la bolsa de Calamity que más se parece a cada uno, con el mismo dibujo y sombreado.
  Cada parte toma los colores exactos de la textura del jefe, con algún retoque mínimo hecho en la
  grilla del sprite.

| Bolsa | Basada en | Contenido | Potenciador (Rev/Muerte) |
|---|---|---|---|
| Guardián Anciano | Old Duke: piedra beige con grietas, aletas pálidas y su único ojo en el centro | esponja mojada, fragmentos y cristales de prismarina, bacalao; 20 %: molde de adorno de marea | — |
| Wither | Plaguebringer Goliath: negra, con la cara de su calavera (ojos y dientes de su textura) y su columna de hueso (sin la antena) | estrella del Nether, 2–4 rosas marchitas; 1 de 7: cráneo de esqueleto wither | Celda de Combustible Estelar |
| Dragón del End | Signus: negra con escamas grises, ojos magenta y dos cuernos arriba | 2–4 alientos de dragón, 2–4 caparazones de shulker, 4–8 perlas de ender; 1 de 7: cabeza de dragón | Contenedor de Rayo Rojo |
| Warden | Polterghast | catalizador de sculk, 1–3 fragmentos de eco; 20 %: fragmento de disco | Ectocorazón |
| <img src="https://raw.githubusercontent.com/CalamityTeam/CalamityModPublic/1a8cebd27ec5615316b78f71973446b5528d2b78/NPCs/Cryogen/Cryogen_Phase1_Head_Boss.png" width="24" height="24"> Cryogen | la suya (Cryogen) | 10–12 Esencias de Eleum, el Alud o el Arco de Escarcha, la Piedra Criogénica o la Bengala Helada, 4–8 de hielo azul | — |
| <img src="https://raw.githubusercontent.com/CalamityTeam/CalamityModPublic/1a8cebd27ec5615316b78f71973446b5528d2b78/NPCs/AquaticScourge/AquaticScourgeHead_Head_Boss.png" width="24" height="24"> Aquatic Scourge | la suya | la Plaga de los Mares o el Electrocutor Submarino, el Emblema Acuático, 1 de 3: la Espina Corrosiva, prismarina, nautilos; 20 %: corazón del mar | — |
| <img src="https://raw.githubusercontent.com/CalamityTeam/CalamityModPublic/1a8cebd27ec5615316b78f71973446b5528d2b78/NPCs/BrimstoneElemental/BrimstoneElemental_Head_Boss.png" width="24" height="24"> Brimstone Elemental | la suya | 10–12 Esencias del Caos, la Lanza de Azufre, el Caparazón Lamido por Llamas, 1 de 3: la Piedra Rosa, crema de magma, varas de blaze | — |

El huevo del Dragón no es botín y sigue apareciendo como siempre. Si al Dragón no le pegó nadie, la
bolsa la reciben todos los que estén en el End.

## Reina Slime
<img src="https://raw.githubusercontent.com/wiki/rodrigodeff/calamidad-wiki/images/render_queen_slime.png" height="160">

La primera jefa del modo difícil después del Muro de Carne: 1750 de vida. Se invoca en el Overworld con el **Cristal de
Gelatina** (amatista, bolas de slime y un Alma de Luz); sin el bioma Sagrado de Terraria, sirve en cualquier lugar.

- **Fase 1:** salta hacia ti (solo hace daño en el aire), se teletransporta adelante tuyo y suelta **Slimes de Cristal** al perder vida, que te disparan púas.
- **Fase 2 (50 % de vida):** le salen sus **alas de plumas**. Vuela sobre ti disparando abanicos de **Púas de Cristal** y cae
  en picada. Al tocar el suelo, una onda de 6 bloques te pega 10 si no saltaste a tiempo.
- **Final (40 %):** cada caída suelta además una erupción de púas en círculo.

Su bolsa trae la **Gelatina Volátil** (accesorio: cada 2,5 s dispara gel al monstruo más cercano), el **Gancho de la Disonancia**
(te teletransporta hasta donde se engancha, a 30 bloques), la **Silla de Gelatina** (montura que rebota), Almas de Luz, amatista y bolas de slime.

## Plantera
<img src="https://raw.githubusercontent.com/wiki/rodrigodeff/calamidad-wiki/images/render_plantera.png" height="160">

El jefe que cierra los mecánicos: 2680 de vida. Se invoca en la **jungla** con el **Bulbo de Plantera** (las tres almas de los
mecánicos, un Lingote Sagrado, lianas y un retoño de la jungla), después de vencer a los tres.

- **Ganchos:** tres raíces se clavan en lo sólido que tiene alrededor, hacia ti, y el capullo avanza tirando de ellas: no se aleja
  más que el largo de sus lianas. **Se pueden cortar:** tienen 45 de vida, y al perder una se queda quieta 2,5 s y recibe un 50 % más
  de daño; a los 8 s le brota otra. Si sales de la jungla, se enfurece.
- **Raíces:** marca el piso donde vas a estar y, 1,5 s después, brotan raíces. Si te agarran quedas **atrapado**: salta 6 veces para
  soltarte (o espera 4 s, recibiendo daño).
- **Fase 1:** se frena y dispara una ráfaga de semillas, algunas venenosas. Desde el 85 % suma Bolas de Espinas; desde el 75 %
  termina vomitando nubes de gas. Después te siguen tres Bulbos de Gas.
- **Fase 2 (50 % de vida):** se detiene y se transforma: el capullo se parte y sale una **boca verde con dientes**. No recibe daño
  mientras tanto. Al terminar brotan **8 tentáculos** que muerden. Mientras vivan, recibe solo un cuarto del
  daño. Muertos, te embiste: 2 embestidas seguidas desde el 35 % y 3 desde el 20 %, cuando los tentáculos vuelven a brotar.
- **Polen (ya abierta):** avisa y estalla. **No la mires:** quien la esté mirando queda ciego 4 s.

Su bolsa trae el **Sembrador** (espada que suelta esporas al golpear), el **Saco de Esporas** (accesorio) y Clorofita en Bruto.

## Eco de Ashka
<img src="https://raw.githubusercontent.com/wiki/rodrigodeff/calamidad-wiki/images/render_ashka_echo.png" height="160">

El reemplazo de la Calamitas Clone ([Lore](Lore)): 2720 de vida. Se invoca **de noche**, junto a un **portal en ruinas** (a 12 bloques de su
obsidiana llorona), con el **Eco Encendido**, tras vencer a Plantera.

- **Arena:** al aparecer marca un círculo de 26 bloques: si sales, te empuja hacia adentro y te quema.
- **Normal:** flota alrededor tuyo disparando abanicos de **Rayos de Ceniza** (9 de daño y Llamas de Azufre) y cada tanto embiste.
- **Oleadas de ceniza (70 % y 10 %):** sube y no se la puede dañar. Durante 7,5 s lanza círculos de rayos desde todas las direcciones: cada oleada
  marca antes sus líneas y deja un **hueco** por donde pasar.
- **Los ecos (40 %):** llama al **Eco de la Brasa** (embiste) y al **Eco de la Marea** (dispara), de 300 de vida cada uno. No se la puede dañar hasta que caigan los dos.

Su bolsa trae la **Hoja de Ceniza** (espada de 22 que prende fuego), la primera **Nota de Vorhal**, **Ceniza de Eco**, fragmentos de eco y experiencia.

## Astrum Aureus
<img src="https://raw.githubusercontent.com/CalamityTeam/CalamityModPublic/1a8cebd27ec5615316b78f71973446b5528d2b78/NPCs/AstrumAureus/AstrumAureus_Head_Boss.png" width="48" height="48"> <img src="https://raw.githubusercontent.com/wiki/rodrigodeff/calamidad-wiki/images/render_astrum_aureus.png" height="160">

La máquina que Maese Dorn mandó a investigar la infección: 2850 de vida. Se invoca **en el cráter del meteorito** con la **Baliza Astral**, tras vencer al Golem. Salta hacia ti y
cae con una onda de **Rayos Estelares**; entre saltos dispara un abanico. A media vida salta más seguido. Su bolsa trae Astral en Bruto y Polvo Estelar.

## Astrum Deus
<img src="https://raw.githubusercontent.com/CalamityTeam/CalamityModPublic/1a8cebd27ec5615316b78f71973446b5528d2b78/NPCs/AstrumDeus/AstrumDeusHead_Head_Boss.png" width="48" height="48"> <img src="https://raw.githubusercontent.com/wiki/rodrigodeff/calamidad-wiki/images/render_astrum_deus.png" height="160">

El gusano que guardaba las estrellas, infectado: 3800 de vida. Se invoca **en el Cadáver Estelar** con los **Restos Celestes**, tras vencer a Astrum Aureus. Te persigue entre
las islas y dispara Rayos Estelares; bajo la mitad de vida es más rápido y sus segmentos sueltan **minas estelares**, que frenan, quedan quietas y estallan si te acercas. A **media vida se parte en dos**: frena 2 segundos y dos gusanos más cortos te encierran desde lados opuestos, con una sola barra de vida. Su bolsa trae Lingotes Astrales, Polvo Estelar y una estrella del Nether.

## Plaguebringer Goliath
<img src="https://raw.githubusercontent.com/CalamityTeam/CalamityModPublic/1a8cebd27ec5615316b78f71973446b5528d2b78/NPCs/PlaguebringerGoliath/PlaguebringerGoliath_Head_Boss.png" width="48" height="48"> <img src="https://raw.githubusercontent.com/wiki/rodrigodeff/calamidad-wiki/images/render_plaguebringer_goliath.png" height="160">

La abeja de guerra de Maese Dorn que la plaga corrompió (diseño propio): 3100 de vida, después del Golem. Se invoca **en la jungla** con la
**Colmena Infectada** (4 Celdas de Plaga y un bloque de panal), solo si ya cayó el Golem. Fuera de la jungla se enfurece: todo va más rápido.

- **Embestidas:** se pone a un costado, zumba y cruza volando; tres veces, cambiando de lado.
- **Enjambre:** flota sobre ti soltando Abejas de la Plaga (hasta 8).
- **Aguijones:** abanicos de tres que envenenan.
- **Bombas:** vuela encima tuyo y las suelta; donde caen queda una nube tóxica.
- **Desde la mitad de vida:** **misiles** que salen del lomo, suben, avisan y te persiguen dejando rastro (si los esquivas siguen de largo, y al
  pegar dejan una nube), y **minas** que frenan, quedan quietas y estallan si te acercas.
- **Botín:** Placas Infectadas, Celdas de Plaga y la Hoja Infecta o el Bastón del Enjambre.

**La plaga en la jungla:** después del Golem aparecen la **Abeja de la Plaga** (en grupos, envenena) y el **Portador de la Plaga** (lento y
resistente; al morir su tanque queda flotando como una nube tóxica). Los dos sueltan Celdas de Plaga.

## Golem
<img src="https://raw.githubusercontent.com/wiki/rodrigodeff/calamidad-wiki/images/render_golem.png" height="160">

El ídolo del [Templo de la Jungla](Paso-Vernal-y-Colmenas#templo-de-la-jungla): 2750 de vida. Se despierta usando una **Celda de
Energía Lihzahrd** en el Altar del centro del templo.

- **Saltos:** el cuerpo salta a donde vas a estar y cae con una onda de 7 bloques, que no te alcanza si estás en el aire. Si te
  alejas o subes, y uno de cada cuatro saltos, **salta alto y cae en picada**, con una onda más grande.
- **Puños:** dos puños sobre brazos articulados te pegan por turnos; si no te alcanzan, se te acerca de un salto. Tienen 240 de vida; mientras quede uno, el cuerpo recibe la mitad
  del daño.
- **Cabeza:** dispara bolas de fuego. A media vida **se suelta**: vuela sobre ti, dispara dos láseres por los ojos y cada 8 s un abanico de 7, y
  cada caída del cuerpo suelta un anillo de fuego.
- Si sales del templo, se enfurece.

Su bolsa trae el **Pico-Sierra** (poder 230), el **Puño del Golem** (espada de 24), la **Piedra del Sol** (accesorio: más fuerza de
día) y Celdas de Energía para volver a pelear.
