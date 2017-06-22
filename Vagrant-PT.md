# Abiente de Desenvolvimento Virtual - Vagrant

> Indice
> * [Pré Requisitos](#pre-requisitos)
> * [Pre Instalado na máquina virtual](#pre-instalado-na-maquina-virtual)
> * [Modo de utilização](#modo-de-utilizacao)
> * [Descrição das configurações atuais](#descricao-das-configuracoes-atuais)
> * [Executando o servidor da aplicação](#executando-o-servidor-da-aplicacao)

## Pre Requisitos
> * Virtualbox e as guest additions [here](https://www.virtualbox.org/wiki/Downloads)
> * Cygwin [here](https://cygwin.com/) (com openssh - procurar em net nos plugins)
> * Vagrant (versao 1.95 [here](https://www.vagrantup.com/downloads.html))

## Pre Instalado na Maquina Virtual
> * MySql
> * nodejs
> * Base de dados do projecto (quando se carrega a máquina, fará download do dump e cria a BD)
> * yarn (pode ser utilizado como alternativa ao npm)
> * nginx (servidor web, utilizado pela equipa de testes)
	
## Modo de Utilizacao
> * Criar uma pasta PSI no disco C: (na raíz de preferência para evitar problemas com paths longos)
> * Clonar as pastas das diversas áreas do projecto no git para dentro desta pasta
> * Abrir a linha de comandos do windows em modo de administrador e aceder a esta pasta (ex.: **cd\psi**)
> * Copiar da pasta da api a Vagrant file (ex. **copy projectary-api\Vagrantfile.***)
> * Para montar a Vagrantfile, fazer **-> vagrant up**
> * Para eliminar uma Vagrant machine existente fazer **-> vagrant destroy**
> * Para atualizar a máquina virtual para a ultima versão fazer **-> vagrant box update**
> * A pasta onde se encontra a Vagrantfile será partilhada entre SO host e guest, logo, todas as 
	pastas do project que foram clonadas estarão acessiveis para ambos os sistemas, permitindo a sua
	sincronização dentro da máquina virtual muito facilmente
> * Aceder à máquina virtual (não necessitam executar a Virtualbox, já que a Vagrant encarrega-se de a correr
em background) fazer **-> vagrant ssh** `(necessário o cygwin nesta fase para poder aceder por ssh)`
> * Dentro da máquina, a pasta partilhada (e respetivas sub pastas) estão em **/vagrant**. Fazer -> **cd /vagrant**
> * Para sair da máquina virtual (shell de linux), fazer **-> exit**
> * Para parar a máquina virtual (na linha de comandos do windows), fazer **-> vagrant halt**
> * Para remover definitivamente o ficheiro da máquina virtual, na linha de comandos do windows, 
fazer **-> vagrant box remove ubuntu/xenial64**

> **ATENÇÃO**
> * Ao fazer **vagrant destroy**, todos os dados que não estejam nas pastas partilhadas, isto é, que existam puramente
na máquina virtual, serão destruidos. Isto inclui a base de dados.

## Descricao das Configuracoes Atuais
> * alteradas credenciais do `root` do mysql para a password `123qwe`
> * alterados os hosts com permissão para aceder ao mysql para todos `(%)`
> * alterado o `bind-address do mysql para 0.0.0.0` e permitir ligação a partir de outros hosts
> * portas redirecionadas : **8080 -> 8080** (backend api) 
> * portas redirecionadas : **3306 -> 33060** (mysql)
> * portas redirecionadas : **4200-> 4200 e 4201-> 4201**(frontend)
> * portas redirecionadas : **80 -> 10000** (nginx - testes)
> * `existe uma linha comentada de não utilização de links simbolicos para quem tiver problemas em 
linha de comandos de windows (de acordo com o André apenas em modo normal, em modo de Admin não dá erro)`
> * Se pretenderem alterar a porta 80 do servidor nginx, o ficheiro de configuração está em 
> **/etc/nginx/sites-enabled** e se estiver a utilizar a configuração por defeito, existe um ficheiro de nome `default`
> nesta pasta. Editar o ficheiro e alterar a porta **80 na directiva server{}** para a porta pretendida. 
> É depois necessário `alterar o ficheiro Vagrantfile` para que o mapeamento coincida com a nova porta e 
> reiniciar o serviço na maquina virtual (**sudo service nginx restart**)

## Executando o servidor da aplicacao
> * Depois de entrar via ssh na maquina virtual, ir a pasta da api -> **cd /vagrant/projectary-api**
> * correr o comando -> **yarn run frontend** (ou o npm de acordo com a preferencia)
> * no browser do sistema operativo host, aceder a **http://127.0.0.1:4200**
 