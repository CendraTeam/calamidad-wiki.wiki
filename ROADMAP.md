# Roadmap de Calamidad

Revisado el **7 de noviembre de 2026** contra `main`, sobre la **v0.26.1** (lo astral terminado todavía no tiene Release).
Este archivo ordena solo trabajo pendiente: lo terminado está en la [wiki](Home) y en Git. Los errores, evidencias y
pruebas pendientes viven en la auditoría de betatesting.

Calamity/Terraria inspiran identidad, arte y progresión. Cada mecánica se adapta al combate,
controles, cámara y mundo de Bedrock. Una diferencia con upstream no es automáticamente un bug
ni obliga a implementar todo su contenido. Arte de Terraria/Calamity: solo en el pack privado.

**Estados:** propuesta = idea por decidir; pendiente = decidido, sin implementar; parcial = existe una parte; por validar = hay
código, pero falta comprobar el comportamiento indicado. Ninguno implica una fecha de publicación.

## Próximas metas

| ID | Meta | Por qué ahora |
| --- | --- | --- |
| R1 | **Jugar lo publicado y sacar la 0.26.2:** recorrer la lista de abajo en un cliente y publicar el bono Astral y la división de Deus | Hay mucho contenido desde la 0.23 que nadie jugó, y la pelea partida de Deus está sin ajustar. La Release requiere aprobación. |
| R2 | **Templo de la Jungla y Golem:** por validar en cliente: la puerta, las trampas, el Altar y la pelea. Después, decidir la Champiñita (V7) | Propuesta. |
| R4 | **Decidir el bioma Sagrado:** hoy las Almas de Luz salen del cielo y la Reina Slime se invoca en cualquier lado | Si no se hace, conviene dejarlo escrito; si se hace, cambia enemigos y progresión. Propuesta. |
| R10 | **Paso Vernal y Colmenas:** la gruta de Plantera y los panales subterráneos, con Miel Líquida y la Larva | Por validar en mundo nuevo: que se generen, tamaño, rareza y cómo se siente la miel. |
| R7 | **Accesorios combinados:** una mesa o receta para unir accesorios del modo difícil | Da uso a los accesorios viejos y sumaría decisiones al armar el equipo. Propuesta. |
| R8 | **Pruebas de lo nuevo:** aparición natural de la Wyvern; aparición, ataques y bajas de la Lluvia Ácida de nivel 2; Cañón Tóxico Flak | Hoy solo se prueba parte de esas mecánicas. Pendiente. |
| R9 | **Rendimiento en combate:** medir partículas, láseres y a Astrum Deus partido en dos con varios jugadores, y poner límites si hace falta | Las explosiones, los láseres y los gusanos nuevos no se midieron en cliente. Pendiente. |
| P1 | **Escalado del tramo final y lo que falta en la progresión:** escalado aplicado con Plaguebringer Goliath; faltan Fishron, el Cultista y el Señor de la Luna | Entre Aureus y Deus quedan 120 de vida para cuatro jefes. Detalle y propuesta en [Progresión](PROGRESION#escalado-de-la-vida-del-tramo-final). |

## Validar en cliente

Nada de esto se puede comprobar en el servidor. Cada punto sale de la lista cuando se juega y se ve bien.

- **Jefes:** Gemelos y Escudo de Cthulhu; brazos de Esqueletron y Esqueletron Mayor; Eco de Ashka (invocación, fases, rayos y los dos ecos); Reina Slime (alas a media vida, tamaño, Slimes de Cristal, Gancho de la Disonancia y Silla de Gelatina,
  esquivar la caída, pelear en cuevas bajas); pasadas de Desert y Aquatic Scourge, Perforadores y Nuisances.
- **Plantera:** ganchos y lianas contra paredes, la transformación y los tentáculos, embestidas, enfurecerse fuera de la jungla; vetas de
  clorofita en la jungla de chunks nuevos; armadura de Clorofita, Hoja de Cristal, Sembrador y Saco de Esporas.
- **Infección Astral:** los modelos nuevos con sus animaciones; Astrum Aureus caminando y saltando; la división de Astrum Deus, su dificultad y sus curvas
  cerradas; fuego animado; Lluvia Estelar; hombreras de la Armadura Astral al mover los brazos; Slime Astral (núcleo y cara a través del gel); la música y
  guardar y reabrir un mundo con la dimensión.
- **Enemigos:** los nueve del modo difícil, con sus pesos de aparición; frecuencia y dificultad de la Wyvern; Lluvia Ácida de nivel 2
  con siete tipos de enemigos a la vez.
- **Armaduras y equipo:** íconos y armadura puesta de Oricalco, Titanio y Sagrado; pétalos, esquirlas y esquiva; Alas de Ángel y de
  Demonio en la espalda y volando; tamaño en primera persona de alas y almas; gancho, vuelo y controles táctiles (GA1, AL2).
- **Armas:** poses y carga de Brimlance y las lanzas (TEC-19, GAME-06); poses de Hoarfrost Bow y Rodillas de Abeja, con público y
  privado (TEC-17); orientación de tridentes y virote de Paladio; detalles de los arcos en la mano.
- **Efectos:** láseres orientados, chispas según su velocidad, rayos eléctricos de punta a punta; lanzallamas de Spazmatism, grieta del
  Desert Scourge, embestidas por tamaño, regeneración de manos; escudo de Piedra Criogénica, niebla de tormenta y carámbanos de Cryogen.
- **HUD (HUD-01, GAME-03–05):** barras de imágenes arriba a la derecha, títulos de bioma, modos de texto y glifos, lista de pociones
  junto a la de efectos vanilla, controles táctiles y compatibilidad con otros packs.
- **Mundo:** Abismo ampliado y salas de Crabulon (GAME-13, 21), en mundo nuevo y antiguo; cierres de las Cuevas de Champiñón y del
  Mar Hundido y sumideros al desierto; Arena Sulfúrica tierra adentro y costa con océano templado.
- **Modelos y bloques (GAME-14–17, 19–20):** Ghost Bell, Sea Minnow, Runestone, Prisma Marino, plantas con agua y grupos del inventario
  con el pack privado encima.
- **Menús y vida diaria:** menús de Guía, Enfermera y reforja; gracia del tótem en Rev y Muerte (GAME-01–02); pisotón de la Almeja;
  drones Wulfrum en modo difícil.

Y sin reproducir todavía:

- **BB12:** mobs invisibles (Zombi de Esporas, Cangrejo Flak, Esqueleto de Esporas, Ortocera, Trilobites, Sapo Nuclear, Prisma-Lomo). El registro del cliente de la prueba del 2026-11-04 muestra sus fichas rechazadas con el pack anterior, ya guardado en caché; corregidas, falta confirmar en un cliente con el pack nuevo.
- **Cuadrante faltante en el Templo y el Paso Vernal:** corregido en los chunks nuevos con `tools/pinwheel.py`. Medido: el Templo salía en L en 2 de 4 lugares y ahora entero en 4 de 4; en el Paso Vernal, falta confirmarlo recorriendo uno. Las estructuras ya generadas no cambian.

## Progresión y balance

La referencia del orden actual es [PROGRESION.md](PROGRESION). El Muro abre el modo difícil; `isHardmode()` también conserva
compatibilidad con mundos que ya habían vencido a Cryogen, Aquatic Scourge o Brimstone Elemental, y permite activación forzada.
Eso no convierte a esos jefes en requisitos nuevos.

### Plan del modo difícil

Se conserva el diseño de **una mena por escalón**: Paladio → Oricalco → Titanio; no crear las tres parejas alternativas de Terraria.
Las vetas latentes solo se revelan donde esos bloques ya fueron generados: no insertan minerales en chunks antiguos.
Una migración de terreno exigiría un diseño aparte.

- **HM8:** probar el método de `CLAUDE.md` con los cuatro que siguen siendo un mob vanilla recoloreado: Ermitaña Negra, Elemental de Hielo, Saltarín (conserva el
  cubo) y Sabueso Infernal. Los otros cinco ya tienen modelo: se deciden después de ver el resultado.
- **M13:** Mena Criónica y Dédalo, solo si aportan un escalón útil. **N8:** la oferta del Arcimago depende de eso.
- **Balance del modo difícil:** ajustar equipo y jefes con evidencia de juego, desde el Paladio hasta el Sagrado.
- **P4:** evaluar daño y duración de combates del Wither, Dragón y Warden en su lugar del progreso, incluyendo ataques por script.
- **V7 / G6:** decidir la transición de Champiñita a clorofita y la futura armadura (ver R2); no mover recetas existentes sin
  considerar mundos en curso.
- **V8:** revisar bolsas por utilidad, variedad y progresión; no copiar probabilidades upstream por obligación.
- **V9–V10:** tiempo de reaparición, variación del daño y acumulación de reducciones son propuestas de diseño, no errores confirmados.
- **V12:** variantes reforzadas de jefes tempranos en modo difícil, solo si aportan recompensa y combate relevantes.

## Mundo, biomas y exploración

| ID | Pendiente | Dependencias o límite |
| --- | --- | --- |
| V4 | Mazmorra ligada a Esqueletron, con Anciano, enemigos y botín propio | Propuesta inspirada en Trial Chambers. Verificar si spawners/bóvedas admiten lo necesario; si no, oleadas y cofres por script. |
| M10 | Capas 2–4 del Abismo: por validar en mundo nuevo | Faltan Eidolon Wyrm, Calamar Colosal y Oarfish, si aportan algo en este espacio. |
| H8 / S2b | Más fauna del Mar Sulfúrico: Toxicatfish, Sulflounder, Anthozoan Crab | Según utilidad y rendimiento. |
| S4b / S5 | Sulphurous Skater y Lluvia Ácida de nivel 3 con el Old Duke | El Skater necesita moverse sobre la superficie del agua; el nivel 3 depende de la progresión. |
| MH2–MH3 | Ataque inferior del Prisma-Lomo; equipo restante del Mar Hundido, como Riptide, Oleaje Tormentoso y antorchas de prisma | Magia nueva queda fuera de la prioridad actual. |
| C2–C3 de Riscos | Lirios de Lava y puente de los Riscos | Decoración y estructura nueva; no bloquea el bioma. |
| G4b | Mariquita Mushi, Bulbo Fúngico y Pez Fungo | Opcionales. |
| C4b de Carmesí | Arco de Tendones, hacha, Sepulturero y mascota Corazón Carmesí | Elegir equipo que aporte algo al combate Bedrock. |
| C5 / W8 | Expansión del Carmesí | Opcional; definir protección de construcciones y costo antes. |
| V3 / M14 | Infección Astral | Terminada, con bono de set, división de Deus y música; falta jugarla en cliente: [Infección Astral](Infeccion-Astral). |

## Movilidad, equipo y raids

- **GA2:** más ganchos solo cuando el alcance o la velocidad creen una mejora útil en la progresión.
- **R6b:** Holandés Errante como minijefe alternativo de raids piratas.
- **V5:** Eclipse Solar; las raids de modo difícil ya cubren parte del papel de la Invasión Pirata.
- **V6:** evaluar bonos para conjuntos vanilla completos, sin borrar la identidad de las armaduras propias.
- Priorizar espadas, arcos, lanzas, martillos y arrojadizas. No reintroducir como pendientes los grimorios,
  armas mágicas ni la Poción de Espeleólogo retirados anteriormente.

## NPC del pueblo

Lo existente está en [NPC del pueblo](NPC-del-pueblo).

- **N5:** nuevos prefijos de reforja solo si el efecto puede implementarse y explicarse bien.
- **N10:** Bruja de Azufre, ligada al contenido final aún lejano.

## Pesca

Lo existente está en [Pesca](Pesca).

| ID | Pendiente |
| --- | --- |
| PE2 / PE6 | Peces y objetos útiles por bioma, con función en recetas o progresión. |
| PE3 | Cajas de modo difícil, Riscos y Mar Hundido; este último requiere detectar la zona, no solo el bioma nativo. |
| PE4 | Cañas posteriores según sus materiales; evaluar varias líneas sin multiplicar el costo del sistema. |
| PE5 | Pesca en lava y caña Sorbe-almas; verificar viabilidad antes de prometer el comportamiento vanilla. |
| PE7 | Caña Vieja de Confianza, si pescar enemigos aporta una mecánica útil. |
| PE10 | Invocación por cebo de Fishron/Old Duke cuando esos jefes estén implementados. |

## Mecánicas de estorbo

`systems/hindrances.js` junta lo que dificulta sobrevivir sin pegar, para sumarlo a otros jefes y mobs. Ya están: **atrapar** (`snare`: te
suelta saltando varias veces o con el tiempo) y **cegar a quien mira** (`gazeFlash`: se evita dándose vuelta). Las usa Plantera. Ideas
para seguir: apretar teclas para sacarse algo de encima, efectos que invierten el control, condiciones para no recibir daño
(quedarse quieto, agacharse o estar en la luz), y romper partes para aturdir, como los ganchos de Plantera.

## Horizonte de contenido

Ideas sin compromiso de fecha; cada etapa depende de que la anterior funcione bien:

- **M15–M16:** Leviathan/Anahita, Plaguebringer Goliath, Fishron, Gran Tiburón de Arena,
  Cultista y Señor de la Luna.
- **M17–M19:** Guardianes Profanados/Providence, Storm Weaver/Ceaseless Void/Signus, Devorador de Dioses, Yharon, Mecas Exo y
  Calamitas Suprema.
- **H11:** Boss Rush, con una progresión y un conjunto de jefes estables.

Propuesta de historia para todo esto, con el Ceaseless Void en la Ciudad Antigua y los Custodios tras el Señor de la Luna: [Lore](Lore).

Wither, Dragón y Warden conservan su función actual. Las analogías con jefes de Calamity
no significan que sus combates o contenido estén implementados.

## Mantenimiento técnico

- **Pruebas inestables:** `modo_dificil:esquiva_sagrada` se corrigió (el zombi gastaba la esquiva antes del golpe medido; 15/15 tres veces). `pesca:captura`
  falló con el inventario vacío 1 de 5 veces; ahora el jugador va protegido y pasó 8 de 8, pero la causa no quedó demostrada: si falla, el mensaje dice qué lo golpeó.
  `vuelo:espiritu_creativo` no se reprodujo (5 de 5) y `vetas_en_el_mundo` falló una sola vez: siguen sin causa confirmada.
- **Persistencia y rendimiento:** atender los hallazgos TEC de la auditoría, revalidando cada uno contra el código y priorizando
  pérdida de datos, errores de ejecución y problemas de gameplay. Medir gusanos, consultas de bloques y datos en mundos largos.
- **Versiones:** consultar `tools/project.py` y `package.json`. Comprobar recursos y componentes de nuevas versiones antes de adoptarlos.
- **Generación:** no planificar otra migración genérica a jigsaw.
- **UI y partículas:** mantener los generadores como fuente de verdad. ORE/Oxygen son herramientas opcionales; OreUI es otra tecnología.
  Ver Partículas y ORE y OreUI.
- **W3 / W16:** dimensiones para arenas y subpacks de rendimiento son opciones, no trabajo obligatorio.
- Probar el flujo `npm run update` en Windows y mantener instalación y publicación documentadas en el README.

Para cerrar una corrección: anotar evidencia y comprobaciones pendientes en la auditoría, actualizar la página de contenido si cambia
el comportamiento y retirar del roadmap únicamente lo que ya no quede pendiente. Una compilación exitosa no es validación de gameplay.
