Especificaciones del juego: Niebla de Ceniza 3D

Quiero desarrollar un videojuego 3D de terror psicológico, exploración y supervivencia con perspectiva en primera persona. Debe tener una atmósfera similar a Silent Hill en cuanto a niebla, oscuridad, tensión y poca visibilidad, pero con escenarios, personajes e historia originales.

Utiliza el archivo "index.html" proporcionado como referencia técnica y visual. Mantén su organización mediante HTML, CSS, JavaScript y Three.js. No es necesario conservar el valle abierto ni la temática militar: adapta el diseño a un pueblo abandonado y sus interiores.

1. Entorno y escenarios

- Crear un pueblo abandonado con calles, callejones, casas, hospital, escuela, edificios deteriorados y zonas interiores conectadas.
- Incluir puertas que se abran y cierren, escaleras transitables, muebles, ventanas y objetos que se puedan inspeccionar.
- Diseñar habitaciones con dimensiones coherentes. Evitar edificios vacíos o repetidos.
- Implementar niebla volumétrica aproximada o niebla por capas, con mayor densidad a distancia. Los objetos cercanos deben distinguirse con claridad.
- Variar la densidad de la niebla según la zona, el clima y los eventos de la historia.
- Incorporar lluvia, viento, charcos y cambios de iluminación cuando aporten a la atmósfera.
- Colocar puntos de referencia reconocibles para que el jugador pueda orientarse incluso con poca visibilidad.

2. Gráficos e iluminación

- Priorizar gráficos detallados y una dirección artística coherente de terror psicológico.
- Usar materiales con texturas de color, relieve y rugosidad cuando sea posible. Evitar superficies completamente lisas y colores planos.
- Incorporar paredes desgastadas, metal oxidado, madera envejecida, suciedad y señales de humedad.
- Usar iluminación ambiental tenue, luces interiores cálidas, farolas intermitentes y una linterna con sombras cuando el rendimiento lo permita.
- Añadir sombras de contacto y reflejos aproximados en superficies húmedas. Evitar sombras flotantes o luces que atraviesen paredes.
- Aplicar corrección de color, grano sutil y viñeta opcional. No usar filtros tan fuertes que impidan jugar.
- Crear modelos 3D reconocibles para objetos y personajes. Evitar que todo parezca construido con cubos sin detalles.
- Incluir opciones gráficas bajas, medias y altas para equilibrar calidad y rendimiento.

3. Físicas y movimiento

- Movimiento fluido en primera persona con teclado y ratón.
- Implementar caminar, correr, agacharse y saltar si el escenario lo requiere.
- Usar aceleración y frenado suaves sin introducir retraso en los controles.
- Añadir gravedad y colisiones con paredes, puertas, muebles, pisos y escaleras.
- Evitar atravesar objetos, caer por el suelo o quedar atrapado en esquinas.
- Ajustar el movimiento a la velocidad real del juego, no al número de fotogramas.
- Incorporar resistencia al correr y recuperación gradual al descansar.
- Añadir movimiento de cámara y balanceo al caminar de forma sutil, con opción para desactivarlos.

4. Mecánicas de juego

- Combinar exploración, combate ficticio, resolución de acertijos y administración de recursos.
- Permitir recoger objetos, inspeccionarlos, utilizarlos y guardarlos.
- Incluir llaves, documentos, baterías, objetos médicos y herramientas de misión.
- Incorporar una linterna con batería limitada y controles claros.
- Diseñar puertas bloqueadas que requieran encontrar objetos o resolver acertijos.
- Representar el combate mediante mecánicas abstractas de videojuego: apuntar, atacar, recargar, cambiar de equipo y gestionar recursos.
- Mantener la interfaz de combate sencilla, con indicadores discretos de estado y munición.
- Permitir guardar y cargar partidas en puntos definidos.
- Incorporar objetivos principales y secundarios sin llenar la pantalla de flechas.

5. Personajes y enemigos

- Crear un protagonista original con una razón narrativa para investigar el pueblo.
- Diseñar enemigos ficticios con siluetas y animaciones diferenciadas, sin depender de detalles gráficos desagradables.
- Implementar estados de comportamiento: reposo, patrulla, alerta, persecución y búsqueda.
- Hacer que los enemigos respeten paredes, puertas y obstáculos del escenario.
- Evitar que aparezcan de la nada delante del jugador o que conozcan siempre su posición.
- Incorporar personajes secundarios con diálogos breves y funciones narrativas.
- Utilizar animaciones suaves para caminar, girar y reaccionar.

6. Interfaz principal (HUD)

