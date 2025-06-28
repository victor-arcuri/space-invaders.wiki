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
O módulo de inicialização serve como uma espécie de ferramente de debug para o jogo. Sua única função é `tenta_iniciar`, descrita a seguir
```
void tenta_iniciar(bool teste, const char *descricao){
    if (teste) return;

    printf("Não foi possivel inicializar o(a) %s\n", descricao);
    exit(1);
}
```
Essencialmente, a ideia é que todas as funções de inicialização do Allegro5 que retornam `bools` tenham seus resultados passados diretamente para a função de `tenta_iniciar` que retorna `void` caso o valor seja positivo, e a inicialização tenha sido bem-sucedida, e caso contrário, printa que o elemento não foi inicializado corretamente e finaliza o jogo com erro.

## Display.h
Esse módulo é responsável por criar a estrutura para o sistema visual do jogo. Ele gira em torno da criação, destruição e manipulação struct `DISPLAY`
```
typedef struct DISPLAY   {
    ALLEGRO_DISPLAY* display;
    ALLEGRO_BITMAP* buffer;
    bool zoom;
} DISPLAY;
```
As funções de inicialização e destruição do struct DISPLAY são
```
DISPLAY* iniciar_display();
void finalizar_display(DISPLAY *display);
```

A função `iniciar_display()` aloca dinamicamente espaço para um struct DISPLAY, e guarda nele o display em fullscreen, e o buffer para desenho. O método `finalizar_display()` libera o espaço alocado no processo. 

O sistema visual se baseia na criação de um buffer com a resolução original do jogo (224x256), aonde todas as mudanças são aplicadas diretamente. Assim, ao término da atualização visual, o buffer é redimensionado para o tamanho do display, em tela cheia, e seu conteúdo é passado para ele, por meio das funções

```
void pre_draw_display(DISPLAY *display);

void pos_draw_display(DISPLAY *display, OVERLAY overlay, float zoom_atual, float zoom_max);
```

O método `pre_draw_display()` é chamado antes de qualquer alteração visual, e define o bitmap-alvo das funções de draw como o buffer, limpando-o. O método `pos_draw_display()` é chamado depois de qualquer alteração visual, e define o backbuffer-alvo como o display, chamando o método `desenha_buffer_e_overlay()` do módulo `overlay.h` para realizar os cálculos de redimensionamento e aplicação do overlay. Por fim, realiza um flip no display, atualizando as informações visuais.

O método a seguir é responsável por aplicar as cores no jogo

```
void cria_faixas_coloridas();
```

O jogo original era feito sem cores, em preto e branco, e nos arcades, pedaços de um tipo de plástico filme coloridos eram colocados sobre a tela, de modo a simular coloração. Assim, certas partes da tela, tinham sempre a mesma cor (geralmente a nave mistério vermelha, as barreiras e o canhão verdes, os textos inferiores brancos, etc). Para simular esse efeito, a função desenha  `primitives` coloridos em modo de blending com transparência, permitindo que certas regiões da tela tenham cores específicas.

## Overlay.h
Esse módulo tem como objetivo principal a criação de um overlay sobre a tela, de modo a simular um arcade, além de calcular a posição do buffer dentro desse overlay, e redimensioná-lo. Seu funcionamento se resume a manipulação de dois structs
```
typedef struct {
    ALLEGRO_BITMAP* bitmap;
    int img_w, img_h;
    int tela_w, tela_h;
    int tela_x, tela_y;
} OVERLAY;

typedef struct {
    OVERLAY overlay_original;
} OVERLAYS;

```
A ideia original do projeto era criar um sistema em que fosse possível personalizar o arcade, podendo alterar os overlays em uma espécie de "loja". Apesar da ideia ter sido descontinuada, o sistema foi criado em cima disso, com o struct `OVERLAY` sendo utilizado para representar cada um (dimensões, posicionamento, sprite, etc), e struct `OVERLAYS` para guardar todos os overlays.

