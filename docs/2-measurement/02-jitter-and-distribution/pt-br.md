# Jitter, perda e o formato da distribuição

## Por que a média não basta

O tempo médio de ida e volta informa o atraso típico e nada sobre a estabilidade do link. Dois links podem ter a mesma média de 5 ms e oferecer experiências completamente diferentes: um que entrega todos os pacotes em 5 ms e outro que alterna entre 1 ms e 9 ms.

O número que os diferencia é o jitter, a distância entre o melhor e o pior pacote. Em usos interativos, como um shell, uma chamada de voz, um jogo ou um terminal via SSH, o jitter costuma ser pior que a latência, porque as aplicações reagem a variações, não a médias.

## A dispersão por probe

Mínimo, média e máximo nos seis locais mais lentos:

```text
https://x-cmd.com/draw?type=radar&t=evil&labels=Buffalo%20US%2CSpokane%20US%2CFalkenstein%20DE%2CNuremberg%20DE%2CRoubaix%20FR%2CJohannesburg%20ZA&series=min%3A12.022%2C8.403%2C5.615%2C4.005%2C3.891%2C2.08&series=avg%3A12.06%2C8.431%2C5.824%2C4.061%2C4.027%2C2.242&series=max%3A12.129%2C8.459%2C6.068%2C4.13%2C4.205%2C2.656&title=GlobalPing%20RTT%20spread%20by%20probe&unit=ms
```

<a href="https://x-cmd.com/draw?type=radar&t=evil&labels=Buffalo%20US%2CSpokane%20US%2CFalkenstein%20DE%2CNuremberg%20DE%2CRoubaix%20FR%2CJohannesburg%20ZA&series=min%3A12.022%2C8.403%2C5.615%2C4.005%2C3.891%2C2.08&series=avg%3A12.06%2C8.431%2C5.824%2C4.061%2C4.027%2C2.242&series=max%3A12.129%2C8.459%2C6.068%2C4.13%2C4.205%2C2.656&title=GlobalPing%20RTT%20spread%20by%20probe&unit=ms"><img src="https://x-cmd.com/draw?type=radar&t=evil&labels=Buffalo%20US%2CSpokane%20US%2CFalkenstein%20DE%2CNuremberg%20DE%2CRoubaix%20FR%2CJohannesburg%20ZA&series=min%3A12.022%2C8.403%2C5.615%2C4.005%2C3.891%2C2.08&series=avg%3A12.06%2C8.431%2C5.824%2C4.061%2C4.027%2C2.242&series=max%3A12.129%2C8.459%2C6.068%2C4.13%2C4.205%2C2.656&title=GlobalPing%20RTT%20spread%20by%20probe&unit=ms" width="780" alt="jitter-loss-and-the-shape-of"></a>

Uma faixa larga indica um caminho que está perdendo pacotes ou enfileirando-os: o pacote que chega atrasado não se atrasou porque a distância aumentou, mas porque ficou parado em um buffer. Uma faixa estreita indica um caminho limpo.

## A distribuição

```text
https://x-cmd.com/draw?type=bar&labels=%3C1ms%2C1-2ms%2C2-4ms%2C4-8ms%2C%3E%3D8ms&values=4%2C7%2C1%2C3%2C2&title=GlobalPing%20RTT%20distribution%20across%2017%20probes&unit=probes
```

<a href="https://x-cmd.com/draw?type=bar&labels=%3C1ms%2C1-2ms%2C2-4ms%2C4-8ms%2C%3E%3D8ms&values=4%2C7%2C1%2C3%2C2&title=GlobalPing%20RTT%20distribution%20across%2017%20probes&unit=probes"><img src="https://x-cmd.com/draw?type=bar&labels=%3C1ms%2C1-2ms%2C2-4ms%2C4-8ms%2C%3E%3D8ms&values=4%2C7%2C1%2C3%2C2&title=GlobalPing%20RTT%20distribution%20across%2017%20probes&unit=probes" width="780" alt="jitter-loss-and-the-shape-of"></a>

O formato carrega informações que a média destrói. Onze dos 17 probes que responderam ficam em 2 ms ou menos, quatro abaixo de 1 ms, ou seja, mais da metade da frota está dentro de dois milissegundos. A distribuição é assimétrica à direita, em vez de uniforme, com um agrupamento denso de baixa latência e uma cauda fina. E só dois probes ficam acima de 8 ms, ambos na América do Norte (Buffalo com 12,1 ms, Spokane com 8,4 ms). A cauda são duas redes específicas, não uma internet lenta.

## O probe que não aparece em nenhum destes gráficos

Um probe teve 100% de perda de pacotes. Ele foi excluído das médias acima e é o dado mais interessante da medição.

A perda silenciosa é o modo de falha para o qual a média é estruturalmente cega. Um host fora do ar recusa conexões e aparece em todo lugar como zero. Um host que descarta pacotes em silêncio parece normal para uma média: ele contribui com um número um pouco alto ou, neste caso, não contribui com nada, porque nunca respondeu. Se você acompanha apenas o `avg`, nunca vai saber a diferença.

É por isso que o Globalping retorna `stats.loss` ao lado de `stats.avg`, e é por isso que qualquer medição séria de alcançabilidade trata a perda como uma série própria, em vez de diluí-la em uma média.

## Os probes de menor latência

```text
https://x-cmd.com/draw?type=line&labels=Tokyo%2CSingapore%2CFrankfurt%2CLagos%2CSydney%2CMontreal%2CKansas%20City&series=RTT%3A1.319%2C1.305%2C0.876%2C1.093%2C1.303%2C0.746%2C0.859&title=GlobalPing%20lowest-latency%20probes&unit=ms
```

<a href="https://x-cmd.com/draw?type=line&labels=Tokyo%2CSingapore%2CFrankfurt%2CLagos%2CSydney%2CMontreal%2CKansas%20City&series=RTT%3A1.319%2C1.305%2C0.876%2C1.093%2C1.303%2C0.746%2C0.859&title=GlobalPing%20lowest-latency%20probes&unit=ms"><img src="https://x-cmd.com/draw?type=line&labels=Tokyo%2CSingapore%2CFrankfurt%2CLagos%2CSydney%2CMontreal%2CKansas%20City&series=RTT%3A1.319%2C1.305%2C0.876%2C1.093%2C1.303%2C0.746%2C0.859&title=GlobalPing%20lowest-latency%20probes&unit=ms" width="780" alt="jitter-loss-and-the-shape-of"></a>

## O que um operador faz com isso

Uma média alta com faixa estreita significa que o caminho é longo, mas limpo, e a solução é outro caminho: outro provedor, outro PoP. Uma média baixa com faixa larga significa que o caminho é curto, mas congestionado, e a solução é capacidade, não roteamento. Um probe com 100% de perda não é um problema de desempenho, e sim de alcançabilidade, e deve ir para outra fila.

## Ressalvas

Uma única medição, 2026-10-29. O congestionamento depende do horário, e este foi um único momento do dia. A divisão em faixas reflete os limites que escolhemos (`<1`, `1–2`, `2–4`, `4–8`, `>=8` ms), e não algo ditado pelos dados; com mais probes, as faixas deveriam vir dos quantis observados. E o probe com 100% de perda é uma única observação, que pode ser uma indisponibilidade real, um problema no próprio probe ou filtragem de ICMP.

> Para reproduzir: a mesma medição da página anterior; agrupe `results[].result.stats.avg` em faixas e leia `results[].result.stats.loss` para obter a taxa de perda de pacotes.
