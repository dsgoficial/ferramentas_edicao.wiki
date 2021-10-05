# Plugin de Edição

O plugin de edição possui uma interface bastante simples, similar à mostrada na foto a seguir:

![img da interface](https://raw.githubusercontent.com/wiki/1cgeo/plugin_edicao/img/interface.png)

Na caixa *Selecione o tipo de produto*, o usuário poderá escolher dentre duas opções, Carta Ortoimagem ou Carta Topográfica

No campo *Selecione os arquivos de configuração dos produtos*, o usuário deverá selecionar um ou múltiplos arquivos no formato JSON, devidamente configurados de acordo com as seções [Requisitos para carta ortoimagem](https://github.com/1cgeo/plugin_edicao/wiki/Requisitos-para-carta-ortoimagem) e [Requisitos para carta topográfica](https://github.com/1cgeo/plugin_edicao/wiki/Requisitos-para-carta-topografica). Cada arquivo JSON é interpretado pelo plugin como um novo produto a ser exportado.

No terceiro campo, *Selecione a pasta para exportação dos arquivos*, o usuário deverá indicar a pasta na qual os arquivos exportados serão salvos.

O último campo, *Configurações de exportação*, definirá os formatos de arquivos gerados no processo de exportação. Por default, o plugin sempre exportará um arquivo no formato pdf. Caso a opção *Exportar Geotiff* seja selecionada, o plugin exportará um arquivo PDF e um arquivo Geotiff.

O arquivo Geotiff por padrão possui EPSG:4674, compressão JPEG e interpretação YCbCr.

# *Processing*

O *plugin* conta com ferramenta disponibilizada como *processing*, que pode ser acessada através da aba da **Caixa de Ferramentas de processamento** no QGIS. 

## Configurar para o preparo de edição
Parâmetros:
- Tipo da carta (Carta Ortoimagem ou Carta Topográfica)
- Modo (Carta Principal ou Carta Mini)

Baseado no tipo e no modo escolhido, o algoritmo remove as camadas não previstas, ordena camadas e aplica os estilos.

# Uso por linha de comando

Em desenvolvimento.