As funções a seguir são responsáveis por criar e deletar os overlays, alocando e removendo espaço de memória dinamicamente.
```
OVERLAYS* iniciar_overlays();
void finalizar_overlays(OVERLAYS* overlays);
```

O método a seguir é responsável por aplicar o overlay, calculando detalhes de posicionamento e redimensionamento.
```
void desenha_buffer_e_overlay(OVERLAY overlay, struct DISPLAY* display, float zoom_atual, float zoom_max);
```
Um fator importante desse método é a passagem de variáveis de zoom. Para realizar animações de zoom, simulando proximidade e afastamento do arcade, uma função de interpolação é aplicada, fazendo o buffer e o overlay serem desenhados com posicionamento correto e tamanho correto mediante alguns cálculos envolvendo a intepolação.

## Teclado.h
Esse módulo tem como objetivo a criação de um sistema de verificação input mais preciso, por meio do struct
```
typedef struct {
    unsigned char teclas[ALLEGRO_KEY_MAX];
} TECLADO;
```
Como nos útlimos módulos, apresenta também funções de inicialização e finalização envolvendo alocação dinâmica de memória, então, para fins de evitar repetição, funções assim serão omitidas desse ponto em diante.

O sistema do teclado funciona a partir da função
```
void atualizar_teclado(ALLEGRO_EVENT* evento, TECLADO* teclado);
```
Essa função espera por atualizações no `event queue`, e realiza diferentes tratativas dependendo do tipo de evento recebido, por meio de um sistema de bitmask:
- **ALLEGRO_EVENT_KEY_DOWN**: define a tecla no struct `TECLADO` como `pressionada` e `não processada` (bitmask)
- **ALLEGRO_EVENT_KEY_UP**: define a tecla no struct `TECLADO` como `não pressionada`, porém seu estado de `processamento` continua (bitmask)
- **ALLEGRO_EVENT_TIMER**: define cada tecla no struct `TECLADO` como `processada`, sem alterar seu estado de `pressionamento` (bitmask)

Dessa forma, é garantido que toda tecla que foi pressionada terá seu tratamento, mesmo que não no frame atual. 

No código, sempre que se deseja verificar o estado de uma tecla, apenas se utiliza `teclado->teclas[tecla]` e compara seu valor.

## Utilidades.h
Esse módulo apresenta apenas algumas structs e funções úteis para o código em geral, utilizadas em vários outros
```
# Struct de Hitbox
typedef struct {
    int x1, y1, x2, y2;
} HITBOX;

# Função de suavização senoidal, para fins de interpolação
float ease_in_out_sine(float t);

# Função de suavização quadrática, para fins de interpolação
float ease_in_quad(float t);

# Função de colisão, que verifica a sobreposição de duas hitboxs
bool colisao(HITBOX hitbox1, HITBOX hitbox2);

# Função para gerar número inteiro aleatório em intervalo (extremidades inclusivas)
int intervalo_aleatorio(int min, int max);

# Função para gerar float aleatório em intervalo (extremidades inclusivas)
float intervalo_aleatorio_float(float min, float max);

# Função que transforma um bitmap em uma máscara, removendo o fundo preto do sprite
ALLEGRO_BITMAP* gerar_mask_com_alpha(ALLEGRO_BITMAP* bitmap_original);
```
## Sons.h
Esse módulo tem como objetivo principal inicializar as `samples` e as `streams` de áudio do jogo

```
typedef struct{
    ALLEGRO_SAMPLE* arcade_ligando;
    ALLEGRO_SAMPLE* arcade_desligando;

    ALLEGRO_SAMPLE* canhao_tiro;
    ALLEGRO_SAMPLE* canhao_explosao;

    ALLEGRO_SAMPLE* nave_misterio;
    ALLEGRO_SAMPLE* nave_explosao;
    ALLEGRO_SAMPLE** nave_movimento;
    
    ALLEGRO_SAMPLE* nova_vida;

    ALLEGRO_AUDIO_STREAM* estatica_arcade;

} AUDIO;

ALLEGRO_SAMPLE* pegar_audio_sample(char* arquivo);

AUDIO* iniciar_audio();

void finalizar_audio(AUDIO* audio);

ALLEGRO_AUDIO_STREAM* pegar_audio_stream(char* arquivo);
```

