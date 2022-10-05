# Modelagem

A modelagem EDGV 3.0 Orto deve ser utilizada na construção dos vetores. Esta modelagem é uma variação da EDGV 3.0 Pro considerando somente as classes e atributos necessários para construção da carta ortoimagem.

A modelagem está disponível no [github de modelagens](https://github.com/dsgoficial/modelagens/tree/master/edgv_300_orto) da DSG.

# Metodologia de aquisição

## Classes obrigatórias

Elemento | Classe | Geometria | Descrição do elemento 
| ------ | ------ | ------ | ------ |
Capitais, Cidades e Vilas | llp_localidade | Ponto | Conforme regras para carta topográfica
Rodovias | infra_via_deslocamento | Linha | Somente vias estaduais e federais
Identificador trecho rodoviário | edicao_identificador_trecho_rod | Ponto | Somente vias estaduais e federais
Ferrovias | infra_ferrovia | Linha | Todas as ferrovias
Lagos, represas, baías, oceano | cobter_massa_dagua | Área | Somente elementos com nome
Rios e Canais representáveis em escala | cobter_massa_dagua | Área | Somente elementos com nome, e este distinto do nome do trecho de drenagem
Rios e Canais | elemnat_trecho_drenagem | Linha | Somente trechos com nome
Áreas sem dados | aux_area_sem_dados | Área | Polígonos que representam área fora do Brasil ou regiões no Brasil sem cobertura de imagem


## Classes complementares

Elemento | Classe | Geometria | Descrição do elemento 
| ------ | ------ | ------ | ------ |
Curvas de Nível | elemnat_curva_nivel | Linha | Mesma equidistância prevista para carta topográfica
Pontos cotados | elemnat_ponto_cotado | Ponto | Pontos cotados conforme regras para cartas topográficas
Aglomerados rurais | llp_aglomerado_rural | Ponto | Conforme regras para carta topográfica
Nomes locais | llp_nome_local | Ponto | Conforme regras para carta topográfica
Serra, Morro, praia, etc | elemnat_toponimo_fisiografico_natural | Ponto e Linha | Somente com nome
Ilhas | elemnat_ilha | Ponto e Área | Somente com nome
Pistas de Pouso e Helipontos | infra_pista_pouso | Ponto | Indicar no centro da pista de pouso
Atracadouro/Terminal | infra_elemento_infraestrutura | Ponto | Indicar com um único ponto
Subestação de Energia | infra_elemento_energia | Ponto e Área | Indicar com ponto ou área conforme regras para carta topográfica
Trecho de energia | infra_elemento_energia | Linha | Somente linhas de transmissão
Corredeiras e queda d’água | elemnat_elemento_hidrografico | Ponto, Linha e Área | Somente com nome
Terreno sujeito inundação | elemnat_terreno_sujeito_inundacao | Área | Conforme regras para carta topográfica
Extração mineral | constr_extracao_mineral | Ponto ou Área | Indicar com ponto ou área conforme regras para carta topográfica
Limites legais | llp_unidade_federacao | Área | Limites internacionais e estaduais.
Área pública militar | llp_area_pub_militar | Área | Limites de área militar (campos de instrução)
Terra indígena | llp_terra_indigena | Área | Terra indígena conforme insumos oficiais (FUNAI)
Unidade de conservação | llp_unidade_conservacao | Área | Unidades de produção integral e unidades de uso sustentável conforme insumos oficiais

## Utilização da EDGV 3.0 Orto

- **texto_edicao**: Atributo que é utilizado para definir o texto que será apresentado como rótulo. Pode ser utilizado o caractere *|* para realizar uma quebra de linha.
- **label_x** e **label_y**: Atributo que permite modificar a posição do rótulo utilizando as ferramentas nativas do QGIS
- **justificativa_txt**: Atributo que permite definir a justificativa do rótulo. Valores possíveis: *esquerda*, *centro* e *direita*
- **visivel**: Atributo que indica se a feição e seu rótulo é visível ou não na carta principal.
- **carta_simbolizacao**: Atributo que indica se a feição será representada na carta principal ou na carta mini.
- **simb_rot**: Atributo que define a rotação do símbolo.
- **rotular_carta_mini**: Atributo que define se o rótulo também será apresentado na carta mini.
- **espacamento**: Atributo que define o espaçamento entre letras. Utilizado por exemplo para rótulos de Serra
- **tamanho_txt**: Atributo que define o tamanho do texto.
- **simbolizar_carta_mini**: Atributo que define se a feição também será apresentada na carta mini.
- **estilo_fonte**: Estilo da fonte, com valores possíveis: *Regular*, *Italic*, *Bold*, *Light*, *Condensed*, *Condensed Light*
- **cor**: Cor em hex da fonte
- **cor_buffer**: Cor em hex do buffer
- **tamanho_buffer**: Tamanho do buffer em milímetros

Classe | Observação
| ------ | ------ |
edicao_texto_generico_p | Classe utilizada para inserir textos de forma manual. Possui diversos atributos que permitem modificar as configurações de rótulo. Apresentado na carta principal ou na carta mini conforme o atributo *carta_simbolizacao*
edicao_texto_generico_l | Classe utilizada para inserir textos de forma manual. Possui diversos atributos que permitem modificar as configurações de rótulo. Apresentado na carta principal ou na carta mini conforme o atributo *carta_simbolizacao*
constr_extracao_mineral_p | Não é apresentada na mini carta.
constr_extracao_mineral_a | Não é apresentada na mini carta
edicao_identificador_trecho_rod_p | Classe auxiliar utilizada para representar o identificador de trecho rodoviário para rodovias federais e estaduais. Apresentado na carta principal ou na carta mini conforme o aributo *carta_simbolizacao*
edicao_simb_torre_energia_p | Classe auxiliar utilizada para representar os simbolos de torre de energia em uma linha de energia. Não é apresentada na mini carta
elemnat_elemento_hidrografico_p | Não é apresentada na mini carta
elemnat_elemento_hidrografico_l | Não é apresentada na mini carta
elemnat_elemento_hidrografico_a | Não é apresentada na mini carta
elemnat_toponimo_fisiografico_natural_p | Rótulo é apresentado no carta principal e pode também ser apresentado na carta mini utilizando o atributo *rotular_carta_mini*
elemnat_toponimo_fisiografico_natural_l | Rótulo é apresentado no carta principal e pode também ser apresentado na carta mini utilizando o atributo *rotular_carta_mini*
elemnat_ilha_p | Rótulo é apresentado no carta principal e pode também ser apresentado na carta mini utilizando o atributo *rotular_carta_mini*
elemnat_ilha_a | Rótulo é apresentado no carta principal e pode também ser apresentado na carta mini utilizando o atributo *rotular_carta_mini*
elemnat_ponto_cotado_p | Não é apresentada na mini carta. A atributo *cota_mais_alta* indica qual é o ponto cotado mais alto do produto, que é apresentado com um rótulo maior
infra_elemento_energia_p | Não é apresentada na mini carta
infra_elemento_energia_a | Não é apresentada na mini carta
infra_elemento_infraestrutura_p | Não é apresentada na mini carta
infra_pista_pouso_p | Não é apresentada na mini carta
infra_pista_pouso_l | Não é apresentada na mini carta
infra_pista_pouso_a | Não é apresentada na mini carta
llp_aglomerado_rural_p | Rótulo é apresentado no carta principal e pode também ser apresentado na carta mini utilizando o atributo *rotular_carta_mini*
llp_nome_local_p | Não é apresentada na mini carta
edicao_simb_cota_mestra_l | Utilizado para posicionar manualmente os textos de cota mestra da curva de nível caso necessário
elemnat_curva_nivel_l | Não é apresentada na mini carta
elemnat_trecho_drenagem_l | Rótulo é apresentado no carta principal e pode também ser apresentado na carta mini utilizando o atributo *rotular_carta_mini*. Simbologia é apresentada na carta principal e pode também ser apresentado na carta mini utilizando o atributo *simbolizar_carta_mini*.
infra_via_deslocamento_l | Simbologia é apresentada na carta principal e pode também ser apresentado na carta mini utilizando o atributo *simbolizar_carta_mini*.
infra_elemento_energia_l | Não é apresentada na mini carta
infra_ferrovia_l | Simbologia é apresentada na carta principal e pode também ser apresentado na carta mini utilizando o atributo *simbolizar_carta_mini*.
elemnat_terreno_sujeito_inundacao_a | Não é apresentada na mini carta
aux_area_sem_dados_a | Rótulo é apresentado no carta principal e pode também ser apresentado na carta mini utilizando o atributo *rotular_carta_mini*
cobter_massa_dagua_a | Rótulo é apresentado no carta principal e pode também ser apresentado na carta mini utilizando o atributo *rotular_carta_mini*
edicao_area_pub_militar_l | O atributo *sobreposto* é utilizado quando o limite coincide com outro elemento da carta. A simbologia não é tracejada na carta mini. O atributo "exibir_rotulo_aproximado* é utilizado para definir exibir o rótulo *APROXIMADO* na carta principal quando a feição tiver geometria_aproximada = "sim"
edicao_terra_indigena_l | O atributo *sobreposto* é utilizado quando o limite coincide com outro elemento da carta. A simbologia não é tracejada na carta mini. O atributo "exibir_rotulo_aproximado* é utilizado para definir exibir o rótulo *APROXIMADO* na carta principal quando a feição tiver geometria_aproximada = "sim"
llp_unidade_conservacao_l | O atributo *sobreposto* é utilizado quando o limite coincide com outro elemento da carta. A simbologia não é tracejada na carta mini. O atributo "exibir_rotulo_aproximado* é utilizado para definir exibir o rótulo *APROXIMADO* na carta principal quando a feição tiver geometria_aproximada = "sim"
edicao_limite_legal_l | O atributo *sobreposto* é utilizado quando o limite coincide com outro elemento da carta. A simbologia não é tracejada na carta mini. O atributo "exibir_rotulo_aproximado* é utilizado para definir exibir o rótulo *APROXIMADO* na carta principal quando a feição tiver geometria_aproximada = "sim"
llp_area_pub_militar_a | Rótulo é apresentado no carta principal e pode também ser apresentado na carta mini utilizando o atributo *rotular_carta_mini*
llp_terra_indigena_a | Rótulo é apresentado no carta principal e pode também ser apresentado na carta mini utilizando o atributo *rotular_carta_mini*
llp_unidade_conservacao_a | Rótulo é apresentado no carta principal e pode também ser apresentado na carta mini utilizando o atributo *rotular_carta_mini*

## Processo de edição

O plugin de edição tem como finalidade exportar o produto carta ortoimagem em PDF/Geotiff utilizando o JSON de configuração. Para isso é necessário que o produto já esteja editado, ou seja, o posicionamento do textos e símbolos e o processo de generalização cartográfica de modo a otimizar a legibilidade já deve ter sido realizado. 

Os atributos adicionais da EDGV 3.0 Orto permite que seja realizada uma edição manual ou automática da carta ortoimagem.

_**O plugin de edição deve ser utilizado em um projeto em branco.**_


# JSON de descrição do produto

Para cada produto a ser exportado é necessário a descrição de suas propriedades utilizando o JSON padronizado nesta seção.

Atributo | Atributo no JSON | Características / Exemplos
| ------ | ------ | ------ |
Tipo de produto | tipo_produto | Preencher com "Carta Ortoimagem".
Índice de nomenclatura | inom | Ex: SF-22-Y-C-I-1. No caso de cartas Não-SCN esse atributo não é utilizado.
Escala | escala | Quando o *inom* não é indicado, este atributo deve ser utilizado para indicar a escala do produto. Valores possíveis: 25000, 50000, 100000, 250000
Centro da carta | center | Quando o *inom* não é indicado, este atributo deve ser utilizado para indicar a localização do centro do produto. Possui dois atributos: longitude e latitude
Latitude | center/latitude | Latitude, em graus decimais, da coordenada do centro da carta. Ex: 1.5
Longitude | center/longitude | Longitude, em graus decimais, da coordenada do centro da carta. Ex: -63.2
Nome | nome | Ex: Rio Laranjaí. Em caso de MI sem nome podemos utilizar seu MI: "MI-2753-1", por exemplo
Cabeçalho | cabecalho | Atributo opcional. Caminho do arquivo no formato qpt que é inserido na parte superior esquerda da carta. Verificar [exemplo](https://github.com/dsgoficial/ferramentas_edicao/blob/master/modules/mapBuilder/resources/products/common/header.qpt)
Créditos | projeto | Atributo opcional. Caminho do arquivo no formato qpt que é inserido na parte inferior esquerda da carta. Verificar [exemplo](https://github.com/dsgoficial/ferramentas_edicao/blob/master/modules/mapBuilder/resources/products/common/creditsDSG.qpt)
Direitos de reprodução | direitos_reproducao | Atributo opcional. Caminho do arquivo no formato qpt que é inserido na parte inferior esquerda da carta, abaixo dos créditos. Verificar [exemplo](https://github.com/dsgoficial/ferramentas_edicao/blob/master/modules/mapBuilder/resources/products/common/reproductionRights.qpt)
Acesso à informação | acesso_informacao | Atributo opcional. Caminho do arquivo no formato qpt que é inserido na parte inferior direita da carta. Verificar [exemplo](https://github.com/dsgoficial/ferramentas_edicao/blob/master/modules/mapBuilder/resources/products/common/bdgexAcessInfo.qpt)
Território internacional | territorio_internacional | Atributo opcional. Define se o produto engloba alguma área internacional. Valores possíveis: *true* ou *false*
Acesso restrito | acesso_restrito | Atributo opcional. Define se o produto é de acesso restrito. Valores possíveis: *true* ou *false*
Classes complementares | classes_complementares | Atributo opcional. Lista com classes opcionais a serem mostradas na carta. As classes definidas aqui, junto com as classes obrigatórias, serão renderizadas na carta. Ex: ["elemnat_ponto_cotado_p","infra_pista_pouso_l"]
Imagens utilizadas | imagens | Lista com as imagens utilizadas. Possui atributos *caminho_imagem*, *caminho_estilo* e *epsg*
Caminho da imagem | imagens/caminho_imagem | Caminho absoluto da imagem. Ex: E:\\\\carta_ortoimagem\\\\imagem.tif
Caminho do estilo | imagens/caminho_estilo | Atributo opcional que define o caminho para o estilo da imagem em QML. Ex: E:\\carta_ortoimagem\\estilo_imagem.qml
EPSG da imagem | imagens/epsg | Número que define o EPSG. Ex: 4326
MDE  para o Diagrama de elevação | mde_diagrama_elevacao| Possui atributos caminho_mde e epsg
Caminho da MDE| mde_diagrama_elevacao/caminho_mde | Caminho absoluto do MDE. Ex: E:\\\\carta_ortoimagem\\\\mde.tif
EPSG do MDE| mde_diagrama_elevacao/epsg | Número que define o EPSG. Ex: 4326
DPI de exportação | dpi | Opcional. Define a resolução da exportação do pdf e geotiff. Valor padrão: 400 DPI
Conexão do banco de dados | banco | Definição da conexão com banco de dados. Possui atributos *servidor*, *porta*, *nome*
Servidor | banco/servidor | Servidor no formato de texto. Ex: "99.125.798.86"
Porta | banco/porta | Porta no formato de texto. Ex: "5432"
Nome | banco/nome | Nome do banco de dados
Descrição das fases | fases | Lista com as informações sobre as fases de produção e respectivos executantes. Possui atributos *nome* e *executantes*
Nome da fase | fases/nome | Ex: Imageamento, Processamento Digital de Imagens, Aquisição Vetorial, Validação, Edição
Executantes | fases/executantes | Lista com os executantes de uma determinada fase. Possui atributos *nome* e *ano*
Nome do executante | fases/executantes/nome | Ex: Diretoria de Serviço Geográfico - 1º CGEO
Ano de execução | fases/executantes/ano | Ex: 2020
Descrição dos sensores | sensores | Lista com a descrição dos sensores utilizados. Possui atributos *tipo*, *plataforma*, *nome*, *resolucao*, *bandas* e *nivel_produto*
Tipo de sensor | sensores/tipo | Ex: Multiespectral
Plataforma | sensores/plataforma | Ex: Orbital, Aerotransportada
Nome de sensor | sensores/nome | Ex: Worldview-2, Worldview-3, Sentinel 2, CBERS-4A
Resolução geométrica | sensores/resolucao | Ex: 0,50 m
Bandas utilizadas | sensores/bandas | Composição de bandas utilizada. Ex: 5-3-2
Nível do produto | sensores/nivel_produto | Ex: Standard, WPM-L4
Informações técnicas do produto | info_tecnica | Informações técnicas sobre o produto.Possui atributos *pec_planimetrico*, *pec_altimetrico*, *datum_vertical*, *origem_dados_altimetricos*, *especificacao_representacao*
PEC Planimétrico | info_tecnica/pec_planimetrico | Ex: "A"
PEC Altimétrico | info_tecnica/pec_altimetrico | Ex: "A"
Datum Vertical | info_tecnica/datum_vertical | Ex: "Imbituba - Santa Catarina"
Origem dos dados altimétricos | info_tecnica/origem_dados_altimetricos | Ex: "Cartas topográficas na escala 1:50.000"
Especificação de representação | info_tecnica/especificacao_representacao | Atributo opcional. Define a especificação que foi seguida para a representação dos dados geoespaciais. Valor padrão: MD33-C-01
Dados de terceiros | info_tecnica/dados_terceiros | Dados de terceiros utilizados na construção do produto. Ex: ["Terras indígenas: FUNAI", "Unidades de conservação: IBAMA"]
Observação sobre homologação | info_tecnica/observacao_homologacao | Atributo opcional. Define se a observação sobre os limites estarem sujeitos a homologação do órgão. Valores possíveis: *true* ou *false*. O valor padrão é *true*
Exibir curva auxiliar | info_tecnica/exibir_curva_auxiliar| Atributo opcional. Indica se as curvas auxiliares devem ser exibidas ou não. Também adiciona na informação técnica informação sobre a equidistância da curva auxiliar. Valores possíveis: 1 (*true*) ou 0 (*false*). O valor padrão é 0 (*false*)
Equidistância| info_tecnica/equidistancia_personalizada | Atributo opcional. Substitui o valor padrão de equidistância da curva para o valor especificado. Os valores padrão são 10 para 1:25.000, 20 para 1:50.000, 40 para 1:100.000, 100 para 1:250.000.

Produtos em Território Internacional podem ser totalmente fora do Brasil ou em cartas de fronteira onde dados internacionais são apresentados. Os quadros de Localização da Folha e Divisão Político-Administrativa, e os textos de região da folha e origem dos dados geoespaciais fornecidos por terceiros são alterados.

Produtos de acesso restrito não possuem o QRCode para o BDGEx e apresentam em seu lugar a tarja de acesso restrito.

Para a articulação da imagem, os polígonos devem ser criados na cada edicao_articulacao_imagem_a da EDGV 3.0 Orto. A camada possui informação de nome_sensor, nome_abrev_sensor e data. O nome_abrev_sensor e a data (no formato MM/AAAA) são apresentados no diagrama.


# Exemplo de preenchimento do JSON:

```json
{
    "tipo_produto": "Carta Ortoimagem",
    "inom": "SF-22-Y-C-I-1-NE",
    "nome": "MI-2753-1-NE",
    "imagens": [
        {
            "caminho_imagem": "E:\\ortoimagem\\495_mosaico_rgb.ecw",
            "epsg": "4326"
        }
    ],
    "banco": {
        "servidor": "localhost",
        "porta": "5432",
        "nome": "cartaortoimagem_50k_31982_edgv3orto"
    },
    "fases": [
        {
            "nome": "Imageamento",
            "executantes": [
                {
                    "nome": "DigitalGlobe, Inc.",
                    "ano": "2016"
                }
            ]
        },
        {
            "nome": "Processamento Digital de Imagens",
            "executantes": [
                {
                    "nome": "Diretoria de Serviço Geográfico - 1º CGEO",
                    "ano": "2020"
                }
            ]
        },
        {
            "nome": "Aquisição Vetorial",
            "executantes": [
                {
                    "nome": "Diretoria de Serviço Geográfico - 1º CGEO",
                    "ano": "2020"
                }
            ]
        },
        {
            "nome": "Validação",
            "executantes": [
                {
                    "nome": "Diretoria de Serviço Geográfico - 1º CGEO",
                    "ano": "2020"
                }
            ]
        },
        {
            "nome": "Edição",
            "executantes": [
                {
                    "nome": "Diretoria de Serviço Geográfico - 1º CGEO",
                    "ano": "2020"
                }
            ]
        }
    ],
    "sensores": [
        {
            "tipo": "Multiespectral",
            "plataforma": "Orbital",
            "nome": "WorldView-2",
            "resolucao": "0,50 m",
            "bandas": "5-3-2",
            "nivel_produto": "Standard"
        }
    ],
    "info_tecnica": {
        "pec_planimetrico": "A",
        "pec_altimetrico": "A",
        "datum_vertical": "Imbituba - Santa Catarina",
        "origem_dados_altimetricos": "GLO-30 com correção do efeito do dossel vegetativo",
        "dados_terceiros":[
            "Terras indígenas: FUNAI**",
            "Unidades de conservação: IBAMA**",
            "Modelo geoidal: MAPGEO2015 - IBGE"
        ]
    }
}
```
# Exemplo de preenchimento do JSON com classes complementares:

```json
{
    "tipo_produto": "Carta Ortoimagem",
    "inom": "SF-22-Y-C-I-1-NE",
    "nome": "MI-2753-1-NE",
    "imagens": [
        {
            "caminho_imagem": "E:\\ortoimagem\\495_mosaico_rgb.ecw",
            "epsg": "4326"
        }
    ],
    "banco": {
        "servidor": "localhost",
        "porta": "5432",
        "nome": "cartaortoimagem_50k_31982_edgv3orto"
    },
    "fases": [
        {
            "nome": "Imageamento",
            "executantes": [
                {
                    "nome": "DigitalGlobe, Inc.",
                    "ano": "2016"
                }
            ]
        },
        {
            "nome": "Processamento Digital de Imagens",
            "executantes": [
                {
                    "nome": "Diretoria de Serviço Geográfico - 1º CGEO",
                    "ano": "2020"
                }
            ]
        },
        {
            "nome": "Aquisição Vetorial",
            "executantes": [
                {
                    "nome": "Diretoria de Serviço Geográfico - 1º CGEO",
                    "ano": "2020"
                }
            ]
        },
        {
            "nome": "Validação",
            "executantes": [
                {
                    "nome": "Diretoria de Serviço Geográfico - 1º CGEO",
                    "ano": "2020"
                }
            ]
        },
        {
            "nome": "Edição",
            "executantes": [
                {
                    "nome": "Diretoria de Serviço Geográfico - 1º CGEO",
                    "ano": "2020"
                }
            ]
        }
    ],
    "sensores": [
        {
            "tipo": "Multiespectral",
            "plataforma": "Orbital",
            "nome": "WorldView-2",
            "resolucao": "0,50 m",
            "bandas": "5-3-2",
            "nivel_produto": "Standard"
        }
    ],
    "info_tecnica": {
        "pec_planimetrico": "A",
        "pec_altimetrico": "A",
        "datum_vertical": "Imbituba - Santa Catarina",
        "origem_dados_altimetricos": "GLO-30 com correção do efeito do dossel vegetativo",
        "dados_terceiros":[
            "Terras indígenas: FUNAI**",
            "Unidades de conservação: IBAMA**",
            "Modelo geoidal: MAPGEO2015 - IBGE"
        ]
    },
    "classes_complementares": [
      "elemnat_ponto_cotado_p",
      "elemnat_curva_nivel_l"
    ]
}
```