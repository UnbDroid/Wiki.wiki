# Sobre o Raspberry Pi

Muito comparado ao Arduino, o Raspberry Pi é uma placa também utilizada para controle de periféricos que possui além de portas GPIO conexões HDMI e USB para recursos visuais e utiliza como base um Sistema Operacional totalmente funcional.

# Instalando o Sistema Operacional

O Raspberry utiliza um cartão SD para armazenar o Sistema Operacional, logo, precisamos "queimar" o Sistema Operacional em um cartão SD.

1. Baixar o SO através deste [link](https://www.raspberrypi.org/downloads/).
2. Para queimar a imagem do SO, basta seguir o tutorial neste [link.](https://www.raspberrypi.org/documentation/installation/installing-images/linux.md) (Para Linux)
3. Inserir o SD no Rasp e sair programando adoidado

# Como programar para Raspberry

As placas Rasp são mini-computadores, logo, tudo o que você conseguir instalar em um debian normal você possivelmente conseguirá instalar para o rasp (Atenção ao espaço né djoido), logo, podemos programar em python, c, c++ e mais.

No entanto, para utilizar o Raspberry do jeito que gostamos, precisamos de acesso às suas portas GPIO (quem lembra o que é GPIO?), há um maior suporte para acessar essas portas quando programamos em python, mais especificamente utilizando a biblioteca RPi.GPIO, logo, será o que vamos utilizar nesse tutorial.

# Acesso aos pinos diretamente