O struct `AUDIO` guarda as `streams` e as `samples` do jogo, de modo que possam ser acessadas de qualquer parte do código.

A função `pegar_audio_sample()`recebe um arquivo e, se for uma sample válida, converte-o em `ALLEGRO_SAMPLE`. A função `pegar_audio_stream()` segue a mesma lógica, porém para `streams`. 

Os métodos `iniciar_audio()` e `finalizar_audio(AUDIO* audio)` cuidam da alocação dinâmica e de pegar as `samples` e `streams` e guardá-las na instância alocada da struct `AUDIO`.

## Sprites.h
Esse módulo tem como objetivo inicializar os `sprites` utilizados no jogo
```
typedef struct {
    ALLEGRO_BITMAP* bitmap;
    
    int width, height;

} SPRITE;

typedef struct {
    ALLEGRO_BITMAP* _og_sheet;
    
    SPRITE canhao;

    SPRITE nave_1[2];
    SPRITE nave_2[2];
    SPRITE nave_3[2];

    SPRITE nave_misterio[2];

    SPRITE tiro_canhao[2];

    SPRITE nave_explosao;

    SPRITE tiro_1[4];
    SPRITE tiro_2[4];
    SPRITE tiro_3[4];
    SPRITE tiro_explosao;

    SPRITE barreira;

    SPRITE teclas[43];

    SPRITE canhao_acertado[2];


} SPRITES;

SPRITE pegar_sprite(ALLEGRO_BITMAP* spritesheet, int x, int y, int w, int h);

SPRITES* iniciar_sprites();

void finalizar_sprites(SPRITES* sprites);
```
O struct `SPRITE` guarda o bitmap do sprite, assim como suas dimensões. O struct `SPRITES` guarda a spritesheet utilizada e todos os sprites do jogo (inimigos, efeitos, fonte, disparos, etc...);

A função `pegar_sprite()` recebe um spritesheet, as coordenadas e o tamanho do sprite desejado, e cria um struct `SPRITE` referente. A função `iniciar_sprites()` inicia o struct `SPRITES` dinamicamente, e define cada sprite necessário, utilizando o `pegar_sprite()`. A função `finalizar_sprites()` libera todo o espaço alocado dinamicamente.

## Texto.h
Esse módulo tem como objetivo criar o sistema de fontes e textos, a partir dos sprites originais do jogo.

```
#define NUM_TECLAS 43
typedef struct {
    ALLEGRO_BITMAP* teclas[NUM_TECLAS];
} FONTE;

FONTE* iniciar_fonte(SPRITES* sprite);

void finalizar_fonte(FONTE* fonte);

void desenhar_texto(char* texto, FONTE* fonte, int starting_x, int starting_y, int spacing);

bool typewrite(char* texto, FONTE* fonte,  int x, int y, int spacing, int *contador, int *delay_atual, int* delay_max);
```
O struct `FONTE` guarda os `bitmaps` de cada tecla possível de ser convertida em texto, tendo sua inicialização e finalização lidadas pelas funções `iniciar_fonte()` e `finalizar_fonte()`. 

A função `desenhar_texto()` recebe uma string, uma fonte, posições iniciais e mais algumas variáveis de contagem, e com isso, cria texto na tela na posição desejada. A função `typewrite()` funciona de modo similar, porém cria uma animação do texto aparecendo um caractere por vez.

