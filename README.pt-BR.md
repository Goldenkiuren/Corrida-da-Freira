# Corrida da Freira

*[Read in English](README.md)*

[![C](https://img.shields.io/badge/linguagem-C-A8B9CC?logo=c&logoColor=white)](main.c)
[![raylib](https://img.shields.io/badge/engine-raylib-black?logo=raylib&logoColor=white)](https://www.raylib.com/)
[![Windows | Linux](https://img.shields.io/badge/plataforma-Windows%20%7C%20Linux-0078D6)](#como-começar)

**Corrida da Freira é um jogo de plataforma 2D em que uma freira abre caminho por oito fases para
recuperar a relíquia escondida em cada uma.** Ela atravessa paredes a socos, arremessa objetos nos
monstros, desvia de espinhos e chega ao portal no fim de cada fase. As relíquias decidem o final. Com as oito você vê o final bom, e se perder alguma, vê o outro. O jogo é em português, e o menu de
configurações troca para inglês.

Meu primeiro projeto de jogo, escrito em C com [raylib](https://www.raylib.com/) em 2023 por
Augusto Mattei Grohmann e [João Gabriel Pereira](https://github.com/jGp34).

![Fase 1](docs/screenshot.png)

## Como jogar

### Controles

| Tecla | Ação |
|---|---|
| `A` `D` / `←` `→` | Andar |
| `W` / `Espaço` / `↑` | Pular. Segure para um pulo mais alto, de até 7 blocos |
| `S` / `↓` | Olhar para baixo, para socar ou arremessar para baixo |
| `Z` | Soco. Quebra um bloco ou mata um monstro ao lado |
| `X` | Super. Arremessa um objeto que voa até bater em algo |
| `R` | Reiniciar a fase |
| `Esc` | Menu de pausa: continuar, salvar, configurações, menu principal, sair |
| `Enter` | Confirmar nos menus |

### A fase

| Você vê | É |
|---|---|
| Parede de pedra | Sólida. Nada passa. |
| Bloco rachado | Sólido, mas um soco ou um objeto arremessado o quebra e deixa uma moeda. |
| Espinhos vermelhos | Encostar neles custa uma vida. |
| Moeda | Pontos, e a munição do seu super. |
| Monstro | Anda de um lado para o outro e dá meia-volta nas paredes e nas beiradas. Encostar num deles custa uma vida. |
| Relíquia | Uma por fase. Junte as oito para o final bom. |
| Portal | Termina a fase. |

### Vidas, pontos e dificuldade

Você começa com 3 vidas e ganha mais uma a cada fase que termina. Perder uma vida reinicia a fase. Você perde as moedas, os pontos e a relíquia que pegou nela, e mais 100 pontos. Apertar
`R` custa o mesmo, mas não tira vida.

| Ação | Pontos |
|---|---|
| Moeda | 25 a 50, ao acaso |
| Monstro | 50 |
| Relíquia | 300 |
| Fase terminada | 250 |
| Morte ou reinício | −100, e os pontos da fase se perdem |

| | **Fácil** (padrão) | **Difícil** |
|---|---|---|
| Velocidade dos monstros | normal | dobrada |
| Ser atingido | custa uma vida | fim de jogo |
| Um arremesso do super | 10 moedas | 20 moedas |

Até 3 objetos arremessados podem estar na tela ao mesmo tempo. O menu de configurações também tem
um **Modo Deus**, com vidas infinitas e arremessos de graça, e mudar a dificuldade ali reinicia a
fase.

### Saves

Há três espaços de save. *Novo Jogo* começa um jogo novo num espaço, *Continuar* carrega um, e o
menu de pausa salva o jogo exatamente onde ele está. Perder o jogo apaga o espaço.

### Skins

Termine o jogo com as oito relíquias para desbloquear a **Freira Celestial**: a mesma freira com
um hábito azul-royal com detalhes dourados. Escolha-a em *Skins*, no menu principal ou no menu de
pausa. O desbloqueio e a sua escolha ficam guardados em `skins.txt`, então continuam depois de
fechar o jogo. *Formatar Saves e Placar*, nas configurações, bloqueia a skin de novo.

### Placar

O *Placar* lista as 10 melhores partidas: nome, pontos, como a partida terminou (a fase do fim de
jogo, ou qual final) e relíquias coletadas. Quando uma partida termina com uma pontuação que entra
na lista, você digita o seu nome, com até 12 letras e números. Partidas no Modo Deus não contam.
*Formatar Saves e Placar* limpa a lista.

## Como funciona

```mermaid
flowchart LR
    A[Tela de controles] --> B[Menu principal]
    B --> C[Escolher um espaço de save]
    C --> D[Fase]
    D -- "portal" --> E{Última fase?}
    E -- não --> D
    E -- "sim, 8 relíquias" --> F[Final bom]
    E -- "sim, menos" --> G[Final ruim]
    D -- "atingida, ainda com vidas" --> D
    D -- "sem vidas" --> H[Fim de jogo]
```

O jogo inteiro é um único arquivo C, [main.c](main.c). A janela tem 1200×800, com uma faixa de 100 pixels em cima e embaixo para o HUD e, entre elas, uma grade de 60×30 quadrados de 20 pixels. O jogo roda a 60 FPS.

**As fases são arquivos de texto.** Cada `mapaN.txt` é essa grade de 60×30 desenhada com
caracteres, então dá para editar uma fase em qualquer editor de texto. A parte de baixo da fase 1,
onde a freira começa:

```
#    C    C                                       ##########
#  ##########        C   C  C      C  C  C                 #
#                C              X#########X                #
#                    X####X                                #
#     J        Z                                           #
#  ###############                                         #
#XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX#
############################################################
```

| Caractere | Significado |
|---|---|
| `#` | parede |
| `B` | bloco quebrável |
| `X` | espinhos |
| `C` | moeda |
| `Z` | monstro (até 15 por fase) |
| `J` | onde a freira começa |
| `H` | a relíquia |
| `P` | o portal |
| espaço | vazio |

O jogo conta as fases quando abre: ele lê `mapa1.txt`, `mapa2.txt`, ... até faltar um arquivo.
Acrescentar um `mapa9.txt` cria uma nona fase, e o final bom passa a pedir nove relíquias, então
coloque um `H` nela. A fase *N* usa o fundo `images/fundoN.png`, ou `fundo1.png` se ele não
existir.

## Como começar

### Requisitos

- Um compilador C (GCC ou MinGW).
- **[raylib](https://www.raylib.com/)**, a biblioteca de gráficos e áudio. Foi testado com a
  raylib 5.0.

### Compilar e rodar

O jogo carrega as fases, imagens e sons da pasta em que roda, então abra-o a partir da pasta do
repositório.

**Linux**, com a [release da raylib](https://github.com/raysan5/raylib/releases) descompactada em
`raylib/`:

```bash
gcc main.c -Iraylib/include raylib/lib/libraylib.a -lGL -lm -lpthread -ldl -lrt -lX11 -o corrida
./corrida
```

**Windows**, com a raylib instalada para o MinGW:

```bash
gcc main.c -o corrida.exe -lraylib -lopengl32 -lgdi32 -lwinmm
corrida.exe
```

O jogo foi compilado primeiro com o Code::Blocks no Windows, e [ojogo.cbp](ojogo.cbp) é esse
arquivo de projeto.

## Estrutura do projeto

```
main.c             o jogo inteiro: menus, saves, física, monstros, desenho
mapa1-8.txt        as oito fases
images/            sprites, fundos das fases, tela de controles e finais
music/             músicas do menu e das fases
sfx/               efeitos sonoros e falas
ojogo.cbp          projeto do Code::Blocks
```

## Limitações

- **As falas são só em português.** A opção em inglês traduz todo o texto e as duas imagens que
  têm palavras, mas não as vozes gravadas.
- **Os saves são arquivos de texto simples** (`save1.txt` a `save3.txt`, `skins.txt`,
  `placar.txt` e `idioma.txt`) gravados ao lado do jogo. Só o menu de pausa grava os espaços de
  save.
- **O código-fonte está salvo em Latin-1**, então os acentos dos comentários em português podem
  aparecer quebrados nos editores e no GitHub.

## Licença

O código é distribuído sob a [Licença MIT](LICENSE). A maior parte da arte, da música e dos
efeitos sonoros não é nossa. Eles vêm de outros autores e não estão cobertos por ela.
