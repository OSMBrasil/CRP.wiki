Fora do Brasil o conceito de CEP é conhecido como Postal Code. Já faz algum tempo que são elencados argumentos [para se substituir o CEP](https://github.com/OSMBrasil/CRP/blob/master/substituir-CEP.md). A seguir algumas referências elencam os seus.

## Clemens 2016 

Em ["Comparative Evaluation of Alternative Addressing Schemes"](https://www.thinkmind.org/download.php?articleid=geoprocessing_2016_7_10_30119), K.  Clemens avaliou quatro *"esquemas alternativos de endereçamento"*,  os quais considera como tecnologias desenvolvidas para se expressar o endereço de forma a *"ser flexível e amigável, enquanto ao mesmo tempo inequívoca e processável de forma automatizada"*. Comparou todos com  as coordenadas de latitude e longitude do WGS84, que é também um esquema de endereçamento em si.  Num experimento com usuários humanos verificou quão amigáveis os vários esquemas podem ser, e quais classes
de erros que os usuários cometem a cada esquema. 

Por essa razão, os esquemas de endereçamento alternativo (AAS) são
desenvolvidos, que se esforçam para fornecer ambos: Endereços que são fáceis compreender e lembrar de um humano, enquanto também não-ambíguo e simples de processar para um computador. Contudo, enquanto os códigos de CEP cresceram naturalmente conforme necessário, os AAS já existem a priori, independente da demanda.

Na visão do autor, e adaptando para a noção brasileira de CEP, as principais diferenças (entre CEP e Geohash), merecedoras de destaque, são:

1. Em vez de pontos no globo, um CEP específico pode representar um logradouro específico. O CEP de uma
casa  permaneceria válido se a casa for demolida e reconstruída em outro ponto do mesmo logradouro. AAS, em vez disso, referênciam pontos específicos, de modo a casa depois da reconstrução exigiria um novo código de AAS.

2. Pontos de referência  no globo, representados por AAS, podem ser até mesmo pontos sobre o oceano, em águas abertas. Já um CEP válido só pode referenciar áreas relevantes. Um AAS perfeitamente válido pode referenciar qualquer ponto da Terra.

3. O códigos de CEP são resolvidos em um grau variável de precisão, conforme a demanda. Nos centros urbanos, onde existe alta densidade de lotes, ou seja, muitas entidades uma pequena área,  um CEP vai estar relacionado a esta área pequena &mdash; são várias entidades naturalmente, mas em alguns casos pode ser atribuído um CEP a um só lote do chamado "grande receptor". Nas áreas rurais, por outro lado, um só CEP pode se referir a uma vila ou cidade inteiras. AAS uniformemente resolver para uma precisão fixa em todo o globo.

4. Os endereços postais são compostos de nomes de áreas geográficas tais como cidades e regiões. Essas áreas geralmente existem por um longo tempo. Por causa disso, seus nomes são bem conhecidos e fáceis de lembrar para os seres humanos. Os elementos de AAS, por outro lado, são, ainda na sua maioria, opacos para um usuário.
