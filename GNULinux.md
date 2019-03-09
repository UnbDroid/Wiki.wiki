# O que é um Sistema Operacional?

Um Sistema Operacional é um software básico (ou melhor, uma coleção de softwares básicos) responsável pela comunicação entre hardware e software em baixo nível, permitindo uma utilização abstrata do hardware para o usuário. Alguns exemplos de sistemas operacionais são o Windows, MacOs e o GNU/Linux.
Os Sistemas Operacionais baseados em GNU/Linux tem como característica principal o _open source_, ou seja, o código que define o sistema é aberto e pode ser editado e difundido por qualquer um, qualquer pessoa pode escrever um código que represente o _driver_ de um novo modelo de _mouse_ no mercado e liberá-lo para o público, de forma simples e gratuita. Embora o _open source_ seja uma premissa de sistemas operacionais baseados em GNU/Linux, cada distro pode aderir a esta característica de maneira mais ou menos forte.

PS: Linux é o kernel, _núcleo_ do sistema operacional, o projeto GNU contém diversos códigos que realizam tarefas diversas, como drivers e gerenciadores de memórias, os dois em conjunto formam o sistema operacional GNU/Linux que serve de base para diversos Distros atuais.

## Distribuições

Existem várias versões de Sistemas Operacionais baseadas no GNU/Linux, dentre elas:
* Arch - Focada no DIY e software livre
* Debian - Versão Desktop famosa e focada no usuário
* Fedora - Atualizações constantes e cutting-edge software
* LinuxMint - Suporte multimidia grande
* OpenSuse - Utilizado muito para gerenciador servidores
* Ubuntu - Baseado no Debian, também busca um foco no usuário
* Kali - Foco em testes de Hacking

# Organização do GNU/Linux

Sistemas Operacionais baseados no kernel Linux lidam com arquivos utilizando uma árvore para representar os diretórios, sendo a raiz principal o diretório '/'. No gnu/linux tudo é analisado como se fosse um arquivo, mesmo diretórios ou periféricos como o mouse e teclado, eles são todos organizados na árvore da seguinte forma:
* / -> Diretório raiz
* /bin -> Programas simples que importam a funcionalidade mínima do SO
* /boot -> Arquivos e programas necessários para o boot do SO
* /cdrom -> Local utilizado para "montar" cd's de leitura ótica
* /dev -> Armazena os arquivos que representam o hardware do PC
* /etc -> Diversos códigos e arquivos que não faziam sentido em outro local (/etc/shadow contem as senhas dos usuários de forma criptografada :) )
* /home -> Diretório que contém os diretórios dos diferentes usuários do PC
* /lib -> Bibliotecas utilizadas pelo sistema
* /lost+found -> Agrupa arquivos não referenciados pelo Sistema Operacional encontrados durante uma rotina de reparação
* /media -> Periféricos multimídia removíveis
* /mnt -> Periféricos "montados" pelo usuário
* /opt -> Programas opcionais agrupam suas "packages" aqui (Exemplo: ROS)
* /proc -> Contém informações sobre o estado do sistema
* /root -> Diretório princial do super-usuário
* /run -> Guarda informações de runtime
* /sbin -> Mesma coisa que bin, mas para comandos que precisam de autorização do super usuário
* /srv -> Utilizados para guardar arquivos que devem ser disponibilizados por servidor
* /sys -> Parecido com /proc, mas contém informações sobre o sistema
* /tmp -> Arquivos temporários (Ex: Downloads que você só quer ver)
* /usr -> Programas dos usuários, não necessários para o básico do SO
* /var -> Guarda arquivos variáveis que são utilizados ao longo do uso do sistema

Para saber mais [acesse a página da wikipédia sobre isso](https://en.wikipedia.org/wiki/Filesystem_Hierarchy_Standard).

# CLI vs GUI

Basicamente: Graphical User Interface: Fácil de usar, Command Line Interface: Poderosa

# Comandos básicos

* pwd -> Print Working Directory
* cd -> Change Directory (. .. / ~)
* ls -> LiSt
* cat -> ConcAtenaTe
* rm -> ReMove
* rmdir -> ReMove DIRectory
* mv -> MoVe
* mkdir -> MaKe DIRectory
* man -> MANual
* history -> HISTORY
* clear -> CLEAR
* apt/ apt-get -> packet manager (EE: sl)

# Arquivos, permissões e links

Como dito, tudo no linux é analisado como arquivo, e para acessar e modificar determinados arquivos precisa-se de permissão.

links são representações de arquivos em outros locais.

# Input e Output

Para output > (>> concatena) (2> erro output)
Para input <

# Pipe, more, less, grep (filtros), sort

pipe = |
grep = Filtragem
Sort

# Variáveis do ambiente

Variáveis guardam informações sobre o ambiente onde o usuário se encontra, as mais importantes são:
* PATH
* USER
* HOME

Comandos:
* env

# Configurações de usuário (.bashrc)

.bashrc é um arquivo que guarda as configurações de sessões SHELL do usuário, pode-se modificar esse arquivo para alterar configurações básicas do usuário.

# Comunicação

* ssh -> Secure SHell
* ping
* telnet

Easter egg: 
telnet towel.blinkenlights.nl

# Processos

* ps aux
* top
* kill

* &
* fg
* bg

# Editores nativos

vi e nano

# Shell

Shell é a casca do SO, permite que o usuário tenha uma relação direta com ele.
Acho que a mais usada é a BASH (Bourne Again SHell).

Importante: #!/bin/sh (Pode ser usado para outros tipos de programas, por exemplo python)

Terminais virtuais (ctrl + alt + Fx, 1<=x<=7)

# Dicas gerais

alt+tab (alt+')
ctrl+shift+c ou ctrl+shift+v para copiar e colar no terminal
ctrl+shift+t para abrir uma aba do terminal