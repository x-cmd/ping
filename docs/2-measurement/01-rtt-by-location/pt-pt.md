# Tempo de ida e volta, por sonda

## A medição

18 sondas, 4 pacotes cada, contra `1.1.1.1`, ordenadas da mais lenta para a mais rápida.

```text
https://x-cmd.com/draw?type=hbar&labels=Buffalo%20US%2CSpokane%20US%2CFalkenstein%20DE%2CNuremberg%20DE%2CRoubaix%20FR%2CJohannesburg%20ZA%2CMumbai%20IN%2CLos%20Angeles%20US%2CHelsinki%20FI%2CTokyo%20JP%2CSingapore%20SG%2CSydney%20AU%2CLagos%20NG%2CFrankfurt%20DE%2CKansas%20City%20US%2CSao%20Paulo%20BR%2CMontreal%20CA&values=12.06%2C8.431%2C5.824%2C4.061%2C4.027%2C2.242%2C1.653%2C1.41%2C1.401%2C1.319%2C1.305%2C1.303%2C1.093%2C0.876%2C0.859%2C0.851%2C0.746&title=GlobalPing%3A%20RTT%20to%201.1.1.1%20from%2018%20probes&unit=ms
```

<a href="https://x-cmd.com/draw?type=hbar&labels=Buffalo%20US%2CSpokane%20US%2CFalkenstein%20DE%2CNuremberg%20DE%2CRoubaix%20FR%2CJohannesburg%20ZA%2CMumbai%20IN%2CLos%20Angeles%20US%2CHelsinki%20FI%2CTokyo%20JP%2CSingapore%20SG%2CSydney%20AU%2CLagos%20NG%2CFrankfurt%20DE%2CKansas%20City%20US%2CSao%20Paulo%20BR%2CMontreal%20CA&values=12.06%2C8.431%2C5.824%2C4.061%2C4.027%2C2.242%2C1.653%2C1.41%2C1.401%2C1.319%2C1.305%2C1.303%2C1.093%2C0.876%2C0.859%2C0.851%2C0.746&title=GlobalPing%3A%20RTT%20to%201.1.1.1%20from%2018%20probes&unit=ms"><img src="https://x-cmd.com/draw?type=hbar&labels=Buffalo%20US%2CSpokane%20US%2CFalkenstein%20DE%2CNuremberg%20DE%2CRoubaix%20FR%2CJohannesburg%20ZA%2CMumbai%20IN%2CLos%20Angeles%20US%2CHelsinki%20FI%2CTokyo%20JP%2CSingapore%20SG%2CSydney%20AU%2CLagos%20NG%2CFrankfurt%20DE%2CKansas%20City%20US%2CSao%20Paulo%20BR%2CMontreal%20CA&values=12.06%2C8.431%2C5.824%2C4.061%2C4.027%2C2.242%2C1.653%2C1.41%2C1.401%2C1.319%2C1.305%2C1.303%2C1.093%2C0.876%2C0.859%2C0.851%2C0.746&title=GlobalPing%3A%20RTT%20to%201.1.1.1%20from%2018%20probes&unit=ms" width="780" alt="round-trip-time-by-probe"></a>

## Porque é que o 1.1.1.1 é um caso especial

O `1.1.1.1` é **anycast**: o mesmo endereço é anunciado a partir de centenas de pontos da rede mundial, e o sistema de encaminhamento conduz o teu tráfego para o anúncio que a tua rede alcançar primeiro. Não existe «o servidor», no singular. O ponto da Cloudflare que te responde é aquele de que o teu fornecedor estiver mais próximo.

Por isso, este gráfico não está a medir a distância até um servidor. Está a medir a distância até ao ponto da Cloudflare mais próximo, vista através da rede de cada sonda. O alvo é constante; a resposta não.

## Como ler o gráfico

O mínimo ronda 1 ms, e há muitos locais encostados a ele. Tóquio (Oracle), Singapura (LeaseWeb), Frankfurt, São Paulo, Kansas City, Montreal e Lagos respondem todos em cerca de um milissegundo, o que na prática significa estar a menos de uma centena de quilómetros de um ponto da Cloudflare, numa rede com peering com ele. A luz na fibra percorre cerca de 200 km por milissegundo, pelo que um tempo de ida e volta de 1 ms corresponde a um percurso de cerca de 100 km em cada sentido.

Buffalo (HostPapa), com 12,1 ms, é o valor atípico, quase dez vezes o de Tóquio. É este o tipo de problema que uma medição feita a partir de um único local não consegue ver: a partir de Frankfurt o serviço parece irrepreensível, a partir de Buffalo parece avariado, e ambas as coisas são verdade no mesmo instante.

A geografia também não o explica. Falkenstein e Nuremberga (Hetzner, netcup) ficam entre 4 e 6 ms, enquanto Frankfurt, a umas duas centenas de quilómetros, está abaixo de 1 ms. Se fosse a distância a ditar os números, essas três cidades alemãs apareceriam juntas. Não aparecem, e o que as separa é o peering: que redes têm rotas diretas para quais, e quais têm de fazer passar o tráfego pelo backbone de terceiros.

Essa é a lição prática. A distância entre um utilizador e um serviço não é um facto geográfico. É um facto sobre redes, e é decidida por acordos que os utilizadores nunca veem. Uma tabela de latências é um mapa desses acordos.

## O que significa para quem está a ser medido

Se estás numa rede como a de Buffalo, não há afinação local que te valha. O próprio caminho é longo e a solução está nas mãos de quem o controla. Se estás numa rede como a de Tóquio, o serviço está praticamente à tua porta, e qualquer regressão que notes é local e não global. E se estás numa das redes intermédias, a pergunta interessante passa a ser qual é o operador a montante do teu fornecedor para este destino e se essa é a rota mais curta de que dispõem. O gráfico não consegue responder a isso, mas obriga-te a perguntar.

## Ressalvas

Quatro pacotes, um só momento. A ordenação é estável; os valores individuais variam algumas décimas de milissegundo entre execuções. A localização das sondas também não é a localização dos clientes: uma sonda num centro de dados da Oracle não é um utilizador residencial do mesmo ISP. Além disso, a medição é feita por ICMP, ao qual muitas redes dão menos prioridade do que ao TCP, pelo que é preferível ler os valores absolutos comparando-os entre si, e não como a latência que a tua aplicação vai sentir.

> Para reproduzir: `POST https://api.globalping.io/v1/measurements` com `{"type":"ping","target":"1.1.1.1","limit":18,"measurementOptions":{"packets":4}}`, depois consulta periodicamente `GET /v1/measurements/{id}` e recolhe `results[].result.stats.avg` para cada `results[].probe.location`.
