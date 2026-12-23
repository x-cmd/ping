# Por que um único ping não basta

## A pergunta que esta página responde

Rode `ping example.com` e você recebe um número. Parece uma propriedade do destino, como se "example.com está a 30 ms" fosse um fato sobre example.com. Não é. É um fato sobre o caminho entre você e o destino, e é um fato sobre exatamente um caminho entre os milhões que existem.

O tempo de ida e volta é uma soma. Cada roteador que recebe seu pacote e o encaminha acrescenta o próprio tempo de processamento, cada trecho de fibra contribui com seu tempo de propagação, e a resposta volta pelo mesmo caminho e acrescenta as mesmas parcelas outra vez. O que você obtém é um único número representando uma cadeia de dezenas de equipamentos e milhares de quilômetros. Uma cadeia diferente daria um número diferente.

Isso importa mais do que parece, porque o erro é comum. Quando um serviço está lento, o instinto é verificá-lo a partir de outro lugar. Mas, se justamente o seu caminho for o ruim, toda verificação feita da mesma mesa continua contando a mesma mentira reconfortante. A medição é enviesada pela sua localização, e o viés permanece invisível até você mudar de lugar.

## O que uma rede de probes muda

A [Globalping](https://globalping.io) é uma rede voluntária de probes de medição hospedados em datacenters e redes residenciais no mundo todo. Você informa um destino, ela executa a medição a partir de dezenas de pontos de observação ao mesmo tempo e devolve resultados estruturados: um registro por probe, com tempos de ida e volta, perda de pacotes e coordenadas.

O ganho não está em ter mais dados. Está em mudar aquilo de que os dados são uma amostra. Um ping da sua mesa amostra um caminho entre muitos. Um ping a partir de dezoito probes em quatorze países amostra a distribuição dos caminhos, e uma distribuição mostra coisas que uma única amostra é estruturalmente incapaz de mostrar:

- Quais locais estão longe e quais estão perto, o que muitas vezes é um fato sobre redes, e não sobre países
- Quanto os números variam dentro de um mesmo local, já que quatro probes em 4,1, 4,2, 4,3 e 15,9 ms são uma situação diferente de quatro probes em 4,1, 4,2, 4,3 e 4,4 ms
- Se alguém está sendo completamente ignorado, já que um probe com 100% de perda de pacotes não contribui em nada para média alguma

## A medição por trás destas páginas

Tudo nesta seção vem de uma única medição, feita em **2026-10-29**: `ping 1.1.1.1`, **18 probes em 6 continentes e 14 países**, **4 pacotes cada**. O destino é propositalmente um endereço anycast, o que o torna um bom objeto de estudo, como explica a próxima página.

Um probe (netcup, Nuremberg) teve 100% de perda de pacotes e foi excluído de todas as médias apresentadas. Ele foi excluído porque incluir na média um nó que nunca respondeu não teria significado algum.

> CLI: `x ping` — veja [x-cmd.com/mod/ping](https://x-cmd.com/mod/ping) A CLI oficial da Globalping é empacotada como `x globalping` Dados: [api.globalping.io/v1/probes](https://api.globalping.io/v1/probes) · [api.globalping.io/v1/measurements](https://api.globalping.io/v1/measurements)

## O que isto não é

Duas ressalvas valem para tudo o que vem a seguir, então convém tê-las em mente.

Os probes são uma amostra de conveniência, não uma amostra aleatória. São mantidos por voluntários e, por isso, se concentram onde a hospedagem é barata, principalmente em datacenters. Isso distorce o retrato em favor de redes bem conectadas, e um país sem nenhum probe voluntário não aparece como inalcançável; aparece como não medido.

Quatro pacotes são uma amostra pequena de um único momento. Bastam para distinguir 1 ms de 12 ms. Não bastam para caracterizar o comportamento de um link ao longo de um dia. Trate cada número aqui como um instantâneo de 2026-10-29 e meça de novo antes de tirar conclusões sobre qualquer coisa importante.
