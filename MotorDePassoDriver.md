# Introdução

O Driver do motor de passo serve para controlar o motor de passo de forma simplificada.

Motores de passo puxam muita corrente e às vezes não é possível que essa corrente passe por esse arduino, então precisa de um módulo para fazer o controle do motor de passo.

É possível fazer o controle através de ponte H, mas o código fica bem mais complexo visto que o trabalho que um driver específico faria, devermos fazer à mão no código do arduino.

# Tipos e características de motor de passo

Existem diferentes tipos de motor de passo. Suas especificações consistem principalmente apenas no torque que tais motores fornecem.

No [site da Robocore][Robocore_NEMA_page] você pode encontrar diversos motores de passo, a mais comum denominação é o NEMA. O nome NEMA significa National Electrical Manufacturers Association. Logicamente você pode encontrar mais procurando na internet.





# Tipos de Driver

## Ponte H

<img width="350" alt="PonteH" src="https://uploads.filipeflop.com/2017/07/SDAS.jpg">

Veja o vídeo explicando o funcionamento principal da ponte H, video teórico: [Video][ponteH_youtubepage]

Tem também a página da FilipeFlop que ensina como utilizar a ponte H: [Tutorial][ponteH_tutorialpage]

## A4988

<img width="350" alt="A4988" src="https://ae01.alicdn.com/kf/HTB1Hfn4PpXXXXX2XXXXq6xXFXXXM/220871072/HTB1Hfn4PpXXXXX2XXXXq6xXFXXXM.jpg">

Datasheet do componente: [Datasheet][A4988_datasheet_page]

Tutorial de como utilizar esse drive: [Tutorial][A4988_tutorialpage]

Mais informações também tem no site da Pololu: [Pololu][A4988_pololupage]


## DRV8825

<img width="350" alt="DRV8825" src="https://cdn.awsli.com.br/800x800/78/78150/produto/16361367/0102b8c2ad.jpg">

Datasheet do componente: [Datasheet][DRV8825_datasheet_page]

Tutorial de como utilizar esse drive: [Tutorial][DRV8825_tutorialpage]

Mais informações também tem no site da Pololu: [Pololu][DRV8825_pololupage]

## Outros tipos

<img width="350" alt="Outros" src="https://s3-sa-east-1.amazonaws.com/robocore-lojavirtual/1018/images/1018_1_H.png?20181221161431">


Logicamente existem também outros tipos de drivers que fazem o controle do motor de passo. Para motores que demandam mais corrente e fornecem mais torque, os drivers **A4988** e **DRV8825** não dão conta do recado e por isso é necessário pesquisar drivers mais potentes, e bem provavelmente serão maiores e com dissipadores de calor maior, podendo ter inclusive coolers.

Você pode encontrar diversos drivers no site da Robocore: [Robocore][Robocore_page]




[Robocore_NEMA_page]: https://www.robocore.net/loja/busca/NEMA

[ponteH_youtubepage]: https://youtu.be/wHr3JmXi_Ts
[ponteH_tutorialpage]: https://www.filipeflop.com/blog/motor-dc-arduino-ponte-h-l298n/

[A4988_datasheet_page]: http://www.alldatasheet.com/view.jsp?Searchword=Datasheet%20a4988&gclid=CjwKCAiAyrXiBRAjEiwATI95mT-opkLb0oceaRGTTUVmLebwijv-_d1LpOKUdgvIgnwnx9soCPM-3BoC7YAQAvD_BwE
[A4988_tutorialpage]: https://howtomechatronics.com/tutorials/arduino/how-to-control-stepper-motor-with-a4988-driver-and-arduino/
[A4988_pololupage]: https://www.pololu.com/product/1182


[DRV8825_datasheet_page]: http://www.alldatasheet.com/view.jsp?Searchword=Drv8825&gclid=CjwKCAiAyrXiBRAjEiwATI95mf2fCpz2xnMO6hIRMcnHvlkta11eN3o4QLw55ZsnrHGvrOaSubWs1RoCAD4QAvD_BwE
[DRV8825_tutorialpage]: https://howtomechatronics.com/tutorials/arduino/how-to-control-stepper-motor-with-a4988-driver-and-arduino/
[DRV8825_pololupage]: https://www.pololu.com/product/2133


[Robocore_page]: https://www.robocore.net/loja/drivers-de-motores
