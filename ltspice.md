![][ltspicelogo_page]

## Introdução

O LTspice é um software de simulação de circuitos gratuito da Linear Technology (LTC).

A [pagina oficial][official_page] contém mais informações e o link para download.

Como qualquer programa, o LTspice possui [atalhos][atalhos_page] do teclado que facilitam sua manipulação.

## Esquemático

* Para criar um novo projeto basta ir em _file->new schematic_ ou utilizar o atalho do teclado _Ctrl + N_.
* Para adicionar um componente ao seu esquemático você deve ir em _Edit->Component_ ou utilizar o atalho do teclado _F2_.
* * É possível abrir pelo próprio programa os datasheets dos componentes segurando _Ctrl_ e clicando com o _botão direito do mouse_ no componente. 
* Para editar as atribuições de um componente é só clicar com o _botão direito do mouse_ em cima dele.
* * É possível selecionar modelos já descritos no programa clicando no botão _selecionar componente_.

## Simulação

* Para simular você deve clicar em _Edit->SPICE Analysis_ e escolher a opção adequada ao seu circuito.
* **Tipos de análise.**
* * `DC operation point:` Para circuitos com fonte DC, disponibiliza um quadro resumo contendo tensão de cada e nó e a corrente que passa em cada componente.
* * `Transient:` Resposta no tempo para qualquer tipo de circuito, sendo necessário colocar o tempo de início, tempo final e o intervalo de tempo.
* * `DC Sweep:` Para circuitos com fonte DC, disponibiliza a relação da tensão de um nó ou corrente que passa em um componente com a mudança da tensão de entrada.
* * `AC Analysis:` Para circuitos com fonte AC, disponibiliza a resposta em frequência do circuito.
* * `Noise:` Disponibiliza resposta de som para circuitos amplificadores.
* * `DC Transfer:` Para circuitos DC, disponibiliza a função de transferência.
* Para a executar a simulação clique em _Simulate->Run_.
* **Comandos para visualização dos gráficos decorrentes das simulações.**
* * Para visualizar a corrente clique com o _botão esquerdo do mouse_ em cima de um componente.
* * Para visualizar a tensão de um nó clique com o _botão esquerdo do mouse_ em cima de um nó.
* * Para visualizar a potencial aperte _Alt_ e clique com o _botão esquerdo do mouse_ em cima de um componente.

[official_page]:https://www.analog.com/en/design-center/design-tools-and-calculators/ltspice-simulator.html
[ltspicelogo_page]:http://kevinz.sdf.org/hope/labs/simulation/lt_logo.png
[atalhos_page]:https://www.analog.com/media/en/simulation-models/spice-models/LTspice_ShortcutFlyer.pdf?modelType=spice-models

