# Pré-requisitos para carta ortoimagem

## Modelagem

A modelagem EDGV 3.0 Orto deve ser utilizada na construção dos vetores. Esta modelagem é uma variação da EDGV 3.0 Pro considerando somente as classes e atributos necessários para construção da carta ortoimagem.

A modelagem está disponível no [github de modelagens](https://github.com/dsgoficial/modelagens/tree/master/edgv_300_orto) da DSG.

## Metodologia de aquisição

Elemento | Classe | Geometria | Descrição do elemento 
| ------ | ------ | ------ | ------ |
Lagos, represas, baías, oceano | cobter_massa_dagua | Área | Somente elementos com nome, e este distinto do nome do trecho de drenagem
Rios e Canais | elemnat_trecho_drenagem | Linha | Somente trechos com nome
Rodovias | infra_via_deslocamento | Linha | Somente vias estaduais e federais
Ferrovias | infra_ferrovia | Linha | Todas as ferrovias
Curvas de Nível | elemnat_curva_nivel | Linha | Todas as curvas exceto auxiliar. Mesma equidistância prevista para carta topográfica
Pontos cotados | elemnat_ponto_cotado | Ponto | Pontos cotados conforme regras para cartas topográficas
Localidades | llp_localidade | Área | Conforme regras para carta topográfica. Baseado nas cartas topográficas legadas e no insumo de cidades do IBGE
Nomes locais | llp_localidade | Ponto | Conforme regras para carta topográfica. Baseado nas cartas topográficas legadas
Pistas de Pouso e Helipontos | infra_pista_pouso | Ponto | Indicar no centro da pista de pouso. Baseado no insumo do ROTAER
Edificação Portuária | constr_edificacao| Ponto | Indicar um único ponto por porto. Baseado no insumo do DNIT
Subestação de Energia e Estação Geradora de Energia | constr_edificacao | Ponto | Indicar um único ponto por estação. Baseada no insumo da ANEEL
Edificações militares | constr_edificacao | Ponto | Um ponto por organização militar, abrangendo as 3 Forças
Edificações agropecuárias  | constr_edificacao | Ponto | Um ponto por propriedade rural. Baseado no insumo do INCRA
Serra, Morro, praia, etc | elemnat_toponimo_fisiografico_natural | Ponto e Linha | Elemento fisiográfio com nome. Baseado nas cartas topográficas legadas
Ilhas | elemnat_ilha | Ponto e Polígono | Ilhas com nome conforme cartas topográficas legadas. Utilizar preferencialmente a geometria do tipo área
Corredeiras e queda d’água | elemnat_elemento_hidrografico | Ponto | Elementos com nome conforme cartas topográficas legadas
Limites legais | llp_limite_legal | Linha e Área | Limites internacionais e estaduais, baseado no insumo do IBGE. Tanto a área quanto a linha devem ser adquiridos
Limites especiais | llp_limite_especial | Linha e Área | Limites de área militar (campos de instrução), terra indígena (FUNAI), e reserva ambiental (IBAMA). Tanto a área quanto a linha devem ser adquiridos
Áreas não mapeadas | aux_area_nao_mapeada_a | Área | Polígonos que representam área fora do Brasil ou regiões no Brasil sem cobertura de imagem