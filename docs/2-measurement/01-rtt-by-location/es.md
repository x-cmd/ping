# Tiempo de ida y vuelta, por sonda

## La medición

18 sondas, 4 paquetes cada una, contra `1.1.1.1`, ordenadas de la más lenta a la más rápida.

```text
https://x-cmd.com/draw?type=hbar&labels=Buffalo%20US%2CSpokane%20US%2CFalkenstein%20DE%2CNuremberg%20DE%2CRoubaix%20FR%2CJohannesburg%20ZA%2CMumbai%20IN%2CLos%20Angeles%20US%2CHelsinki%20FI%2CTokyo%20JP%2CSingapore%20SG%2CSydney%20AU%2CLagos%20NG%2CFrankfurt%20DE%2CKansas%20City%20US%2CSao%20Paulo%20BR%2CMontreal%20CA&values=12.06%2C8.431%2C5.824%2C4.061%2C4.027%2C2.242%2C1.653%2C1.41%2C1.401%2C1.319%2C1.305%2C1.303%2C1.093%2C0.876%2C0.859%2C0.851%2C0.746&title=GlobalPing%3A%20RTT%20to%201.1.1.1%20from%2018%20probes&unit=ms
```

<a href="https://x-cmd.com/draw?type=hbar&labels=Buffalo%20US%2CSpokane%20US%2CFalkenstein%20DE%2CNuremberg%20DE%2CRoubaix%20FR%2CJohannesburg%20ZA%2CMumbai%20IN%2CLos%20Angeles%20US%2CHelsinki%20FI%2CTokyo%20JP%2CSingapore%20SG%2CSydney%20AU%2CLagos%20NG%2CFrankfurt%20DE%2CKansas%20City%20US%2CSao%20Paulo%20BR%2CMontreal%20CA&values=12.06%2C8.431%2C5.824%2C4.061%2C4.027%2C2.242%2C1.653%2C1.41%2C1.401%2C1.319%2C1.305%2C1.303%2C1.093%2C0.876%2C0.859%2C0.851%2C0.746&title=GlobalPing%3A%20RTT%20to%201.1.1.1%20from%2018%20probes&unit=ms"><img src="https://x-cmd.com/draw?type=hbar&labels=Buffalo%20US%2CSpokane%20US%2CFalkenstein%20DE%2CNuremberg%20DE%2CRoubaix%20FR%2CJohannesburg%20ZA%2CMumbai%20IN%2CLos%20Angeles%20US%2CHelsinki%20FI%2CTokyo%20JP%2CSingapore%20SG%2CSydney%20AU%2CLagos%20NG%2CFrankfurt%20DE%2CKansas%20City%20US%2CSao%20Paulo%20BR%2CMontreal%20CA&values=12.06%2C8.431%2C5.824%2C4.061%2C4.027%2C2.242%2C1.653%2C1.41%2C1.401%2C1.319%2C1.305%2C1.303%2C1.093%2C0.876%2C0.859%2C0.851%2C0.746&title=GlobalPing%3A%20RTT%20to%201.1.1.1%20from%2018%20probes&unit=ms" width="780" alt="round-trip-time-by-probe"></a>

## Por qué 1.1.1.1 es un caso especial

`1.1.1.1` es **anycast**: la misma dirección se anuncia desde cientos de puntos de la red global, y el sistema de enrutamiento dirige tu tráfico hacia el anuncio al que tu red llegue primero. No existe «el servidor», uno solo. El punto de Cloudflare que te responde es el que tu proveedor tenga más cerca.

Así que este gráfico no mide la distancia a un servidor. Mide la distancia al punto de Cloudflare más cercano, vista a través de la red de cada sonda. El destino es una constante; la respuesta, no.

## Cómo leer el gráfico

El suelo está en torno a 1 ms, y muchos lugares se sitúan en él. Tokio (Oracle), Singapur (LeaseWeb), Fráncfort, São Paulo, Kansas City, Montreal y Lagos responden todos en aproximadamente un milisegundo, lo que en la práctica significa estar a unos cien kilómetros o menos de un punto de Cloudflare, en una red que tiene peering con él. La luz en la fibra recorre unos 200 km por milisegundo, así que un tiempo de ida y vuelta de 1 ms equivale a un trayecto de ida de unos 100 km.

Búfalo (HostPapa), con 12,1 ms, es el valor atípico, casi diez veces el de Tokio. Esta es la clase de problema que una medición desde una única ubicación no puede ver: desde Fráncfort el servicio parece impecable, desde Búfalo parece roto, y ambas cosas son ciertas en el mismo instante.

La geografía tampoco lo explica. Falkenstein y Núremberg (Hetzner, netcup) están entre 4 y 6 ms, mientras que Fráncfort, a un par de cientos de kilómetros, está por debajo de 1 ms. Si la distancia determinara las cifras, esas tres ciudades alemanas aparecerían juntas. No es así, y la brecha entre ellas se debe al peering: qué redes tienen rutas directas con cuáles, y cuáles tienen que entregar el tráfico a través del backbone de otro.

Esa es la lección práctica. La distancia entre un usuario y un servicio no es un dato geográfico. Es un dato sobre redes, y se decide mediante acuerdos que los usuarios nunca ven. Una tabla de latencias es un mapa de esos acuerdos.

## Qué significa para quien está siendo medido

Si estás en una red como la de Búfalo, no hay ajuste local que valga. El propio camino es largo y la solución está en manos de quien lo controla. Si estás en una red como la de Tokio, el servicio está prácticamente a la puerta de tu casa, y cualquier empeoramiento que veas es local y no global. Y si estás en una de las redes intermedias, la pregunta interesante pasa a ser quién es el upstream de tu proveedor para este destino y si esa es la ruta más corta que tiene. El gráfico no puede responderla, pero te obliga a planteártela.

## Salvedades

Cuatro paquetes, un solo momento. La clasificación es estable; las cifras individuales varían unas décimas de milisegundo de una ejecución a otra. Además, la ubicación de las sondas no es la ubicación de los clientes: una sonda en un centro de datos de Oracle no es un usuario residencial del mismo ISP. Y la medición usa ICMP, al que muchas redes dan menos prioridad que a TCP, así que es mejor interpretar los valores absolutos comparándolos entre sí y no como la latencia que verá tu aplicación.

> Para reproducirlo: `POST https://api.globalping.io/v1/measurements` con `{"type":"ping","target":"1.1.1.1","limit":18,"measurementOptions":{"packets":4}}`; después, consulta periódicamente `GET /v1/measurements/{id}` y toma `results[].result.stats.avg` para cada `results[].probe.location`.