## Canhao.h
Esse módulo consiste em tudo relacionado ao canhão controlado ao jogador, desde sua lógica, até animação e visual.
```
typedef struct CANHAO {
    int x, y;
    SPRITE sprite;
    TIRO tiro;
    HITBOX hitbox;
    int vidas;
    bool ativo;
    bool acertado;
    SPRITE acertado_sprites[2];
    int acertado_frame;
    int acertado_contador_max;
    int acertado_contador_atual;
    int acertado_ciclos;

} CANHAO;

CANHAO* iniciar_canhao(SPRITES* sprites);
void atualizar_canhao(AUDIO* audio, CANHAO* canhao, TECLADO* teclado, NAVES* naves,BARREIRA* barreiras, bool* perdeu_jogo);
void draw_canhao(CANHAO* canhao);
void finalizar_canhao(CANHAO* canhao);
void canhao_acertado(CANHAO* canhao,AUDIO* audio);
```
O principal alvo de manipulação desse módulo é o struct `CANHAO`, que guarda uma série de informações a respeito do canhão (posição, hitbox, sprite, vidas, se está ativo, se foi acertado, e informações para animação)

Funções de desenho, inicialização e finalização à parte, por serem auto-explicativas, a função `atualizar_canhao()` atualiza a lógica do canhão, verificando inputs para movimento e para disparo. A função `canhao_acertado()` é chamada pelos aliens quando acertam o canhão com um disparto. Essa função é reponsável por diminuir uma vida do canhão, e definir sua animação de explosão para começar no proximo `draw_canhao()`

As funções e structs relacionados ao disparo são
```
typedef struct {
    int x, y;
    SPRITE sprite[2];
    int frame;
    bool ativo;
    int vel_y;
    bool explodindo;
    int count;
    int count_max;
    HITBOX hitbox;
    bool acertou;
    int contagem_tiros;
    int tiro_colisao_x;
    int tiro_colisao_y;
} TIRO;

void disparar_tiro_canhao(CANHAO* canhao, AUDIO* audio);
void atualizar_tiro_canhao(CANHAO* canhao);
void tiro_colidiu(CANHAO* canhao);
void tiro_terminou_colisao(CANHAO* canhao);
void draw_tiro_canhao(CANHAO* canhao);
void checa_nave_misterio(CANHAO* canhao, NAVES* naves, AUDIO* audio);
void verifica_colisao_barreira_tiro_canhao(CANHAO* canhao, BARREIRA* barreiras);
```
Essencialmente, todas essas funções manipulam o struct `TIRO`. 

Como o canhão só pode disparar um tiro por vez, ele é iniciado apenas uma vez, junto ao canhão, e apenas se torna inativo quando colide ou sai da tela. Quando é disparado pela função `disparar_tiro_canhao()` é redefinido a partir da posição do canhao, e volta a ser ativo. 

A função `atualizar_tiro_canhao()` atualiza sua lógica de movimento. Caso a colisão seja detectada por um alien, a função `tiro_colidiu()` e chamada, e o tiro é desativado e o alien é derrotado. Ao término da animação de morte do alien, a função `tiro_terminou_colisao()` é chamada, para permitir que o tiro seja disparado novamente. 

As funções `checa_nave_misterio()` e `verifica_colisao_barreira_tiro_canhao()` são responsáveis por verificar e tratar da colisão do tiro com a nave mistério e com as barreiras.

## Nave.h
Esse módulo tem como objetivo principal a implementação de todas as mecânicas envolvendo as naves inimigas dos invasores, sua lógica de movimento, disparo, renderização visual, colisão, etc...

```
typedef enum {
    NAVE_1 = 1,
    NAVE_2 = 2,
    NAVE_3 = 3,
    MISTERIO = 4,
} TIPO;

typedef struct {
    int x,y,w,h;
    int frame;
    TIPO tipo;
    SPRITE sprites[3];
    bool viva;
    HITBOX hitbox;
    bool acertou;
} NAVE;

typedef struct {
    int vel_x, vel_y;
    NAVE naves[5][11];
    NAVE nave_misterio;
    int delay_movimento;
    int contador_movimento;
    int total_vivas;
    int min_delay, max_delay;
    int explosao_contador_atual,explosao_contador_max;
    bool em_movimento;
    int delay_movimento_misterio;
    int contador_movimento_misterio;
    int dir_nave_misterio;
    int misterio_explosao_contador, misterio_explosao_contador_max;
    float velocidade_jogo;
    bool stun;
    TIROS_NAVE* tiros;
    int audio_movimento_contagem;

} NAVES;

NAVES* iniciar_naves(SPRITES* sprites, float velocidade_jogo);

void draw_nave(NAVE nave);

void draw_naves(NAVES* naves);

void atualizar_naves(AUDIO* audio, NAVES* naves, CANHAO* canhao, SPRITES* sprites, BARREIRA* barreiras, LINHA* linha, PONTOS* pontos, bool* perdeu_jogo, bool* venceu_jogo);

void finalizar_naves(NAVES* naves);

void criar_nave_misterio(NAVES* naves, AUDIO* audio);

void atualizar_nave_misterio(NAVES* naves, CANHAO* canhao, PONTOS* pontos, AUDIO* audio);

void naves_animacao_spawn(NAVES* naves, DISPLAY* display, OVERLAY overlay_atual, float zoom_atual, float zoom_max);
```

