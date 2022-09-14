# Modelagem

# Metodologia de aquisição

# JSON de descrição do produto

Para cada produto a ser exportado é necessário a descrição de suas propriedades utilizando o JSON padronizado nesta seção.

Atributo | Atributo no JSON | Características / Exemplos
| ------ | ------ | ------ |
Tipo de produto | tipo_produto | Preencher com "Carta Topográfica"
Índice de nomenclatura | inom | Ex: SF-22-Y-C-I-1
Escala | escala | Atributo opcional. Quando o *inom* não é indicado, este atributo deve ser utilizado para indicar a escala do produto. Valores possíveis: 25000, 50000, 100000, 250000
Centro da carta | center | Atributo opcional. Quando o *inom* não é indicado, este atributo deve ser utilizado para indicar a localização do produto. Possui dois atributos: longitude e latitude
Latitude | center/latitude | Latitude, em graus decimais, da coordenada do centro da carta. Ex: 1.5
Longitude | center/longitude | Longitude, em graus decimais, da coordenada do centro da carta. Ex: -63.2
Nome | nome | Ex: Rio Laranjaí. Em caso de MI sem nome podemos utilizar seu MI: "MI-2753-1", por exemplo
Cabeçalho | cabecalho | Atributo opcional. Caminho do arquivo no formato qpt que é inserido na parte superior esquerda da carta. Verificar [exemplo](https://github.com/dsgoficial/ferramentas_edicao/blob/master/modules/mapBuilder/resources/products/common/header.qpt)
Créditos | projeto | Atributo opcional. Caminho do arquivo no formato qpt que é inserido na parte inferior esquerda da carta. Verificar [exemplo](https://github.com/dsgoficial/ferramentas_edicao/blob/master/modules/mapBuilder/resources/products/common/creditsDSG.qpt)
Direitos de reprodução | direitos_reproducao | Atributo opcional. Caminho do arquivo no formato qpt que é inserido na parte inferior esquerda da carta, abaixo dos créditos. Verificar [exemplo](https://github.com/dsgoficial/ferramentas_edicao/blob/master/modules/mapBuilder/resources/products/common/reproductionRights.qpt)
Território internacional | territorio_internacional | Define se o produto engloba alguma área internacional. Valores possíveis: *true* ou *false*
Acesso restrito | acesso_restrito | Define se o produto é de acesso restrito. Valores possíveis: *true* ou *false*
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
Informações técnicas do produto | info_tecnica | Informações técnicas sobre o produto.Possui atributos *pec_planimetrico*, *pec_altimetrico*, *datum_vertical*, *origem_dados_altimetricos*, *especificacao_representacao*
PEC Planimétrico | info_tecnica/pec_planimetrico | Ex: "A"
PEC Altimétrico | info_tecnica/pec_altimetrico | Ex: "A"
Datum Vertical | info_tecnica/datum_vertical | Ex: "Imbituba - Santa Catarina"
Origem dos dados altimétricos | info_tecnica/origem_dados_altimetricos | Ex: "Cartas topográficas na escala 1:50.000"
Especificação de representação | info_tecnica/especificacao_representacao | Atributo opcional. Define a especificação que foi seguida para a representação dos dados geoespaciais. Valor padrão: ET-RDG versão preliminar
Dados de terceiros | info_tecnica/dados_terceiros | Dados de terceiros utilizados na construção do produto. Ex: ["Terras indígenas: FUNAI", "Unidades de conservação: IBAMA"]
Observação sobre homologação | info_tecnica/observacao_homologacao | Atributo opcional. Define se a observação sobre os limites estarem sujeitos a homologação do órgão. Valores possíveis: *true* ou *false*. O valor padrão é *true*

# Exemplo de preenchimento do JSON:

```json
{
    "nome": "Serra do Arai",
    "territorio_internacional": true,
    "acesso_restrito": true,
    "banco": {
        "servidor": "99.785.456.15",
        "porta": "5432",
        "nome": "sisfron_edgv30pro_edicao"
    },
    "escala": 50000,
    "center": {
        "longitude": -63,
        "latitude": 1
    },
    "fases": [
        {
            "nome": "Imageamento",
            "executantes": [
                {
                    "nome": "INPE e CAST",
                    "ano": "2020"
                }
            ]
        },
        {
            "nome": "Processamento Digital de Imagens",
            "executantes": [
                {
                    "nome": "Diretoria de Serviço Geográfico - 1º CGEO",
                    "ano": "2021"
                }
            ]
        },
        {
            "nome": "Aquisição Vetorial",
            "executantes": [
                {
                    "nome": "Diretoria de Serviço Geográfico - 1º CGEO",
                    "ano": "2021"
                }
            ]
        },
        {
            "nome": "Validação",
            "executantes": [
                {
                    "nome": "Diretoria de Serviço Geográfico - 1º CGEO",
                    "ano": "2021"
                }
            ]
        },
        {
            "nome": "Edição",
            "executantes": [
                {
                    "nome": "Diretoria de Serviço Geográfico - 1º CGEO",
                    "ano": "2021"
                }
            ]
        }
    ],
    "info_tecnica": {
        "pec_planimetrico": "A",
        "pec_altimetrico": "A",
        "origem_dados_altimetricos": "GLO-30 com correção do efeito do dossel vegetativo",
        "dados_terceiros":[
            "Modelo geoidal: EGM2008 - ICGEM"
        ]
    }
}

