# Modelagem

A modelagem EDGV 3.0 Orto deve ser utilizada na construção dos vetores. Esta modelagem é uma variação da EDGV 3.0 Pro considerando somente as classes e atributos necessários para construção da carta ortoimagem.

A modelagem está disponível no [github de modelagens](https://github.com/dsgoficial/modelagens/tree/master/edgv_300_orto) da DSG.

# Metodologia de aquisição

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

# JSON de descrição do produto

Para cada produto a ser exportado é necessário a descrição de suas propriedades utilizando o JSON padronizado nesta seção.

Atributo | Atributo no JSON | Características / Exemplos
| ------ | ------ | ------ |
**Índice de nomenclatura** | **inom** | Ex: SF-22-Y-C-I-1
**Nome** | **nome** | Ex: Rio Laranjaí. Em caso de MI sem nome podemos utilizar seu MI: "MI-2753-1", por exemplo
**Cabeçalho** | cabecalho | Atributo opcional. Caminho do arquivo no formato qpt que é inserido na parte superior esquerda da carta. Verificar [exemplo](https://github.com/1cgeo/plugin_edicao/blob/master/map_generator/produtos/common/header.qpt)
**Créditos** | projeto | Atributo opcional. Caminho do arquivo no formato qpt que é inserido na parte inferior esquerda da carta. Verificar [exemplo](https://github.com/1cgeo/plugin_edicao/blob/master/map_generator/produtos/common/creditsDSG.qpt)
**Acesso à informação** | acesso_informacao | Atributo opcional. Caminho do arquivo no formato qpt que é inserido na parte inferior direita da carta. Verificar [exemplo](https://github.com/1cgeo/plugin_edicao/blob/master/map_generator/produtos/common/bdgexAcessInfo.qpt)
**Território internacional** | **territorio_internacional** | Atributo opcional. Define se o produto engloba alguma área internacional. Valores possíveis: *true* ou *false*
**Acesso restrito** | **acesso_restrito** | Atributo opcional. Define se o produto é de acesso restrito. Valores possíveis: *true* ou *false*
**Escala** | **escala** | Atributo opcional. Quando o *inom* não é indicado, este atributo deve ser utilizado para indicar a escala do produto. Valores possíveis: 25000, 50000, 100000, 250000
**Centro da carta** | *center* | Atributo opcional. Quando o *inom* não é indicado, este atributo deve ser utilizado para indicar a localização do produto. Possui dois atributos: longitude e latitude
Latitude | latitude | Latitude, em graus decimais, da coordenada do centro da carta. Ex: 1.5
Longitude | longitude | Longitude, em graus decimais, da coordenada do centro da carta. Ex: -63.2
**Classes complementares** | **classes_complementares** | Atributo opcional. Lista com classes a serem mostradas na carta. As classes definidas aqui, junto com as classes obrigatórias, serão renderizadas na carta. Possíveis valores: disponíveis [aqui](https://github.com/1cgeo/plugin_edicao/blob/master/map_generator/config/managerConfig.py#L14). Ex: ['elemnat_ponto_cotado_p','infra_pista_pouso_l']
**Imagens utilizadas** | **imagens** | Lista com as imagens utilizadas. Possui atributos *caminho_imagem*, *caminho_estilo* e *epsg*
Caminho da imagem | caminho_imagem | Caminho absoluto da imagem. Ex: E:\\carta_ortoimagem\\imagem.tiff
Caminho do estilo | caminho_estilo | Atributo opcional que define o caminho para o estilo da imagem em QML. Ex: E:\\carta_ortoimagem\\estilo_imagem.qml
EPSG da imagem | epsg | Número que define o EPSG. Ex: 4326
**Conexão do banco de dados** | **banco** | Definição da conexão com banco de dados. Possui atributos *servidor*, *porta*, *nome*
Servidor | servidor | Servidor no formato de texto. Ex: "99.125.798.86"
Porta | porta | Porta no formato de texto. Ex: "5432"
Nome | nome | Nome do banco de dados
**Descrição das fases** | **fases** | Lista com as informações sobre as fases de produção e respectivos executantes. Possui atributos *nome* e *executantes*
Nome da fase | nome | Ex: Imageamento, Processamento Digital de Imagens, Aquisição Vetorial, Validação, Edição
Executantes | executantes | Lista com os executantes de uma determinada fase. Possui atributos *nome* e *ano*
Nome do executante | nome | Ex: Diretoria de Serviço Geográfico - 1º CGEO
Ano de execução | ano | Ex: 2020
**Descrição dos sensores** | **sensores** | Lista com a descrição dos sensores utilizados. Possui atributos *tipo*, *plataforma*, *nome*, *resolucao*, *bandas* e *nivel_produto*
Tipo de sensor | tipo | Ex: Multiespectral
Plataforma | plataforma | Ex: Orbital, Aerotransportada
Nome de sensor | nome | Ex: Worldview-2, Worldview-3, Sentinel 2, CBERS-4A
Resolução geométrica | resolucao | Ex: 0,50 m
Bandas utilizadas | bandas | Composição de bandas utilizada. Ex: 5-3-2
Nível do produto | nivel_produto | Ex: Standard, WPM-L4
**Informações técnicas do produto** | **info_tecnica** | Informações técnicas sobre o produto.Possui atributos *pec_planimetrico*, *pec_altimetrico*, *datum_vertical*, *origem_dados_altimetricos*
PEC Planimétrico | pec_planimetrico | Ex: A
PEC Altimétrico | pec_altimetrico | Ex: A
Datum Vertical | datum_vertical | Ex: Imbituba - Santa Catarina
Origem dos dados altimétricos | origem_dados_altimetricos | Ex: Cartas topográficas na escala 1:50.000

# Exemplo de preenchimento do JSON:

```json
{
    "inom": "SF-22-Y-C-I-1-NE",
    "nome": "MI-2753-1-NE",
    "imagens": [
        {
            "caminho_imagem": "E:\\ortoimagem\\495_mosaico_rgb.ecw",
            "caminho_estilo": "",
            "epsg": "4326"
        }
    ],
    "banco": {
        "servidor": "localhost",
        "porta": "5432",
        "nome": "cartaortoimagem_50k_31982_edgv3pro"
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
        "origem_dados_altimetricos": "SRTM com correção do efeito do dossel vegetativo"
    }
}
```