Pela quantidade maior de métodos e funções, uma descrição superficial será dada para função ou método.

A estrutura desse módulo segue a dos outros, com métodos de desenho, atualização da lógica de movimento e colisão, inicialização e finalização. Cada nave inimiga é representada por uma instância do struct `NAVE`, que guarda seu tipo dentre as três naves clássicas (além da nave mistério), sua posição, seus sprites, sua hitbox, se está viva ou morta, etc. Todas as naves são encapsuladas pelo struct `NAVES`, que guarda informações a respeito dos timings de movimento, da quantidade de naves vivas, frames de animação, etc. Praticamente todas as funções relacionadas às naves manipulam, de certa forma, ambos os structs.

Funções de desenho:
```
void draw_nave(NAVE nave);

void draw_naves(NAVES* naves);

void naves_animacao_spawn(NAVES* naves, DISPLAY* display, OVERLAY overlay_atual, float zoom_atual, float zoom_max);
```
Ambas as funções são responsáveis por desenhar os aliens e suas animações de explosão. A função `naves_animacao_spawn()` realiza a animação de surgimento das naves ao início de cada partida.

Funções de atualização de lógica:
```
void atualizar_naves(AUDIO* audio, NAVES* naves, CANHAO* canhao, SPRITES* sprites, BARREIRA* barreiras, LINHA* linha, PONTOS* pontos, bool* 

perdeu_jogo, bool* venceu_jogo);
void criar_nave_misterio(NAVES* naves, AUDIO* audio);
void atualizar_nave_misterio(NAVES* naves, CANHAO* canhao, PONTOS* pontos, AUDIO* audio);

```
As funções atualizam a lógica de movimento e colisão das naves comuns e da nave mistério. No caso das naves comuns, elas se movem no sentido horizontal, alterando a direção sempre que atigem os limites da tela. Além disso, sempre que atingem esse limite, dessem horizontalmente, se aproximando do jogador. A nave mistério aparece a cada 15 disparos do jogador, surgindo ou no canto direito e indo para o esquerdo, ou o contrário, aleatoriamente.

Em relação aos disparos:

```

typedef struct {
    int x,y,w,h;
    bool ativo;
    HITBOX hitbox;
    SPRITE sprites[5];
    int frame;
    int contador_explosao_max;
    int contador_explosao_atual;
    bool acertado;
    int colisao_x, colisao_y;
} TIRO_NAVE;


typedef struct {
    int tiros_ativos;
    int tiros_max;
    TIRO_NAVE* tiros;
} TIROS_NAVE;

IROS_NAVE* iniciar_tiros_nave();

void finalizar_tiros_nave(TIROS_NAVE* tiros);

void tenta_disparar_nave(TIROS_NAVE* tiros, NAVE nave, SPRITES* sprites);

void atualizar_tiros_nave(TIROS_NAVE* tiros, CANHAO* canhao, BARREIRA* barreira, LINHA* linha,AUDIO* audio);

void draw_tiros_nave(TIROS_NAVE* tiros);

void verifica_colisao_barreira(TIROS_NAVE* tiros, BARREIRA* barreiras);

```

## Barreira.h
## Pontos.h
## Hud.h
## Menu.h

