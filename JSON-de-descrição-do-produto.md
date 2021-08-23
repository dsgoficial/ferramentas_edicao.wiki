# JSON de Descrição do Produto

Para cada produto a ser exportado é necessário a descrição de suas propriedades utilizando o JSON padronizado nesta seção.

Atributo | Atributo no JSON | Características / Exemplos
| ------ | ------ | ------ |
Índice de nomenclatura | inom | Ex: SF-22-Y-C-I-1
Nome | nome | Ex: Rio Laranjaí. Em caso de MI sem nome utilizar por exemplo "MI-2753-1"
Conjunto de imagens | imagens | Lista com as imagens utilizadas para carta ortoimagem. Possui atributos *caminho_imagem*, *caminho_estilo*, *epsg*, *nodata*
Caminho da imagem | caminho_imagem | Ex: E:\\carta_ortoimagem\\imagem.tiff
Caminho do estilo | caminho_estilo | Atributo opcional que define o caminho para o estilo da imagem em QML. Ex: E:\\carta_ortoimagem\\estilo_imagem.qml
EPSG da imagem | epsg | Ex: 4326
Nodata da imagem | nodata | Atributo opcional que define o valor do nodata. Ex: 0
Conexão do banco de dados | banco | Atributos para definição da conexão com banco de dados: *servidor*, *porta*, *nome*
Descrição Fases | fases | Lista com as informações de nome da fase e executantes. Possui atributos *nome*, *executantes*
Nome da fase | nome | Ex: Imageamento, Processamento Digital de Imagens, Aquisição Vetorial, Validação, Edição
Executantes | executantes | Lista com os executantes de uma determinada fase. Possui atributos *nome* e *ano*
Nome do executante | nome | Ex: Diretoria de Serviço Geográfico - 1º CGEO
Ano de execução | ano | Ex: 2020
Descrição dos sensores | sensores | Lista com a descrição dos sensores utilizados. Possui atributos *tipo*, *plataforma*, *nome*, *resolucao*, *bandas*, *nivel_produto*
Tipo de sensor | tipo | Ex: Multiespectral
Plataforma | plataforma | Ex: Orbital, Aerotransportada
Nome de sensor | nome | Ex: Worldview-2, Worldview-3, Sentinel 2, CBERS-4A
Resolução geométrica | resolucao | Ex: 0,50 m
Bandas utilizadas | bandas | Composição de bandas utilizada. Ex: 5-3-2
Nível do produto | nivel_produto | Ex: Standard, WPM-L4
Informações técnicas do produto | info_tecnica | Possui atributos *pec_planimetrico*, *pec_altimetrico*, *datum_vertical*, *origem_dados_altimetricos*
PEC Planimétrico | pec_planimetrico | Ex: A
PEC Altimétrico | pec_altimetrico | Ex: A
Datum Vertical | datum_vertical | Ex: Imbituba - Santa Catarina
Origem dos dados altimétricos | origem_dados_altimetricos | Ex: Cartas topográficas na escala 1:50.000


Exemplo de preenchimento do JSON de descrição do produto:

```json
{
    "inom": "SF-22-Y-C-I-1-NE",
    "nome": "MI-2753-1-NE",
    "imagens": [
        {
            "caminho_imagem": "E:\\ortoimagem\\495_mosaico_rgb.ecw",
            "caminho_estilo": "",
            "epsg": "4326",
            "nodata": ""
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