## Reunião do dia 13/08/2018
*Estudamos e alteramos os códigos do tutorial de platformer 2d da Godot.
*Invertemos o movimento do personagem e tentamos fazer o sistema de puxar/empurrar caixas (que ainda possui problemas: a caixa não desliza da maneira que queríamos).

## Reunião do dia 15/08/2018
* Temos um personagem com atributos que definem se o movimento é espelhado horizontalmente, verticalmente ou ambos. Ele também consegue puxar e empurrar caixas.
* Temos botões que funcionam quando pressionados e alavancas com as quais o jogador pode interagir.
* Temos uma tentativa de implementação de um chão quebrável (há alguns problemas com a função free()).

## Reunião do dia 20/08/2018
* A física do movimento do personagem foi melhorada.
* Consertamos alguns bugs de colisão com a caixa.
* Temos um tileset provisório.
* Temos um endgoal e conseguimos mudar de fase.
* Tentamos arrumar a colisão dos chãos quebráveis.

## Reunião do dia 22/08/2018
* Temos duas telas com câmeras que seguem o jogador e seu clone.
* O jogador agora pode morrer por queda ou se encostar em tiles especiais, como lava.
* Temos um tileset melhorado e assets para o player, endgoal, caixa, lava, água e paredes.

## Reunião do dia 27/08/2018
* Temos um menu de seleção de fases desbloqueáveis e um arquivo que salva (permanentemente) o progresso do jogador.
* Temos assets para botões e alavancas.
* Nosso endgoal foi alterado para suportar mais de um jogador.
* O jogador agora tem sua velocidade diminuída dependendo do terreno onde se encontra (fica mais lento na água, por exemplo).
* Temos um menu principal com as opções de continuar, selecionar fase, opções, créditos e sair do jogo.
* Aumentamos a resolução do jogo.

## Reunião do dia 29/08/2018
* Temos menus mais bonitos, com botões de voltar e uso do teclado para selecionar as opções.
* Nosso tile de água agora funciona melhor para tiles adjacentes.
* O Stage Manager agora pode receber informação da quantidade de câmeras/repartições necessárias em cada fase.
* Mecânica dos clones parcialmente implementada.

## Reunião do dia 03/09/2018
* Sistema de clones finalizado.
* Arquivos foram organizados em diretórios.
* Confirmação para sair no menu in-game, bug fixes nos menus.
* Temos plataformas de pulo (one-way) e plataformas que se movem.
* Botões e alavanca agora servem para objetos genéricos.
* Espinhos acionáveis implementados.
* Começamos a fazer as fases iniciais de tutorial do jogo.

## Reunião do dia 05/09/2018
* Caixa não fica mais presa em certos lugares.
* Sistema de clones arrumado (número máximo de clones, interação deles com objetos e reset completo da fase ao criá-los).
* Física do player em cima da plataforma móvel consertada.
* Sprite do player e sua animação de morte agora estão espelhadas.
* Temos um menu para checagem dos controles do jogo dentro do menu de pause.
* Continuação da criação de fases tutoriais.

## Reunião do dia 10/09/2018
* Duas novas fases estão em progresso.
* Player agora pode morrer esmagado.
* Tile adicional de chão adicionado.
* Consertado bug com espelho do player.
* Alavancas e botões agora emitem sinais para grupos de Nodes.