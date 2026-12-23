# Por qué un solo ping no basta

## La pregunta que responde esta página

Ejecutas `ping example.com` y obtienes un número. Parece una propiedad del destino, como si «example.com está a 30 ms» fuera un dato sobre example.com. No lo es. Es un dato sobre el camino entre tú y el destino, y sobre exactamente uno de los millones de caminos que existen.

El tiempo de ida y vuelta es una suma. Cada router que recibe tu paquete y lo reenvía añade su propio tiempo de procesamiento, cada tramo de fibra aporta su tiempo de propagación, y la respuesta vuelve por la misma vía y suma otra vez las mismas contribuciones. Lo que obtienes es un solo número que representa una cadena de decenas de dispositivos y miles de kilómetros. Una cadena distinta daría un número distinto.

Esto importa más de lo que parece, porque el error es habitual. Cuando un servicio va lento, el instinto es comprobarlo desde otro sitio. Pero si resulta que tu propio camino es el malo, cada comprobación que hagas desde la misma mesa te seguirá contando la misma mentira tranquilizadora. La medición está sesgada hacia tu ubicación, y el sesgo permanece invisible hasta que te mueves.

## Qué cambia con una red de sondas

[Globalping](https://globalping.io) es una red voluntaria de sondas de medición alojadas en centros de datos y redes residenciales de todo el mundo. Envías un destino, la red ejecuta la medición desde decenas de puntos de observación a la vez y te devuelve resultados estructurados: un registro por sonda, con tiempos de ida y vuelta, pérdida de paquetes y coordenadas.

Lo que ganas no son más datos. Es un cambio en aquello de lo que los datos son una muestra. Un ping desde tu mesa toma como muestra un camino entre muchos. Un ping desde dieciocho sondas en catorce países toma una muestra de la distribución de caminos, y una distribución te muestra cosas que una sola muestra, por su propia naturaleza, no puede mostrar:

- Qué ubicaciones están lejos y cuáles cerca, lo que a menudo dice más de las redes que de los países
- Cuánto varían los números dentro de una misma ubicación, ya que cuatro sondas con 4.1, 4.2, 4.3 y 15.9 ms no son la misma situación que cuatro sondas con 4.1, 4.2, 4.3 y 4.4 ms
- Si se está ignorando por completo a alguien, ya que una sonda con un 100 % de pérdida de paquetes no aporta nada a ninguna media

## La medición en la que se basan estas páginas

Todo lo que aparece en esta sección procede de una única medición, tomada el **2026-10-29**: `ping 1.1.1.1`, **18 sondas en 6 continentes y 14 países**, **4 paquetes cada una**. El destino es deliberadamente una dirección anycast, lo que lo convierte en un buen caso de estudio, como explica la página siguiente.

Una sonda (netcup, Núremberg) tuvo un 100 % de pérdida de paquetes y queda excluida de todas las medias que se muestran. Se excluye porque no tendría sentido promediar un nodo que nunca respondió.

> CLI: `x ping` — consulta [x-cmd.com/mod/ping](https://x-cmd.com/mod/ping) La CLI oficial de Globalping se distribuye como `x globalping` Datos: [api.globalping.io/v1/probes](https://api.globalping.io/v1/probes) · [api.globalping.io/v1/measurements](https://api.globalping.io/v1/measurements)

## Lo que esto no es

Hay dos salvedades que se aplican a todo lo que viene a continuación, así que conviene tenerlas presentes.

Las sondas son una muestra de conveniencia, no una muestra aleatoria. Las mantienen voluntarios, así que se concentran donde el alojamiento es barato, sobre todo en centros de datos. Eso inclina el panorama hacia las redes bien conectadas, y un país sin ninguna sonda voluntaria no aparece como inalcanzable, sino como no medido.

Cuatro paquetes son una muestra pequeña de un solo momento. Bastan para distinguir 1 ms de 12 ms. No bastan para caracterizar el comportamiento de un enlace a lo largo de un día. Trata cada número que veas aquí como una instantánea del 2026-10-29, y vuelve a medir antes de sacar conclusiones sobre cualquier cosa que importe.
