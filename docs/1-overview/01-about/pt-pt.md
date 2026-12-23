# Porque um só ping não chega

## A pergunta a que esta página responde

Executa `ping example.com` e obténs um número. Parece uma propriedade do destino, como se "example.com está a 30 ms" fosse um facto sobre example.com. Não é. É um facto sobre o caminho entre ti e o destino, e é um facto sobre exatamente um caminho entre os milhões que existem.

Um tempo de ida e volta é uma soma. Cada router que recebe o teu pacote e o reencaminha acrescenta o seu próprio tempo de processamento, cada segmento de fibra contribui com o seu tempo de propagação, e a resposta regressa da mesma forma e volta a somar as mesmas parcelas. O que obténs é um único número a representar uma cadeia de dezenas de dispositivos e milhares de quilómetros. Uma cadeia diferente daria um número diferente.

Isto tem mais importância do que parece, porque o erro é comum. Quando um serviço está lento, o instinto é verificá-lo a partir de outro sítio. Mas se calhar de o teu próprio caminho ser o mau, todas as verificações que fizeres a partir da mesma secretária continuam a contar-te a mesma mentira tranquilizadora. A medição é enviesada pela tua localização, e o enviesamento permanece invisível até te mudares.

## O que muda com uma rede de sondas

A [Globalping](https://globalping.io) é uma rede voluntária de sondas de medição alojadas em centros de dados e redes residenciais em todo o mundo. Submetes um destino, ela executa a medição a partir de dezenas de pontos de observação em simultâneo e devolve resultados estruturados: um registo por sonda, com tempos de ida e volta, perda de pacotes e coordenadas.

O ganho não são mais dados. É uma mudança naquilo de que os dados são uma amostra. Um ping a partir da tua secretária amostra um caminho entre muitos. Um ping a partir de dezoito sondas em catorze países amostra a distribuição dos caminhos, e uma distribuição mostra-te coisas que uma única amostra é estruturalmente incapaz de mostrar:

- Que locais estão longe e quais estão perto, o que muitas vezes é um facto sobre redes e não sobre países
- Quanto variam os números dentro de um mesmo local, já que quatro sondas a 4,1, 4,2, 4,3 e 15,9 ms são uma situação diferente de quatro sondas a 4,1, 4,2, 4,3 e 4,4 ms
- Se alguém está a ser completamente ignorado, já que uma sonda com 100% de perda de pacotes não contribui com nada para qualquer média

## A medição por trás destas páginas

Tudo nesta secção provém de uma única medição, feita em **2026-10-29**: `ping 1.1.1.1`, **18 sondas em 6 continentes e 14 países**, **4 pacotes cada**. O destino é deliberadamente um endereço anycast, o que o torna um bom objeto de estudo, como explica a página seguinte.

Uma sonda (netcup, Nuremberga) teve 100% de perda de pacotes e é excluída de todas as médias apresentadas. É excluída porque calcular uma média com um nó que nunca respondeu não significaria nada.

> CLI: `x ping` — consulta [x-cmd.com/mod/ping](https://x-cmd.com/mod/ping) A CLI oficial da Globalping é disponibilizada como `x globalping` Dados: [api.globalping.io/v1/probes](https://api.globalping.io/v1/probes) · [api.globalping.io/v1/measurements](https://api.globalping.io/v1/measurements)

## O que isto não é

Há duas ressalvas que se aplicam a tudo o que se segue, por isso convém tê-las presentes.

As sondas são uma amostra de conveniência, não uma amostra aleatória. São mantidas por voluntários, pelo que se concentram onde o alojamento é barato, sobretudo em centros de dados. Isso inclina o retrato a favor das redes bem ligadas, e um país sem nenhuma sonda voluntária não aparece como inacessível; aparece como não medido.

Quatro pacotes são uma pequena amostra de um único momento. Chegam para distinguir 1 ms de 12 ms. Não chegam para caracterizar o comportamento de uma ligação ao longo de um dia. Trata cada número aqui apresentado como um instantâneo de 2026-10-29 e volta a medir antes de tirares conclusões sobre algo que seja importante.
