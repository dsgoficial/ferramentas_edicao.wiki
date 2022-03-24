# Descrição do uso

O plugin de edição pode ser executado de maneira "desacoplada" da interface do QGIS. Ou seja, não é necessário abrir o QGIS para realizar a exportação. Isso pode ser benéfico na prototipagem da exportação para uso em outras ferramentas.

O canal de entrada da execução _headless_ é o arquivo setup_env.bat para computadores com o sistema operacional Windows. Outros sistemas operacionais como Linux e MacOS serão suportados em breve.

Os parâmetros que podem ser passados na linha de comando são:

Parâmetro | Abreviação | Descrição / exemplos
| ------ | ------ | ------ |
Pasta de instalação do QGIS | Não há | Caminho de instalação do QGIS envolvido por aspas duplas. Ex: "C:\Program Files\QGIS 3.22.1"
Usuário do banco de dados | -l | Login do banco de dados a ser utilizado na exportação do produto
Senha do banco de dados | -s | Senha do banco de dados a ser utilizado na exportação do produto
Host do proxy | -ph | Endereço do proxy para acesso a serviços na internet. Ex: 10.21.123.54 
Porta do proxy | -pp | Porta do proxy para acesso a serviços na internet. Ex: 2000
Usuário do proxy | -pu | Usuário do proxy para acesso a serviços na internet.
Senha do proxy | -ppass | Senha do proxy para acesso a serviços na internet.
Pasta de exportação | -ef | Pasta na qual os produtos (pdf e/ou tiff) serão exportados. Deve ser envolvido por aspas duplas. Ex: "C:\Users\usuario\Documents\export"
Tipo do produto | -t | Tipo do produto a ser exportado. Opções possíveis: carta_ortoimagem,carta_topografica,carta_om
Caminho dos arquivos JSON | -j | Caminho do arquivo json que contém as configurações para exportação do mapa. Deve ser encapsulado por aspas duplas. Esse parâmetro aceita múltiplos arquivos, basta separá-los com espaço. Exemplo: "C:\Users\usuario\Documents\teste1.json" "C:\Users\usuario\Documents\teste2.json"
Exportar Geotiff | et | Flag que determina se o mapa será exportado em formato Geotiff. Por padrão, o plugin apenas exporta o mapa no formato pdf. Note que esse parâmetro não possui argumentos


Modelo do comando a ser executado em computadores com Windows:
```
.\setup_env.bat *Pasta de instalação do QGIS* -l *Usuário do banco de dados* -s *Senha do banco de dados* -ph *Host do proxy* -pp *Porta do proxy* -pu *Usuário do proxy* -ppass *Senha do proxy* -ef *Pasta de exportação* -t *Tipo do produto* -j *Caminho do(s) arquivos .json de configuração* -et *Flag que define a exportação de arquivo tif*
```

Exemplo:
```powershell
.\setup_env.bat "C:\Program Files\QGIS 3.22.1" -l usuario -s senha -ph 10.25.160.10 -pp 2000 -pu usuario_proxy -ppass senha_proxy -ef "D:\export" -t carta_om -j "C:\Users\usuario\Documents\teste.json" -et