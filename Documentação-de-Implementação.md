# Introdução

Essa documentação tem como objetivo registrar de modo resumido alguns aspectos da implementação do jogo, desde a arquitetura do projeto, até structs e funções.


## Conteúdos
- [Ferramentas e Tecnologias](#ferramentas-e-tecnologias)
- [Arquitetura do Projeto](#arquitetura-do-projeto)
- [Detalhamento dos Módulos Customizados](#detalhamento-dos-módulos-customizados)


# Ferramentas e Tecnologias
O projeto foi criado na linguagem `C`, utilizando quase que em sua totalidade a biblioteca `Allegro5`. Além disso, um arquivo de texto `.txt` foi utilizado para registrar o highscore, e um `Makefile` é responsável por compilar todo o projeto e fazer a build final.



# Arquitetura do Projeto
O projeto segue a seguinte arquitetura de diretórios:
```
space-invaders             # Diretório Principal
├── assets                 # Responsável por guardar todos os tipos de assets utilizados no jogo
│   ├── audio              # Responsável por guardar os efeitos sonoros
│   └── img                # Responsável por guardar as imagens e sprites 
├── build                  # Responsável por guardar os arquivos .o gerados no processo de compilação a partir das headers
├── include                # Responsável por guardar as headers .h de todos os módulos customizados
├── src                    # Responsável por guardar todos os códigos fonte .c do jogo, incluindo os módulos customizados e o main.c
├── Makefile               # Makefile responsável por compilar e buildar o jogo
├── README.md              # README.md com informações sobre o repositório
├── Space Invaders         # Executável do jogo
└── highscore.txt          # Arquivo .txt responsável por guardar o highscore
```

Em geral, o processo de desenvolvimento se resumiu em criar módulos customizados com structs e funções próprias, responsáveis por lidar com elementos específicos do jogo (o canhão do jogador, as naves dos aliens, as barreiras, o sistema de pontos, o sistema de texto, etc...), e chamar suas funções no arquivo principal `main.c`.

O `Makefile` basicamente é responsável por linkar o diretório `include` e as bibliotecas necessárias para o projeto funcionar ao compilador, puxando os arquivos `.c` e `.h` de suas pastas, linkando-os em `.o` e depois juntando tudo no executável final.

# Detalhamento dos Módulos Customizados
Nessa seção, abordaremos os módulos customizados de maneira breve, algumas de suas funções, structs e funcionalidades.
```
└── include
   ├── inicializacao.h
   ├── display.h
   ├── overlay.h
   ├── teclado.h
   ├── utilidades.h
   ├── sons.h
   ├── sprites.h
   ├── texto.h
   ├── canhao.h
   ├── nave.h
   ├── barreira.h
   ├── pontos.h
   ├── hud.h
   └── menu.h
```
## Módulos
- [inicializacao.h](#inicializacaoh)
- [display.h](#displayh)
- [overlay.h](#overlayh)
- [teclado.h](#tecladoh)
- [utilidades.h](#utilidadesh)
- [sons.h](#sonsh)
- [sprites.h](#spritesh)
- [texto.h](#textoh)
- [canhao.h](#canhaoh)
- [nave.h](#naveh)
- [barreira.h](#barreirah)
- [pontos.h](#pontosh)
- [hud.h](#hudh)
- [menu.h](#menuh)

## Inicializacao.h
## Display.h
## Overlay.h
## Teclado.h
## Utilidades.h
## Sons.h
## Sprites.h
## Texto.h
## Canhao.h
## Nave.h
## Barreira.h
## Pontos.h
## Hud.h
## Menu.h

