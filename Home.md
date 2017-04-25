Roteiro de instalação do Virtuoso Open source.

Para a execução do Banco de dados Virtuoso Open source  neste projeto optou se pela criação de uma maquina virtual utilizando o Oracle VM Virtualbox versão 5.1.20 disponível em < http://www.oracle.com/technetwork/pt/server-storage/virtualbox/downloads/index.html > acessado no dia 24/ 04 / 2017 onde foi instalado o UBUNTO 16.04 LTS. 

Após concluída a configuração da maquina virtual e a instalação do UBUNTO 16.04 lts iniciamos o acesso ao mesmo para a instalação do banco de dados Virtuoso versão 06.01.3127 para a instalação foram executados os seguintes passos:

1º passo: 

Acessar o terminal do Linux e atualizar as listas de pacotes disponíveis a partir do comando      " sudo apt-get update ".

2º passo:

Instalar o pacote aptitude que assim como o apt-get trata se de uma interface de instalação de pacotes no Linux, para isto utiliza se o comando " sudo apt install aptitude ".

3º passo:

Executar o comando " aptitude install virtuoso-opensource " para que os pacotes sejam baixados e instalados.

Observe que em um dado momento da instalação é solicitada a criação de uma senha para os usuarios dba ( administrador de banco de dados ) e dav ( administrador de sistemas de arquivos WebDav ) do sistema de bancos de dados do virtuoso. Caso deixe em branco o sistema não será iniciado após a conclusão da instalação.

Feito isto após alguns instantes a instalação será concluída sendo criada uma instancia do virtuoso no sistema o colocando em execução. 

a partir de então você poderá acessar sua interface web utilizando seu navegadorpelo endereço " localhost:8890 ".