- Diseñar una interfaz moderna, limpia y oscura, con buena legibilidad.
- Mostrar únicamente información necesaria durante la exploración.
- Colocar salud y resistencia en una esquina inferior.
- Mostrar el equipo seleccionado y sus recursos en la esquina opuesta.
- Utilizar una retícula pequeña que pueda ocultarse cuando no sea necesaria.
- Mostrar mensajes contextuales como «E: abrir puerta» o «E: recoger objeto».
- Incorporar notificaciones breves que no tapen el centro de la pantalla.
- Mantener una identidad visual basada en gris carbón, blanco cálido y acentos ámbar.
- Adaptar la interfaz a distintas resoluciones sin superponer elementos.

7. Inventario: prioridad máxima

Quiero un inventario visual de alta calidad, parecido al de un videojuego comercial de supervivencia, no una lista básica de texto.

Diseño

- Abrir con TAB o I y cerrar con ESC.
- Mostrar una cuadrícula central de espacios con bordes definidos.
- Cada objeto debe tener un icono o miniatura propia y reconocible.
- Mostrar cantidad, categoría y estado cuando corresponda.
- Diferenciar espacios vacíos de ocupados.
- Incluir un panel lateral con nombre, descripción, propiedades y acciones del objeto seleccionado.
- Mostrar el equipo equipado en un panel separado.
- Utilizar transiciones cortas y discretas al abrir, seleccionar o mover objetos.
- Mantener texto legible y contraste suficiente sobre fondos oscuros.

Funcionamiento

- Permitir seleccionar objetos con clic.
- Implementar arrastrar y soltar entre espacios.
- Permitir equipar, desequipar, usar y descartar objetos cuando corresponda.
- Agrupar objetos apilables sin duplicarlos ni perder cantidades.
- Añadir filtros por categoría: equipo, consumibles, llaves y documentos.
- Incluir cinco accesos rápidos asignables mediante las teclas 1 a 5.
- Mostrar capacidad utilizada y avisar cuando no haya espacio.
- Actualizar el inventario y el HUD inmediatamente después de cada acción.
- Evitar que un mismo objeto aparezca equipado y almacenado como dos copias independientes.
- Pausar la acción del juego mientras el inventario esté abierto y liberar el cursor.

8. Sonido y atmósfera

- Utilizar audio espacial para pasos, puertas, lluvia y sonidos ambientales.
- Diferenciar sonidos interiores y exteriores.
- Añadir interferencias ambientales y sonidos distantes para generar tensión sin sobresaltos constantes.
- Ajustar el volumen según distancia y obstáculos cuando sea posible.
- Incluir controles separados para volumen general, efectos y ambiente.
- Evitar sonidos excesivamente fuertes.

9. Menús

- Crear un menú principal con fondo 3D animado del pueblo y niebla en movimiento.
- Incluir Nueva partida, Continuar, Opciones y Controles.
- Crear un menú de pausa funcional.
- Incorporar ajustes de sensibilidad, brillo, calidad gráfica, volumen y campo de visión.
- Incluir una pantalla de fin de partida con opción de cargar el último guardado.
- Mantener el mismo estilo visual en todos los menús.

10. Implementación técnica

- Usar Three.js para la escena 3D y HTML/CSS para la interfaz.
- Organizar JavaScript en módulos o secciones claras: escena, entrada, física, personajes, objetos, inventario, audio y guardado.
- Reutilizar la estructura del archivo de referencia cuando sea útil, especialmente su sistema de estado, objetos y ventanas de interfaz.
- Separar la lógica del inventario de su representación visual.
- Utilizar instancias para objetos repetidos y limitar luces con sombras.
- Reducir el detalle de objetos lejanos y evitar renderizar elementos innecesarios.
- Mantener como objetivo 60 FPS en un equipo compatible y ofrecer ajustes para equipos modestos.
- Si se entrega un único HTML, asegurar que las dependencias estén declaradas y mostrar un mensaje claro si no se cargan.
- No dejar botones decorativos sin función ni sistemas simulados que aparenten estar terminados.

11. Pruebas obligatorias

- Verificar que el juego inicia y que el menú permite comenzar una partida.
- Comprobar que el jugador no atraviesa paredes ni queda atrapado.
- Abrir y cerrar repetidamente el inventario y el menú de pausa.
- Verificar que arrastrar, equipar, usar y recoger objetos no duplique ni elimine elementos por error.
- Comprobar que los accesos rápidos coinciden con el inventario.
- Verificar que la niebla no impide ver puertas u objetos cercanos.
- Probar guardar, cargar y reiniciar sin conservar estados incorrectos.
- Revisar la interfaz en distintas resoluciones y comprobar que no se superpongan los paneles.

12. Prioridades de desarrollo

Primero, entregar una zona jugable pequeña con buenos gráficos, movimiento estable, niebla, puertas e inventario completo. Después, ampliar el pueblo, los personajes y los objetivos.

No sacrificar la calidad visual ni la funcionalidad del inventario por añadir muchos edificios o sistemas a medio terminar. El resultado debe sentirse como un juego de terror psicológico y no como una demostración técnica vacía.