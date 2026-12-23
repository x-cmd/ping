# Jitter, pérdida y la forma de la distribución

## Por qué no basta con la media

El tiempo medio de ida y vuelta te dice cuál es el retardo típico y nada sobre si el enlace es estable. Dos enlaces pueden promediar 5 ms y ofrecer experiencias completamente distintas: uno que entrega cada paquete en 5 ms y otro que alterna entre 1 ms y 9 ms.

La cifra que los distingue es el jitter, la distancia entre el mejor y el peor paquete. Para el trabajo interactivo (una shell, una llamada de voz, un juego, un terminal por SSH), el jitter suele ser peor que la latencia, porque las aplicaciones reaccionan a los cambios, no a las medias.

## La dispersión por sonda

Mínimo, media y máximo en las seis ubicaciones más lentas:

```text
https://x-cmd.com/draw?type=radar&t=evil&labels=Buffalo%20US%2CSpokane%20US%2CFalkenstein%20DE%2CNuremberg%20DE%2CRoubaix%20FR%2CJohannesburg%20ZA&series=min%3A12.022%2C8.403%2C5.615%2C4.005%2C3.891%2C2.08&series=avg%3A12.06%2C8.431%2C5.824%2C4.061%2C4.027%2C2.242&series=max%3A12.129%2C8.459%2C6.068%2C4.13%2C4.205%2C2.656&title=GlobalPing%20RTT%20spread%20by%20probe&unit=ms
```

<a href="https://x-cmd.com/draw?type=radar&t=evil&labels=Buffalo%20US%2CSpokane%20US%2CFalkenstein%20DE%2CNuremberg%20DE%2CRoubaix%20FR%2CJohannesburg%20ZA&series=min%3A12.022%2C8.403%2C5.615%2C4.005%2C3.891%2C2.08&series=avg%3A12.06%2C8.431%2C5.824%2C4.061%2C4.027%2C2.242&series=max%3A12.129%2C8.459%2C6.068%2C4.13%2C4.205%2C2.656&title=GlobalPing%20RTT%20spread%20by%20probe&unit=ms"><img src="https://x-cmd.com/draw?type=radar&t=evil&labels=Buffalo%20US%2CSpokane%20US%2CFalkenstein%20DE%2CNuremberg%20DE%2CRoubaix%20FR%2CJohannesburg%20ZA&series=min%3A12.022%2C8.403%2C5.615%2C4.005%2C3.891%2C2.08&series=avg%3A12.06%2C8.431%2C5.824%2C4.061%2C4.027%2C2.242&series=max%3A12.129%2C8.459%2C6.068%2C4.13%2C4.205%2C2.656&title=GlobalPing%20RTT%20spread%20by%20probe&unit=ms" width="780" alt="jitter-loss-and-the-shape-of"></a>

Una banda ancha significa que la ruta está perdiendo paquetes o encolándolos: el paquete que envías tarde no llega tarde porque haya crecido la distancia, sino porque se ha quedado esperando en un búfer. Una banda estrecha significa que la ruta está limpia.

## La distribución

```text
https://x-cmd.com/draw?type=bar&labels=%3C1ms%2C1-2ms%2C2-4ms%2C4-8ms%2C%3E%3D8ms&values=4%2C7%2C1%2C3%2C2&title=GlobalPing%20RTT%20distribution%20across%2017%20probes&unit=probes
```

<a href="https://x-cmd.com/draw?type=bar&labels=%3C1ms%2C1-2ms%2C2-4ms%2C4-8ms%2C%3E%3D8ms&values=4%2C7%2C1%2C3%2C2&title=GlobalPing%20RTT%20distribution%20across%2017%20probes&unit=probes"><img src="https://x-cmd.com/draw?type=bar&labels=%3C1ms%2C1-2ms%2C2-4ms%2C4-8ms%2C%3E%3D8ms&values=4%2C7%2C1%2C3%2C2&title=GlobalPing%20RTT%20distribution%20across%2017%20probes&unit=probes" width="780" alt="jitter-loss-and-the-shape-of"></a>

La forma contiene información que la media destruye. Once de las 17 sondas que responden quedan en 2 ms o menos, cuatro por debajo de 1 ms, así que más de la mitad de la flota está a menos de dos milisegundos. La distribución no se reparte de manera uniforme, sino que está sesgada a la derecha, con un grupo denso de baja latencia y una cola fina. Y solo dos sondas superan los 8 ms, ambas norteamericanas (Buffalo con 12.1 ms y Spokane con 8.4 ms). La cola son dos redes concretas, no una internet lenta.

## La sonda que no aparece en ninguno de estos gráficos

Una sonda tuvo un 100% de pérdida de paquetes. Está excluida de las medias anteriores y es el dato más interesante de la medición.

La pérdida silenciosa es el modo de fallo ante el que una media es estructuralmente ciega. Un host caído rechaza las conexiones y aparece en todas partes como un cero. Un host que descarta paquetes en silencio le parece normal a una media: aporta una cifra algo alta o, como en este caso, no aporta nada en absoluto porque nunca llegó a responder. Si solo vigilas `avg`, nunca te enteras de la diferencia.

Por eso Globalping devuelve `stats.loss` junto a `stats.avg`, y por eso cualquier medición de alcanzabilidad seria trata la pérdida como una serie propia en lugar de diluirla en una media.

## Las sondas con menor latencia

```text
https://x-cmd.com/draw?type=line&labels=Tokyo%2CSingapore%2CFrankfurt%2CLagos%2CSydney%2CMontreal%2CKansas%20City&series=RTT%3A1.319%2C1.305%2C0.876%2C1.093%2C1.303%2C0.746%2C0.859&title=GlobalPing%20lowest-latency%20probes&unit=ms
```

<a href="https://x-cmd.com/draw?type=line&labels=Tokyo%2CSingapore%2CFrankfurt%2CLagos%2CSydney%2CMontreal%2CKansas%20City&series=RTT%3A1.319%2C1.305%2C0.876%2C1.093%2C1.303%2C0.746%2C0.859&title=GlobalPing%20lowest-latency%20probes&unit=ms"><img src="https://x-cmd.com/draw?type=line&labels=Tokyo%2CSingapore%2CFrankfurt%2CLagos%2CSydney%2CMontreal%2CKansas%20City&series=RTT%3A1.319%2C1.305%2C0.876%2C1.093%2C1.303%2C0.746%2C0.859&title=GlobalPing%20lowest-latency%20probes&unit=ms" width="780" alt="jitter-loss-and-the-shape-of"></a>

## Qué hace un operador con esto

Una media alta con una banda estrecha significa que la ruta es larga pero limpia, y la solución es otra ruta: otro proveedor, otro PoP. Una media baja con una banda ancha significa que la ruta es corta pero está congestionada, y la solución es más capacidad, no cambiar el enrutamiento. Una sonda con un 100% de pérdida no es en absoluto un problema de rendimiento, sino de alcanzabilidad, y va a otra cola de incidencias.

## Salvedades

Una sola medición, del 2026-10-29. La congestión depende de la hora del día y este fue un único momento de la jornada. La división en bandas responde a los límites que hemos elegido nosotros (`<1`, `1–2`, `2–4`, `4–8`, `>=8` ms), no a algo que dicten los datos; con más sondas, las bandas deberían salir de los cuantiles observados. Y la sonda con un 100% de pérdida es una única observación, que podría deberse a una caída real, a un problema en el lado de la sonda o al filtrado de ICMP.

> Para reproducirlo: la misma medición que en la página anterior; agrupa `results[].result.stats.avg` en bandas y consulta `results[].result.stats.loss` para ver la tasa de pérdida de paquetes.
