# Tempo de ida e volta, por sonda

## A medição

18 sondas, 4 pacotes cada, contra `1.1.1.1`, ordenadas da mais lenta para a mais rápida.

```text
https://x-cmd.com/draw?type=hbar&labels=Buffalo%20US%2CSpokane%20US%2CFalkenstein%20DE%2CNuremberg%20DE%2CRoubaix%20FR%2CJohannesburg%20ZA%2CMumbai%20IN%2CLos%20Angeles%20US%2CHelsinki%20FI%2CTokyo%20JP%2CSingapore%20SG%2CSydney%20AU%2CLagos%20NG%2CFrankfurt%20DE%2CKansas%20City%20US%2CSao%20Paulo%20BR%2CMontreal%20CA&values=12.06%2C8.431%2C5.824%2C4.061%2C4.027%2C2.242%2C1.653%2C1.41%2C1.401%2C1.319%2C1.305%2C1.303%2C1.093%2C0.876%2C0.859%2C0.851%2C0.746&title=GlobalPing%3A%20RTT%20to%201.1.1.1%20from%2018%20probes&unit=ms
```

<a href="https://x-cmd.com/draw?type=hbar&labels=Buffalo%20US%2CSpokane%20US%2CFalkenstein%20DE%2CNuremberg%20DE%2CRoubaix%20FR%2CJohannesburg%20ZA%2CMumbai%20IN%2CLos%20Angeles%20US%2CHelsinki%20FI%2CTokyo%20JP%2CSingapore%20SG%2CSydney%20AU%2CLagos%20NG%2CFrankfurt%20DE%2CKansas%20City%20US%2CSao%20Paulo%20BR%2CMontreal%20CA&values=12.06%2C8.431%2C5.824%2C4.061%2C4.027%2C2.242%2C1.653%2C1.41%2C1.401%2C1.319%2C1.305%2C1.303%2C1.093%2C0.876%2C0.859%2C0.851%2C0.746&title=GlobalPing%3A%20RTT%20to%201.1.1.1%20from%2018%20probes&unit=ms"><img src="https://x-cmd.com/draw?type=hbar&labels=Buffalo%20US%2CSpokane%20US%2CFalkenstein%20DE%2CNuremberg%20DE%2CRoubaix%20FR%2CJohannesburg%20ZA%2CMumbai%20IN%2CLos%20Angeles%20US%2CHelsinki%20FI%2CTokyo%20JP%2CSingapore%20SG%2CSydney%20AU%2CLagos%20NG%2CFrankfurt%20DE%2CKansas%20City%20US%2CSao%20Paulo%20BR%2CMontreal%20CA&values=12.06%2C8.431%2C5.824%2C4.061%2C4.027%2C2.242%2C1.653%2C1.41%2C1.401%2C1.319%2C1.305%2C1.303%2C1.093%2C0.876%2C0.859%2C0.851%2C0.746&title=GlobalPing%3A%20RTT%20to%201.1.1.1%20from%2018%20probes&unit=ms" width="780" alt="round-trip-time-by-probe"></a>

## Por que o 1.1.1.1 é um caso especial

O `1.1.1.1` é **anycast**: o mesmo endereço é anunciado a partir de centenas de pontos da rede global, e o sistema de roteamento direciona seu tráfego para o anúncio que a sua rede alcançar primeiro. Não existe um único "o servidor". O ponto da Cloudflare que responde a você é aquele do qual o seu provedor por acaso está mais perto.

Portanto, este gráfico não está medindo a distância até um servidor. Está medindo a distância até o ponto mais próximo da Cloudflare, vista pela rede de cada sonda. O alvo é uma constante; a resposta, não.

## Como ler o gráfico

O piso é de cerca de 1 ms, e muitos lugares estão nele. Tóquio (Oracle), Singapura (LeaseWeb), Frankfurt, São Paulo, Kansas City, Montreal e Lagos respondem todos em aproximadamente um milissegundo, o que na prática significa estar a cerca de cem quilômetros de um ponto da Cloudflare, numa rede que faz peering com ela. A luz na fibra percorre cerca de 200 km por milissegundo, então uma ida e volta de 1 ms equivale a um caminho de uns 100 km em cada sentido.

Buffalo (HostPapa), com 12,1 ms, é o ponto fora da curva, quase dez vezes Tóquio. Este é o formato de um problema que uma medição feita de um único local não consegue enxergar: visto de Frankfurt, o serviço parece impecável; visto de Buffalo, parece quebrado, e as duas coisas são verdade no mesmo instante.

A geografia também não explica. Falkenstein e Nuremberg (Hetzner, netcup) ficam entre 4 e 6 ms, enquanto Frankfurt, a algumas centenas de quilômetros, está abaixo de 1 ms. Se a distância determinasse os números, essas três cidades alemãs estariam juntas. Não estão, e a diferença entre elas é o peering: quais redes têm rotas diretas para quais, e quais precisam passar o tráfego pelo backbone de terceiros.

Essa é a lição prática. A distância entre um usuário e um serviço não é um fato geográfico. É um fato sobre redes, decidido por acordos que os usuários nunca veem. Uma tabela de latência é um mapa desses acordos.

## O que isso significa para quem está sendo medido

Se você está numa rede como a de Buffalo, nenhum ajuste local adianta. O próprio caminho é longo, e a correção cabe a quem o controla. Se você está numa rede como a de Tóquio, o serviço está praticamente na sua porta, e qualquer regressão que você observar é local, não global. E se você está numa das redes intermediárias, a pergunta interessante passa a ser quem é o upstream do seu provedor para este destino e se essa é a rota mais curta que ele tem. O gráfico não responde a isso, mas faz você perguntar.

## Ressalvas

Quatro pacotes, um único momento. A classificação é estável; os valores individuais variam alguns décimos de milissegundo entre execuções. A localização das sondas também não é a localização dos clientes: uma sonda num datacenter da Oracle não é um usuário residencial no mesmo ISP. E a medição é feita com ICMP, que muitas redes priorizam menos do que o TCP, por isso é melhor ler os valores absolutos comparando-os entre si, e não como a latência que a sua aplicação vai ver.

> Para reproduzir: `POST https://api.globalping.io/v1/measurements` com `{"type":"ping","target":"1.1.1.1","limit":18,"measurementOptions":{"packets":4}}`, depois consulte `GET /v1/measurements/{id}` periodicamente e pegue `results[].result.stats.avg` para cada `results[].probe.location`.
