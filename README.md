# El Arlequín del Abismo

Juegos de cartas **21** y **Golpe** contra una mano de sombras, con estética de fantasía tétrica: Joker arlequín, fuego verde espectral, zodiaco dorado y luna eclipsada.

**Jugar:** https://seridem06.github.io/cartas/

## Juegos

- **21:** acércate a 21 sin pasarte. Gana la partida quien llegue a 3 manos.
- **Golpe:** 7 cartas. Roba una, bota una con doble clic, y arma ternas y escaleras. Puedes golpear después de robar: ganas la mano si tus cartas sueltas suman menos que las de la Mano. Gana quien llegue a 3 manos.

Hay 8 personajes para elegir, cada uno con su figura en la mesa, su retrato y su tono de risa: Arlequín, Can Umbrío, Dama Sanguina, Duque Astado, Cuervo Ahorcado, Gárgola, Hidra Abisal y Fauce.

Antes de repartir, cada jugador apuesta «almas», que son fichas del juego y no dinero real. Quien gana la partida se lleva el bote. Al terminar, un reporte muestra posiciones, saldos y el resultado de cada mano.

## Con amigos

De 2 a 4 personas, cada una en su celular, para 21 y Golpe. Una persona crea la sala y comparte el código o el enlace; los asientos libres se pueden llenar con rivales automáticos.

La sala tiene chat escrito, con frases rápidas, y voz en vivo. Todos escuchan sin activar su micrófono. La voz viaja directa entre los equipos (WebRTC) y, si la red lo impide, pasa cifrada por el servicio de la sala con cerca de un segundo de retraso.

Los celulares se comunican por un servicio MQTT público, con mensajes cifrados usando el código de la sala. Quien crea la sala reparte las cartas, así que debe mantener el juego abierto.

## Ayuda

El botón **Fondo** alterna entre dos escenas: Abismo (la mesa bajo la luna eclipsada) y Ciudad (una ciudad en 3D, negra con trazos blancos).

El botón **Velocidad** cambia el ritmo de las jugadas: Tranquila, Normal o Rápida.

El botón **Consejo** marca la jugada recomendada y explica por qué.

## Tecnología

- Un solo archivo, `index.html`, con HTML, CSS y JavaScript sin frameworks ni compilación.
- Salas en línea con [MQTT.js](https://github.com/mqttjs/MQTT.js), que se carga solo al jugar con amigos.
- Ilustraciones en SVG y partículas en Canvas.
- Música, risas, truenos y aullidos generados con Web Audio API, sin archivos de sonido.
- Fuentes Pirata One y Alegreya Sans, cargadas desde Google Fonts.

## Uso local

Abre `index.html` en el navegador.
