## Placas e Sensores
<div>
<div>Decidimos pela utilização de três placas fabricadas, uma feita para a alimentação de todos os componentes, uma apenas para o Arduíno e suas conexões e uma última para conectar o Driver dos motores. O uso de placas fabricadas permite tanto uma organização melhor dos fios e pontos de conexão quanto uma maior certeza na fixação dos fios em cada porta, principalmente ao se comparar com jumpers.
</div><div><img align="right" src="https://raw.githubusercontent.com/UnbDroid/pa-oca/dev/Imagens/12.jpg" alt="Placa de Controle" width="390" height="220" border="10" /> </div></div>
<br>

Além dessas PCBs e seus componentes respectivos, também preparamos uma outra estrutura que contém LEDs e chaves, quatro de cada, sendo possível ligar cada componente individualmente.

No projeto inicial envisionamos o uso do arduíno para ser o cérebro principal do robô por ser um microcontrolador, o que agiliza o processamento de dados entre ele e o Hardware. Para realizar o processamento das imagens da câmera, tivemos as escolha do Raspberry, que facilita a utilização de processos mais complexos (como por exemplo, programar em Python). A comunicação então seria feita pelas portas GPIO do Raspberry, passando informações pro Arduíno.

|QuickRef|
|:-------|
| [Raspberry](https://github.com/UnbDroid/pa-oca/wiki/Eletrônica#raspberry)|
| [Placas Fabricadas](https://github.com/UnbDroid/pa-oca/wiki/Eletrônica#placas-fabricadas)|
| [Sensores](https://github.com/UnbDroid/pa-oca/wiki/Eletrônica#sensores)|
| [Fios](https://github.com/UnbDroid/pa-oca/wiki/Eletrônica#fios)|
| [Bateria](https://github.com/UnbDroid/pa-oca/wiki/Eletrônica#bateria)|


### Raspberry
<div>
<div><img align="right" src="https://www.bigmessowires.com/wp-content/uploads/2018/05/Raspberry-GPIO.jpg" alt="GPIO Rasp" width="300" height="220" border="10" /> </div>
<div>Sendo um microprocessador, o Raspberry permite utilizar linguagens diversas, como o Python, que foi utilizada para fazer o processamento da visão do robô.
Existem alguns procedimentos padrões para permitir a comunicação com o raspberry por meio de computador remoto, mas estes estão bem documentados (LINK)
A comunicação com o Arduíno foi feita utilizando as portas 35 e 37, apenas como meio de indicar o início do processamento de visão e eventualmente seu término. Utilizamos a fileira 34->40 para ligar os Leds identificadores necessários à competição e a porta USB para a câmera.
</div>
</div>
<br>
Inicialmente pensávamos em fazer uma comunicação mais robusta entre ele e o Arduíno, mas esse método se provou bem mais simples de implementar, com poucas dificuldades.

### Placas fabricadas
<div>
<div><img align="right" src="https://raw.githubusercontent.com/UnbDroid/pa-oca/dev/Imagens/8.jpg" alt="Placa de Alimentação" width="295" height="220" border="10" /> </div>
<div>Para a fabricação das Placas, seguimos o tutorial encontrado em (LINK). Foram encontrados poucos problemas na maior parte das placas, com apenas algumas correções de descontinuidade consertadas com solda. Para a placa do drive, também engrossamos as trilhas que levam ao motor, para compensar as maiores correntes. <br>
No geral, o método adotado deu bastante trabalho, sendo um processo bem longo. Mas com paciência, se provou ter uma boa confiabilidade.
</div>
</div>
<br>
Um problema enfrentado que deve ser melhor observado em projetos futuros foi a altura dos componentes escolhidos para as placas, que por pouco não interferiu com o resto do projeto, e o espaçamento entre os componentes, que acabaram ficando extremamente próximos uns dos outros.

### Sensores
_(Porque trocamos de LDR pra IR, problemas com os outros sensores, o que deu certo)_

### Fios
_(Como decidimos na organização e cores, se foi bom ou ruim, etc)_

### Bateria
_(Escolha, problemas, tempo de atuação)_