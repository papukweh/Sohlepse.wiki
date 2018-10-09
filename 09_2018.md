# Reuniões de Setembro

**1. [03/09/2018](#1)**

**2. [05/09/2018](#2)**

**3. [10/09/2018](#3)**

**4. [12/09/2018](#4)**

**5. [17/09/2018](#5)**

**6. [19/09/2018](#6)**

**7. [24/09/2018](#7)**

**8. [26/09/2018](#8)**

<a name="1"></a>
## Reunião do dia 03/09/2018
* Sistema de clones finalizado.
* Arquivos foram organizados em diretórios.
* Confirmação para sair no menu in-game, bug fixes nos menus.
* Temos plataformas de pulo (one-way) e plataformas que se movem.
* Botões e alavanca agora servem para objetos genéricos.
* Espinhos acionáveis implementados.
* Começamos a fazer as fases iniciais de tutorial do jogo.

<a name="2"></a>
## Reunião do dia 05/09/2018
* Caixa não fica mais presa em certos lugares.
* Sistema de clones arrumado (número máximo de clones, interação deles com objetos e reset completo da fase ao criá-los).
* Física do player em cima da plataforma móvel consertada.
* Sprite do player e sua animação de morte agora estão espelhadas.
* Temos um menu para checagem dos controles do jogo dentro do menu de pause.
* Continuação da criação de fases tutoriais.

<a name="3"></a>
## Reunião do dia 10/09/2018
* Duas novas fases estão em progresso.
* Player agora pode morrer esmagado.
* Tile adicional de chão adicionado.
* Consertado bug com espelho do player.
* Alavancas e botões agora emitem sinais para grupos de Nodes.

<a name="4"></a>
## Reunião do dia 12/09/2018
* Agora há um separador entre o lado real e o espelho.
* Colocamos um raycast em cada pé do player para que ele conseguisse pular estando nas pontas dos tiles.
* Pulo em plataforma one-way arrumado.
* Modo diferente de ativar botões e alavancas.
* Um objeto pode ser acionado por dois botões diferentes.
* Mais uma fase tutorial pronta.

<a name="5"></a>
## Reunião do dia 17/09/2018
* Mais uma fase em progresso.
* Correção de bugs (ou tentativa de): botões que precisam ficar pressionados, caixas que não são empurradas quando deveriam, colisões bugadas.
* Mudança no sistema de pulo - agora é um action_just_pressed()
* Edição de fases anteriores para ficarem compatíveis com os novos botões.

<a name="6"></a>
## Reunião do dia 19/09/2018
* Brainstorm para a possível história.
* GDD atualizado.
* Tentativa de correção de bugs: dessincronização do player e caixas travadas.
* Água arrumada com o novo sistema de pulo.
* Plataformas que se movem com possibilidade de pulo de baixo para cima (one-way).
* Plataformas estáticas agora evitam pulo duplo.
* Início da modularização dos labels nos tutoriais.
* Começamos a mudar o tutorial para primeira pessoa.

<a name="7"></a>
## Reunião do dia 24/09/2018
* Definimos os acontecimentos principais da história assim como o cenário, natureza das "cutscenes" e estrutura de atos.
* Tentativa de separar fases teste de fases definitivas (pode ou não ter quebrado tudo).
* Menu ainda mais modularizado.
* Tentativa de arrumar plataformas que se movem one way.
* Início de criação de 3 novas fases.

<a name="8"></a>
## Reunião do dia 26/09/2018
* Definimos a ordem e quantidade de fases.
* Listamos os assets finais.
* Definimos melhor as cutscenes do jogo.
* Testamos a possibilidade de portar nosso jogo para Godot 3.1 Alpha (conserta o problema das plataformas que se movem mas quebra outras coisas).