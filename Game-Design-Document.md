#  **Strife of Mythology**

| Versão | Autor | Contato | Data |              
|--------|--------|--------|----------|
| 0.1.0  | Marcelo Martins | strifeofmythology@gmail.com  | 05/04/16 |
| 0.1.1  | Marcelo Martins | strifeofmythology@gmail.com  | 06/04/16 |      
| 0.1.2  | Marcelo Martins | strifeofmythology@gmail.com  | 13/04/16 |       
| 0.1.3  | Marcelo Martins | strifeofmythology@gmail.com  | 27/04/16 |           
 

## Índice
[1. Objetivo do jogo](https://github.com/StrifeOfMythologyTD/SoMTD/wiki/Game-Design-Document#1-objetivo-do-jogo)                                   
[2. História do jogo](https://github.com/StrifeOfMythologyTD/SoMTD/wiki/Game-Design-Document#2-hist%C3%B3ria-do-jogo)                                
[3. Controles do jogo](https://github.com/StrifeOfMythologyTD/SoMTD/wiki/Game-Design-Document#3-controles-do-jogo)         
[4. Requisitos Tecnológicos](https://github.com/StrifeOfMythologyTD/SoMTD/wiki/Game-Design-Document#4-requisitos-tecnol%C3%B3gicos)    


           
######  Histórico de Revisão                                                    
| Autor | Alterações | Data |
|--------|--------|--------|
| Marcelo Martins | Adição das seções 1. ,2. ,3.  | 05/04/16 |
| Marcelo Martins | Adição da seção 4.  | 06/04/16 |         
| Marcelo Martins | Edição das seções 2. e  4. | 13/04/16 |    
| Marcelo Martins | Edição das seções 2. , 3. e  4. | 27/04/16 |
             

## 1. Objetivo do jogo

O SoMTD é um jogo de estilo *Tower Defense*, onde o objetivo é impedir que as *waves* de monstros avancem pela *caminho* utilizando torres que atacam. A medida em que as "waves" são vencidas, elas ficam mais fortes e difíceis. Haverá um recurso que servirá para evoluir e construir torres, e que será obtido  conforme os monstros forem derrotados. 
- Glossário

Wave: Inimigos que nascem em conjunto em momentos do jogo.

Caminho: Caminho pré-determinado que será seguido pelas waves. Caso um inimigo chegue ao fim da trilha, o jogador sofre uma punição.

Tower Defense: Um estilo de jogo onde um jogador deve impedir unidades inimigas de completarem seu objetivo utilizando torres.


## 2. Conceitos do jogo



###### 1. História do jogo
 Ao se iniciar o jogo, o jogador terá uma quantidade de ouro suficiente para colocar torres de forma estratégica, tentando evitar a passagem dos inimigos pela trilha. 
A mudanças de cenários ocorrerá ao decorrer do jogo, a medida em que as torres forem evoluídas, ao chegar em determinado upgrade de uma certa torre, haverá um flash ou uma cortina, indicando a mudança/evolução da era em que se encontrava, mudando a forma de algumas torres e até mesmo do próprio cenário.
O final do jogo pode-se dar de duas formas:                            
  * primeira delas, o jogador posicionou as torres da forma que ele acreditava ser a forma mais estratégica, contudo não era a melhor forma, e ele não conseguiu suportar a *wave*,fazendo com que os inimigos cheguem ao final da trilha, com isso ele irá acumular penalidades, atingindo o máximo de penalidades aparecera a mensagem de “Game Over”;                                              
  * segunda forma, é o jogador posicionar as torres da forma mais estratégica, conseguindo assim, suportar todas as *waves* impostas, caso isso ocorra, ele irá receber uma mensagem de “You Win”. 
     
###### 2. Personagens       
**1.Deuses**    
 A principio haverão três Deuses, onde cada um terá torres específicas , por exemplo:
 * Zeus tem torres com dano alto mas com ataque speed pequeno;
 * Hades tem torres que são boas contra unidades aéreas;
 * Poseidon tem torres que atacam em áreas e causam dano em área

**2.Torres**       
 As torres irão variar de acordo com o Deus que estará lhe ajudando durante a partida. 

**3.Inimigos**    
 Os inimigos serão criaturas mitológicas, como centauros,minotauros e Grifos.      
 Os inimigos podem ter várias categorias, como:      
* Normal: velocidade normal e _health points_ médio;      
* Tank: velocidade lenta e _health points_ alto;      
* Rápidos: velocidade rápida e _health points_ baixo(vem em bando);       
* Aéreos: só torres específicas podem acertá-los, _health points_ normal e velocidade normal.      


## 3. Controles do jogo

- Ao começar o jogo, o jogador apenas poderá colocar torres nos locais designados do mapa. 
- As torres que estarão disponíveis dependerá do quanto de ouro que ele terá. 
- Ele terá a opção de dar upgrades nas torres,que dependerá dos recursos obtidos até aquele momento do jogo.
- Haverá um menu, onde ele poderá escolher entre retomar o jogo ou ir para o menu inicial.
- O jogo todo será controlado através do '_mouse_':        


![Mouse](http://imgur.com/Fg7JyPb.jpg)            

1. Botão esquerdo:         
 * - Seleção do menu;       
 * - Escolha de Deuses;    
 * - Seleção de torres;    

## 4. Telas



## 5. Requisitos Tecnológicos


- Os Requisitos que serão utilizados no jogo serão:    

* O jogo será construído utilizando a linguagem de programação C++ 11;         
* Utilizaremos a SDL2 para a parte gráfica e áudio;
* O compilador que será utilizado, será o G++;           
* Utilizaremos um Sistema Operacional Linux, podendo ser utilizada a distribuição de sua preferência;
* Será utilizado a ferramenta [Aseprite](http://www.aseprite.org/) para o desenho;           
- A princípio o jogo não possuirá um editor de níveis;
- A princípio o jogo permitirá a utilização de um _cheat_ para a adição de gold para a exibição de torres e upgrades dessas, e outro que permitirá o desbloqueio de torres mais fortes, para uma exibição mais rápida, caso seja necessário.