# Jitter, perda e a forma da distribuição

## Porque é que uma média não basta

Um tempo de ida e volta médio indica o atraso típico e nada sobre a estabilidade da ligação. Duas ligações podem ter ambas uma média de 5 ms e proporcionar experiências completamente diferentes: uma que entrega todos os pacotes em 5 ms e outra que alterna entre 1 ms e 9 ms.

O número que as distingue é o jitter, a dispersão entre o melhor e o pior pacote. Em trabalho interativo, como uma shell, uma chamada de voz, um jogo ou um terminal por SSH, o jitter é muitas vezes pior do que a latência, porque as aplicações reagem às variações e não às médias.

## A dispersão por sonda

Mínimo, média e máximo, nas seis localizações mais lentas:

```text
https://x-cmd.com/draw?type=radar&t=evil&labels=Buffalo%20US%2CSpokane%20US%2CFalkenstein%20DE%2CNuremberg%20DE%2CRoubaix%20FR%2CJohannesburg%20ZA&series=min%3A12.022%2C8.403%2C5.615%2C4.005%2C3.891%2C2.08&series=avg%3A12.06%2C8.431%2C5.824%2C4.061%2C4.027%2C2.242&series=max%3A12.129%2C8.459%2C6.068%2C4.13%2C4.205%2C2.656&title=GlobalPing%20RTT%20spread%20by%20probe&unit=ms
```

<a href="https://x-cmd.com/draw?type=radar&t=evil&labels=Buffalo%20US%2CSpokane%20US%2CFalkenstein%20DE%2CNuremberg%20DE%2CRoubaix%20FR%2CJohannesburg%20ZA&series=min%3A12.022%2C8.403%2C5.615%2C4.005%2C3.891%2C2.08&series=avg%3A12.06%2C8.431%2C5.824%2C4.061%2C4.027%2C2.242&series=max%3A12.129%2C8.459%2C6.068%2C4.13%2C4.205%2C2.656&title=GlobalPing%20RTT%20spread%20by%20probe&unit=ms"><img src="https://x-cmd.com/draw?type=radar&t=evil&labels=Buffalo%20US%2CSpokane%20US%2CFalkenstein%20DE%2CNuremberg%20DE%2CRoubaix%20FR%2CJohannesburg%20ZA&series=min%3A12.022%2C8.403%2C5.615%2C4.005%2C3.891%2C2.08&series=avg%3A12.06%2C8.431%2C5.824%2C4.061%2C4.027%2C2.242&series=max%3A12.129%2C8.459%2C6.068%2C4.13%2C4.205%2C2.656&title=GlobalPing%20RTT%20spread%20by%20probe&unit=ms" width="780" alt="jitter-loss-and-the-shape-of"></a>

Uma banda larga significa um percurso que está a perder pacotes ou a colocá-los em fila: o pacote que chega tarde não se atrasa porque a distância aumentou, atrasa-se porque ficou parado num buffer. Uma banda estreita significa um percurso limpo.

## A distribuição

```text
https://x-cmd.com/draw?type=bar&labels=%3C1ms%2C1-2ms%2C2-4ms%2C4-8ms%2C%3E%3D8ms&values=4%2C7%2C1%2C3%2C2&title=GlobalPing%20RTT%20distribution%20across%2017%20probes&unit=probes
```

<a href="https://x-cmd.com/draw?type=bar&labels=%3C1ms%2C1-2ms%2C2-4ms%2C4-8ms%2C%3E%3D8ms&values=4%2C7%2C1%2C3%2C2&title=GlobalPing%20RTT%20distribution%20across%2017%20probes&unit=probes"><img src="https://x-cmd.com/draw?type=bar&labels=%3C1ms%2C1-2ms%2C2-4ms%2C4-8ms%2C%3E%3D8ms&values=4%2C7%2C1%2C3%2C2&title=GlobalPing%20RTT%20distribution%20across%2017%20probes&unit=probes" width="780" alt="jitter-loss-and-the-shape-of"></a>

A forma transporta informação que a média destrói. Onze das 17 sondas que responderam situam-se nos 2 ms ou abaixo, quatro abaixo de 1 ms, pelo que mais de metade da frota está dentro dos dois milissegundos. A distribuição é assimétrica à direita em vez de uniforme, com um aglomerado denso de baixa latência e uma cauda fina. E apenas duas sondas ficam acima de 8 ms, ambas norte-americanas (Buffalo com 12,1 ms, Spokane com 8,4 ms). A cauda são duas redes específicas, não uma internet lenta.

## A sonda que não aparece em nenhum destes gráficos

Uma sonda teve 100% de perda de pacotes. Está excluída das médias acima e é o ponto de dados mais interessante da medição.

A perda silenciosa é o modo de falha para o qual uma média é estruturalmente cega. Um host que está em baixo recusa ligações e aparece em todo o lado como zero. Um host que descarta pacotes em silêncio parece estar bem aos olhos de uma média: contribui com um número ligeiramente alto ou, neste caso, não contribui com nada, porque nunca respondeu. Se só acompanhares `avg`, nunca ficas a saber a diferença.

É por isso que a Globalping devolve `stats.loss` ao lado de `stats.avg`, e é por isso que qualquer medição séria de acessibilidade trata a perda como uma série própria, em vez de a diluir numa média.

## As sondas com menor latência

```text
https://x-cmd.com/draw?type=line&labels=Tokyo%2CSingapore%2CFrankfurt%2CLagos%2CSydney%2CMontreal%2CKansas%20City&series=RTT%3A1.319%2C1.305%2C0.876%2C1.093%2C1.303%2C0.746%2C0.859&title=GlobalPing%20lowest-latency%20probes&unit=ms
```

<a href="https://x-cmd.com/draw?type=line&labels=Tokyo%2CSingapore%2CFrankfurt%2CLagos%2CSydney%2CMontreal%2CKansas%20City&series=RTT%3A1.319%2C1.305%2C0.876%2C1.093%2C1.303%2C0.746%2C0.859&title=GlobalPing%20lowest-latency%20probes&unit=ms"><img src="https://x-cmd.com/draw?type=line&labels=Tokyo%2CSingapore%2CFrankfurt%2CLagos%2CSydney%2CMontreal%2CKansas%20City&series=RTT%3A1.319%2C1.305%2C0.876%2C1.093%2C1.303%2C0.746%2C0.859&title=GlobalPing%20lowest-latency%20probes&unit=ms" width="780" alt="jitter-loss-and-the-shape-of"></a>

## O que um operador faz com isto

Uma média alta com uma banda estreita significa que o percurso é longo mas limpo, e a solução é um percurso diferente: outro fornecedor, outro PoP. Uma média baixa com uma banda larga significa que o percurso é curto mas está congestionado, e a solução é capacidade e não encaminhamento. Uma sonda com 100% de perda não é de todo um problema de desempenho, mas sim de acessibilidade, e pertence a outra fila.

## Ressalvas

Uma única medição, 2026-10-29. O congestionamento depende da hora do dia e este foi um único momento do dia. A divisão em bandas resulta de limites escolhidos por nós (`<1`, `1–2`, `2–4`, `4–8`, `>=8` ms) e não de algo que os dados imponham; com mais sondas, as bandas deveriam vir dos quantis observados. E a sonda com 100% de perda é uma única observação, que pode ser uma interrupção real, um problema do lado da sonda ou filtragem de ICMP.

> Reproduzir: a mesma medição da página anterior; agrupa `results[].result.stats.avg` em bandas e lê `results[].result.stats.loss` para obter a taxa de perda de pacotes.
