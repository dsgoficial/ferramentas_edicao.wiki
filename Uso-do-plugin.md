# Plugin de Edição

O plugin de edição possui uma interface bastante simples, similar à mostrada na foto a seguir:

![img da interface](https://raw.githubusercontent.com/wiki/1cgeo/plugin_edicao/img/interface.png)

Na caixa *Selecione o tipo de produto*, o usuário poderá escolher dentre duas opções, Carta Ortoimagem ou Carta Topográfica.

No campo *Selecione os arquivos de configuração dos produtos*, o usuário deverá selecionar um ou múltiplos arquivos no formato JSON, devidamente configurados de acordo com as seções [Requisitos para carta ortoimagem](https://github.com/1cgeo/plugin_edicao/wiki/Requisitos-para-carta-ortoimagem) e [Requisitos para carta topográfica](https://github.com/1cgeo/plugin_edicao/wiki/Requisitos-para-carta-topografica). Cada arquivo JSON é interpretado pelo plugin como um novo produto a ser exportado.

No terceiro campo, *Selecione a pasta para exportação dos arquivos*, o usuário deverá indicar a pasta na qual os arquivos exportados serão salvos.

O último campo, *Configurações de exportação*, definirá os formatos de arquivos gerados no processo de exportação. Por padrão, o plugin sempre exportará um arquivo no formato pdf. Caso a opção *Exportar Geotiff* seja selecionada, o plugin exportará um arquivo PDF e um arquivo Geotiff.

O arquivo Geotiff por padrão possui EPSG:4674, compressão JPEG e interpretação YCbCr, já podendo ser carregado no BDGEx diretamente.

# Ferramentas
As ferramentas disponíveis podem ser visualizadas na imagem a seguir. Note que, para algumas dessas ferramentas, é necessário alterar o seletor do tipo de carta (Carta ou Carta mini), o selector do tipo de produto (Topográfica ou Ortoimagem), e/ou o seletor de escala (1:25000, 1:50000, 1:100000 ou 1:250000).
![imagem das ferramentas](https://raw.githubusercontent.com/wiki/1cgeo/plugin_edicao/img/ferramentas.png)

### Botão: Alternar visibilidade
Cicla o atributo "visível" da camada selecionada no seguinte sentido: 9999 -> 1 -> 2 -> 1

###  Botão: Alternar justificativa
Cicla o atributo "justificativa_txt" da camada selecionada no seguinte sentido: 9999 -> 1 -> 2 -> 3 -> 1

###  Botão: Alternar rótulo
Cicla os atributos "label_x" e "label_y" das feições selecionadas no seguinte sentido: Topo Direito -> Topo Esquerdo -> Inferior Direito -> Inferior Esquerdo -> Topo -> Direita -> Esquerda -> Inferior. Os valores de "label_x" e "label_y" são calculados de acordo com a escala do produto, que é definido no seletor de escala.

###  Botão: Copiar Texto Genérico
Copia uma feição ponto ou linha selecionada da camada ativa para a classe edicao_texto_generico_p ou edicao_texto_generico_l. O atributo "nome" da feição não pode ser nulo. Os seletores do tipo de carta (Carta ou Carta mini) e tipo de produto (Topográfica ou Ortoimagem) são utilizados.

###  Botão: Símbolo Idt.Tr.Rod.
Ferramenta de aquisição que procura a via de deslocamento mais próxima (na camada infra_via_deslocamento_l) do click do mouse. No click, a ferramenta cria um ponto na camada edicao_identificador_trecho_rod_p com informações da via de deslocamento mais próxima.
Caso a via de deslocamento mais próxima possua múltiplas siglas (ex: RS-142;BR-090), uma caixa de seleção será aberta para escolher qual sigla será utilizada para nomear o ponto.

###  Botão: Símbolo Vegetação
Ferramenta de aquisição que insere um ponto na camada edicao_simb_vegetacao_p com informações da feição de vegetação (da camada cobter_vegetacao_a) na posição do click. Esta ferramenta só está disponível para na edição do produto Carta Topográfica.

###  Botão: Rótulo Lago
Ferramenta de aquisição que insere um ponto na camada edicao_texto_generico_p com informações da feição de massa d'água (da camada cobter_massa_dagua_a) na posição do click. Utiliza informações dos seletores de escala, do tipo de carta e do tipo de produto.

###  Botão: Rótulo Rio
Ferramenta de aquisição que insere uma linha na camada edicao_texto_generico_l com informações da feição de hidrografia (da camada elemnat_trecho_drenagem_l) mais próxima da posição do click. A feição gerada é criada em uma posição próxima do click, em distância calculada a partir da escala do produto. Utiliza informações dos seletores de escala, do tipo de carta e do tipo de produto.

### Botão: Rótulo Fronteira
Ferramenta de adição de rótulos utilizando a camada edicao_limite_legal_l com informações da feição. O rótulo é gerado com o nome dos países paralelos a linha limite, e o usuário deve clicar em cada lado da linha de fronteira, e dessa forma aparecerão os rótulos dos países.

### Botão: Sentido Corrente
Ferramenta de edição de simbologia utilizando a camada edicao_direcao_corrente_p. O usuário indicará com o primeiro clique a origem e no segundo clique o sentido da corrente.


# *Processing*

O *plugin* conta com ferramenta disponibilizada como *processing*, que pode ser acessada através da aba da **Caixa de Ferramentas de processamento** no QGIS, dentro da qual tem-se 2 opções: **Edição**, onde se encontram as ferramentas principais e **Auxiliar**.

## Edição

### Configurar para o preparo de edição
Parâmetros:
- Tipo da carta: Carta Ortoimagem ou Carta Topográfica
- Modo: Carta Principal ou Carta Mini
- Grupo: Opcional, se for definido aplica as configurações somente no grupo de camadas escolhido
- Escala: Escala de edição.

Baseado no tipo e no modo escolhido, o algoritmo remove as camadas não previstas, ordena camadas, aplica os estilos, e fixa a renderização das camadas na escala de edição. 

### Prepara carta ortoimagem
Parâmetros:
- Camadas
- Denominador da escala (ex. 50000)
- Moldura (opcional)

Este processing realiza as seguintes ações de modo a automatizar o processo de edição de carta ortoimagem:

- Preenche atributos default de edição, como _texto_edicao_, _tamanho_txt_, _justificativa_txt_, _espacamento_, _rotular_carta_mini_, _simbolizar_carta_mini_, _visivel_, _exibir_rotulo_aproximado_
- Preenchimento do atributo _sobreposto_ em llp_area_pub_militar_l, llp_limite_legal_l, llp_terra_indigena_l, llp_unidade_conservacao_l
- Criação do edicao_simb_torre_energia_p
- Criação do edicao_identificador_trecho_rod_p

### - Generalização de Ponto Cotado
Retorna apenas os pontos cotados mantidos de acordo com o critério.
Critério:
- Em cada quadricula serão mantidos os pontos cotados nas curvas de nivel mais internas. Se há mais de um ponto na mesma curva de nivel mais interna, usa-se o ponto de maior altitude nas curvas normais e os pontos de menores altitudes nas curvas de depressão. 
- Se não há ponto cotado nas curvas de nível mais internas, mantém-se apenas o ponto de menor cota da quadricula.

Parâmetros:
- Escala
- Camada dos pontos cotados
- Camada das curvas de nível
- Campo indicando se a curva é depressão ou normal

### Mescla rios
Parâmetros:
- Camada com rios
- Moldura

Mescla os rios de acordo com os atributos *nome* e *tipo*, desconsiderando rios sem nome, e depois recorta os rios com a moldura. O resultado é retornado em outra camada e é utilizado como referência para auxiliar no processo de edição.

### Mescla rodovias
Parâmetros:
- Camada com rodovias
- Moldura

Mescla as rodovias de acordo com o atributo *sigla*, desconsiderando rodovias sem sigla, e depois recorta as rodovias com a moldura. O resultado é retornado em outra camada e é utilizado como referência para auxiliar no processo de edição.

### Gera Vetor de Grade
Parâmetros:
- Camada de moldura
- Escala

É gerada uma camada de linha, com as linhas espaçadas em 4cm (baseada na escala escolhida) na extensão da camada de moldura (ou das feições selecionadas). A camada gerada é baseada no UTM calculado a partir do centro das feições da moldura, então se a moldura for localizada em mais de um fuso, selecionar apenas as feições que ocupam um mesmo fuso, do contrário, será considerado apenas o fuso do centro. 
## Auxiliar

As rotinas do grupo auxiliar são rotinas utilizadas internamente no plugin de edição.

### Carregar Máscaras
Aplica máscaras de simbologia a partir de um arquivo JSON

### Definir cota mais alta por moldura
Parâmetros:
- Camada com ponto cotado
- Campo indicando atributo de cota
- Campo indicando atributo de cota mais alta
- Moldura

Atualiza o campo de cota mais alta

### Mescla Linhas Pelo Ângulo
Parâmetros:
- Camada de linhas
- Número máximo de iterações

Mescla as linhas conectadas de acordo com o ângulo entre elas

### Salvar Máscaras
Salva máscaras de simbologia a partir de um arquivo JSON

### Exporta estilos para arquivo QML
Exporta estilos das camadas para o formato QML