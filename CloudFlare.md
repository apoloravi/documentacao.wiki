Cliente desktop Linux
​Passos para instalar
Encontre o repositório de configuração.
Instale o cloudflare-warppacote dependendo da sua distro:
SO baseado em apt (por exemplo, Ubuntu)sudo apt install cloudflare-warp
SO baseado em yum (por exemplo, CentOS ou RHEL)sudo yum install cloudflare-warp
​Usando WARP
A interface da linha de comando é a principal forma de usar o WARP.

​Conexão Inicial
Para se conectar pela primeira vez, você deve ligar registerprimeiro:

Cadastre o cliente warp-cli register
Conectar warp-cli connect
Execute curl https://www.cloudflare.com/cdn-cgi/trace/e verifique sewarp=on
​Fique sempre conectado
Se quiser ficar sempre conectado ao WARP, você deve ligar enable-always-on. Este é o CLI equivalente a alternar a chave seletora para a posição ligado em nossos aplicativos GUI.

Corre warp-cli enable-always-on
​Modos de alternância
Você pode usar warp-cli set-mode --helppara obter uma lista dos modos entre os quais alternar. Por exemplo:

O modo Somente DNS via DoH seria realizado com warp-cli set-mode doh
WARP com DoH warp-cli set-mode warp+doh
​Usando 1.1.1.1 para famílias
O cliente Linux suporta todos os modos 1.1.1.1 for Families com WARP ativado ou no modo somente DNS puro

Famílias desligadas warp-cli set-families-mode off
Proteção contra malware warp-cli set-families-mode malware
Malware + conteúdo adulto warp-cli set-families-mode full
​Comandos adicionais
Uma lista completa de todos os comandos suportados pode ser encontrada executando warp-cli --help

​Comentários
Você pode encontrar os logs necessários para depurar problemas do WARP executando sudo warp-diag. Isso colocará um warp-debugging-info.ziparquivo no caminho a partir do qual você executou o comando.

Para relatar bugs ou fornecer feedback para a equipe, use o comando sudo warp-diag feedback. Isso enviará um tíquete de suporte.