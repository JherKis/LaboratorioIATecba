Modifica starfall_v4_4_desierto-v3.html (manteniendo el estilo 2D en Phaser 3, el HUD, las 8 naves, los controles y las 4 zonas actuales intactas) para añadir 2 nuevas zonas finales (6 actos nuevos en total, pasando a 6 Zonas / 18 Actos). Incluye los nuevos sprites procedurales con make.graphics(), fondos con parallax temáticos, música BGM para cada zona en RetroAudioEngine, sus opciones en el selector #select-start-act y la lógica de combate en GameScene:

ZONA 5: OCÉANO ABISAL (3 Actos)
Ambientación: Cielo nocturno azul profundo, superficie marina con olas en parallax, arrecifes/siluetas submarinas en el fondo y agua bioluminiscente en la parte inferior. Enemigos temáticos marinos (drones torpedo, mantarrayas robóticas y torpedos).

Acto 1 — Jefe: Pescado Enorme (Leviatán Escamado): Un pez mecánico colosal que ocupa gran parte de la pantalla vertical. Se mueve en ondas lentas, abre la boca para lanzar ráfagas en abanico de burbujas/proyectiles de plasma y dispara cardúmenes de peces-misil hacia el jugador.

Acto 2 — Jefe: Tiburón Mecánico (Megalodón Cyber-Jaws): Rápido y agresivo. Realiza embestidas horizontales a toda velocidad (dashes) telegrafiadas con una señal roja, salta desde la parte inferior en arco lanzando proyectiles de agua a presión y persigue el eje Y del jugador.

Acto 3 — Jefe: Monstruo Marino (Kraken / Abisal Supremo): Combate largo y exigente con 3 fases claras:

Fase 1 (100%–66% HP): Ataca con tentáculos/segmentos que disparan proyectiles bioluminiscentes y cortinas de disparos.

Fase 2 (66%–33% HP): Entra en furia, invoca remolinos/esbirros marinos, dispara espirales dobles y acelera sus movimientos.

Fase 3 (33%–0% HP): Fase desesperada con láseres rápidos, ráfagas en abanico densas y bombardeos desde la superficie.

ZONA 6: ESPACIO PROFUNDO — ZONA FINAL (3 Actos)
Ambientación: Espacio exterior negro con nebulosas púrpuras/cian, galaxias lejanas y meteoritos destructibles que cruzan la pantalla en los actos 1 y 2. Sin suelo marino/terrestre (vuelo espacial libre hasta abajo).

Acto 1 — Jefe: Nave "Jet Jaguar": Inspirada en la Nave Clon del Desierto, pero mucho más rápida y letal. Se teletransporta/hace dashes frecuentes, esquiva disparos, lanza rayos láser continuos telegrafiados, abanicos rápidos de plasma y orbes teledirigidos mientras caen meteoritos por la pantalla.

Acto 2 — Carrera dentro de la Nave Gigante: Igual que la carrera orbital de la Ciudad Futurista (isRaceAct: true), pero el escenario es el interior metálico de una nave nodriza colosal con pasillos estrechos, barreras láser, puertas que se cierran, minas espaciales y aros de turbo.

Acto 3 — Jefe Final: Nave Nodriza (Combate Épico de ~10 Minutos por Partes):

El jefe es una fortaleza espacial gigantesca dividida en partes destruibles independientes con sus propias barras de vida o hitboxes (ej. Torreta Superior, Torreta Inferior, Cañón Láser Central, Generadores de Escudo Izquierdo/Derecho y finalmente el Núcleo Central).

Cada parte destruida cambia el patrón de ataque de la nodriza, dispara explosiones en cadena y desbloquea la vulnerabilidad del Núcleo Central.

Ajusta la vida total de las partes y las fases de resistencia para que el combate sea muy difícil, estratégico y dure aproximadamente 10 minutos (con pausas para esquivar patrones intensos y apariciones de paquetes de reparación/vida para que sea justo).

Cinemática / Animación Final: Al destruir el Núcleo Central de la Nave Nodriza, reproduce una animación final en pantalla: múltiples explosiones en cadena sobre la nave, la cámara tiembla, la nodriza cae en diagonal envuelta en fuego atravesando la atmósfera hasta estrellarse contra el Desierto de Aethelgard generando una gran explosión/onda expansiva en el horizonte, y luego aparece el mensaje animado "¡JUEGO COMPLETADO!" junto con el botón para ver el resumen de puntuación final y volver al hangar.