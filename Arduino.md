
![][arduino_logo]

# Introdução

Arduino é uma plataforma _open source_ voltada para a eletrônica com _hardware_ e _softwares_ de fácil uso geralmente utilizada para prototipagem. Mais informações podem ser obtidas no [site oficial][introduction_page]

# Como funciona?

A programação de placas Arduino é feita através de uma IDE (Integrated Development Environment) utilizando uma linguagem de programação própria. A IDE busca facilitar o acesso à placa e a linguagem própria permite uma programação mais alto nível.

## Sobre a IDE

Pode ser usada uma versão online da IDE, que te permite salvar códigas na nuvem e evitar ter que atualizar os softwares necessários para utilizar placas Arduino, mas existe também a versão _desktop_ da IDE que pode ser baixada neste [link][IDE_desktop], para Windows, Mac OS ou Linux.

## Sobre a linguagem de programação

Bem semelhante a C/C++, existem duas funções principais que definem um código escrito para Arduino, a função _setup()_ e a função _loop()_, no entanto, podem ser implementadas várias funções extras e até utilizar POO nas bibliotecas dos códigos para Arduino.

# Hardwares disponíveis

Existe uma grande quantidade de hardwares relacionados a Arduino, vários modelos de placas com diferentes características e vários modelos de _shields_, que servem para ampliar as funcionalidades de uma placa.
Estes hardwares podem ser vistos na página de [produtos][products] oficial.

# Configurações Iniciais

## Sketchbook

Este é o local onde ficarão seus códigos (Cada código escrito no Arduino cria uma respectiva pasta com o mesmo nome do código) e bibliotecas escritos, para alterar o local, siga "_File>>Preferences_" e edite o campo "_Sketchbook location_".

## Selecionando a placa correta

Vá em "_Tools>>Board_" e seleciona a placa que você está usando atualmente. Para adicionar novas placas, vá em "_File>>Preferences_" e cole o URL do _manager_ da respectiva placa no campo "_Additional Boards Manager URLs_".

## Selecionando a porta correta

Para se comunicar com a placa o seu computador utiliza uma porta USB (_Universal Serial Bus_), vá em "_Tools>>Port_" e selecione a porta a qual sua placa está ligada. Caso não haja nenhuma opção disponível mesmo com a placa conectada, busque os fóruns online sobre esse problema para encontrar uma solução.
PS: No Linux isto pode ser causado por não ter adicionado o usuário ao grupo "_dialout_".
PPS: Arduinos Nanos podem precisar de _drivers_ externos dependendo do produtor.

## Selecionando o _programmer_

Geralmente pode ser utilizada a configuração padrão para enviar o código para a placa, no entanto, caso seja necessário (Memória do bootloader precisa ser utilizada ou _programmer_ não funcionando) pode ser utilizado algum outro método de enviar o código escrito para o Arduino. Mais informações sobre esse assunto podem ser encontradas na web.

# Entendendo um código escrito para Arduino

Abra o exemplo "_Blink_".

## Função _setup()_

## Função _loop()_

# Diferença entre portas analógicas e digitais

## Uso de PWM nas portas digitais

# Leitura e Escrita

## Manipulação de portas _bitwise_

## Monitor Serial

## Resistores de push-up e push-down

## Map

# Interrupções

# Uso de bibliotecas

[arduino_logo]: https://ih0.redbubble.net/image.549005466.5138/mp,550x550,matte,ffffff,t.3u1.jpg
[introduction_page]: https://www.arduino.cc/en/Guide/Introduction
[IDE_desktop]: https://www.arduino.cc/en/Main/Software#download
[products]: https://www.arduino.cc/en/Main/Products