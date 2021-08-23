## Modelagem

## Metodologia de aquisição

## JSON de descrição do produto

Para cada produto a ser exportado é necessário a descrição de suas propriedades utilizando o JSON padronizado nesta seção.

Atributo | Atributo no JSON | Características / Exemplos
| ------ | ------ | ------ |
**Índice de nomenclatura** | **inom** | Ex: SF-22-Y-C-I-1
**Nome** | **nome** | Ex: Rio Laranjaí. Em caso de MI sem nome podemos utilizar seu MI: "MI-2753-1", por exemplo
**Cabeçalho** | cabecalho | Atributo opcional. Caminho do arquivo no formato qpt que é inserido na parte superior esquerda da carta. Verificar [exemplo](https://github.com/1cgeo/plugin_edicao/blob/master/map_generator/produtos/common/header.qpt)
**Créditos** | projeto | Atributo opcional. Caminho do arquivo no formato qpt que é inserido na parte inferior esquerda da carta. Verificar [exemplo](https://github.com/1cgeo/plugin_edicao/blob/master/map_generator/produtos/common/creditsDSG.qpt)
**Território internacional** | **territorio_internacional** | Define se o produto engloba alguma área internacional. Valores possíveis: *true* ou *false*
**Acesso restrito** | **acesso_restrito** | Define se o produto é de acesso restrito. Valores possíveis: *true* ou *false*
**Escala** | **escala** | Atributo opcional. Quando o *inom* não é indicado, este atributo deve ser utilizado para indicar a escala do produto. Valores possíveis: 25000, 50000, 100000, 250000
**Centro da carta** | *center* | Atributo opcional. Quando o *inom* não é indicado, este atributo deve ser utilizado para indicar a localização do produto. Possui dois atributos: longitude e latitude
Latitude | latitude | Ex: 63.2
Longitude | longitude | Ex: 1.2
**Classes complementares** | **classes_complementares** | Atributo opcional. Lista com classes a serem mostradas na carta. As classes definidas aqui, junto com as classes obrigatórias, serão renderizadas na carta. Ex: ['elemnat_ponto_cotado_p','infra_pista_pouso_l']
**Conexão do banco de dados** | **banco** | Definição da conexão com banco de dados. Possui atributos *servidor*, *porta*, *nome*
Servidor | servidor | Servidor no formato de texto. Ex: "99.125.798.86"
Porta | porta | Porta no formato de texto. Ex: "5432"
Nome | nome | Nome do banco de dados
**Descrição das fases** | **fases** | Lista com as informações sobre as fases de produção e respectivos executantes. Possui atributos *nome* e *executantes*
Nome da fase | nome | Ex: Imageamento, Processamento Digital de Imagens, Aquisição Vetorial, Validação, Edição
Executantes | executantes | Lista com os executantes de uma determinada fase. Possui atributos *nome* e *ano*
Nome do executante | nome | Ex: Diretoria de Serviço Geográfico - 1º CGEO
Ano de execução | ano | Ex: 2020
**Informações técnicas do produto** | **info_tecnica** | Informações técnicas sobre o produto.Possui atributos *pec_planimetrico*, *pec_altimetrico*, *datum_vertical*, *origem_dados_altimetricos*
PEC Planimétrico | pec_planimetrico | Ex: A
PEC Altimétrico | pec_altimetrico | Ex: A
Datum Vertical | datum_vertical | Ex: Imbituba - Santa Catarina
Origem dos dados altimétricos | origem_dados_altimetricos | Ex: Cartas topográficas na escala 1:50.000