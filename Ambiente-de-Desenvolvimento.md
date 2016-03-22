#### 1. Linguagem de programação - C++
C++ foi a linguagem escolhida por vários motivos, entre eles: oferecer boa performance, possibilitar uso de abstrações (utilizando programação orientada a objetos), ter bibliotecas nativas poderosas (STL) e ser flexível.

#### 2. Compilador ou máquina virtual - G++
G++ é provavelmente o compilador mais popular para o C++. Entre os motivos da escolha, estão o fato de que ele funciona bem com a SDL2, o fato dele ser livre e de ser portável.

#### 3. Linguagem de Script - Ruby
Ruby ao contrário do C++ não tem como ponto forte a performance (ponto não tão importante para scripts), mas por outro lado, é provavelmente a linguagem com maior possibilidade de metaprogramação existente. Além disso, há boas bibliotecas para criação de scripts (como a gem Open3).
 
#### 4. Editor de Texto - Vim/Atom/Sublime
Cada membro do grupo tem seu editor de texto preferido. O Vim embora tenha alta curva de aprendizado apresenta boa performance e, quando dominado, possibilita grande agilidade na edição dos códigos a serem desenvolvidos. O Atom não tem uma performance tão boa quanto o Sublime ou Vim, mas vem evoluindo rapidamente e tem um grande conjunto de bibliotecas disponíveis (e que vão crescendo cada vez mais). O Sublime tem boa performance, algumas ferramentas que auxiliam na agilidade da edição/criação de código (pelo sistema de sugestão de palavras, que utiliza lógica fuzzy), mas não mostra qualquer evolução há quase 2 anos.

#### 5. Depurador - GDB
Por ser extremamente poderoso, o GDB será o depurador escolhido.

#### 6. Ferramenta de controle de versão - Git
Provavelmente o mais popular controle de versão atualmente, o Git contém diversas features não disponíveis nos outros versionadores de software, excelente performance, e é livre. Outros versionadores de software (como o CVS) dificultam o trabalho colaborativo, proibem o uso do versionador quando não há internet disponível (como o SVN) ou não são tão estáveis como o git.

#### 7. API gráfica - SDL2
SDL2 é a linguagem escolhida pois didaticamente falando permite que os alunos entendam como funcionam as coisas em baixo nível, mas ainda assim fornece uma API relativamente poderosa. Além disso, é portável e livre. 

#### 8. API de áudio - SDL2 Mixer
Por questão de conveniência, será utilizado o SDL2 Mixer. 

#### 9. API de rede - Nenhuma
É previsto que o jogo não seja em rede.

#### 10. APIs para manipulação de arquivos - Fstream/SDL2
Por questão de conveniência, para manipulação de arquivos só serão utilizadas as bibliotecas do C++ (fstream) e da própria SDL2.

#### 11. Sistema Operacional - Linux
Entre os vários motivos do porque o Linux foi o sistema operacional escolhido, estão o fato dele ser seguro, estável, extensível, e conter um enorme conjunto de ferramentas que auxiliarão no desenvolvimento do jogo.