# Snake (Python + Pygame)

Jogo da cobrinha desenvolvido em **Python** utilizando **Pygame**, com **seleção de skins**, **efeitos sonoros** e **controle por teclas direcionais ou WASD**. Este README profissionaliza a apresentação do projeto, descreve sua arquitetura e fornece instruções claras para instalação, execução e evolução.

---

## 🎯 Objetivos do projeto
- Implementar o clássico **Snake** com loop de jogo baseado em **frames**.
- Oferecer **4 skins** para a cobra, selecionáveis no menu inicial.
- Incluir **efeitos sonoros** para ações como comer e **game over**.
- Prover uma base de código organizada em **classes** e **módulos**.

---

## 🧩 Funcionalidades
- **Menu inicial** com seleção de skin (`1`, `2`, `3`, `4`) e início do jogo com `Espaço`.
- **Movimentação**: setas (`↑`, `↓`, `←`, `→`) **ou** `W`, `A`, `S`, `D`.
- **Pontuação** exibida em tempo real.
- **Detecção de colisões**: com as paredes e com o próprio corpo.
- **Sons**: comer, sucesso (início) e **game over**.
- **Grid fixo**: área de 800×800 px, **tamanho de bloco 50 px** (16×16 células).

---

## 📁 Estrutura do projeto
```
snake_python-main/
├── README.md                  # (original do repositório)
└── src/
    ├── main.py                # ponto de entrada da aplicação
    ├── classeJogo.py          # loop principal, estados e UI
    ├── classeCobra.py         # lógica e desenho da cobra
    ├── classeComida.py        # lógica e desenho da maçã
    ├── img/
    │   ├── apple.png          # sprite da comida
    │   ├── skin1.png          # skins da cobra
    │   ├── skin2.png
    │   ├── skin3.png
    │   └── skin4.png
    └── sounds/
        ├── eating.wav         # som ao comer
        ├── gameover.wav       # som de derrota
        └── sucess.wav         # som de sucesso (início)
```
> **Importante:** os caminhos de imagens e sons são **relativos à pasta `src/`**. Execute o jogo a partir de `src/` para evitar erros de caminho.

---

## 🛠️ Requisitos
- **Python** 3.8 ou superior
- **Pygame** 2.x

### Instalação rápida (Windows, macOS, Linux)
Crie (opcional) um ambiente virtual e instale as dependências:
```bash
# 1) (opcional) criar venv
python -m venv .venv
# Ativar
#   Windows (PowerShell): .\.venv\Scripts\Activate.ps1
#   macOS/Linux (bash):   source .venv/bin/activate

# 2) instalar pygame
pip install pygame
```

> Em algumas distribuições Linux pode ser necessário instalar bibliotecas SDL do sistema (ex.: `sudo apt install python3-pygame` ou pacotes `libsdl2-*`).

---

## ▶️ Como executar
Navegue até a pasta `src/` e execute o ponto de entrada:
```bash
cd src
python main.py
```

Se preferir executar a partir da raiz do projeto, ajuste o *working directory* para `src/` ou adapte os caminhos de recursos no código.

---

## 🎮 Controles
- **Menu inicial**
  - `1`, `2`, `3`, `4`: selecionar skin
  - `Espaço`: iniciar o jogo
- **Durante o jogo**
  - Movimento: setas (`↑`, `↓`, `←`, `→`) **ou** `W`, `A`, `S`, `D`

---

## 🕹️ Regras do jogo
- A cobra se move em uma **grade** de 50 px (16×16).
- Ao **comer a maçã**, a cobra **cresce** e a **pontuação** aumenta.
- O jogo termina quando a cabeça da cobra **colide** com:
  - qualquer **parede** (limites da tela), ou
  - **o próprio corpo**.
- **Direção oposta imediata é bloqueada** (ex.: não é permitido ir de `Esquerda` diretamente para `Direita`).

---

## 🧱 Parâmetros principais
- **Dimensões**: `LARGURA_TELA = 800`, `ALTURA_TELA = 800`
- **Tamanho do bloco**: `TAMANHO_BLOCO = 50`
- **FPS (velocidade)**: `FPS = 8`

> Esses valores podem ser ajustados em `classeJogo.py`/`classeCobra.py` para alterar dificuldade e escala da grade.

---

## 🏗️ Arquitetura e módulos
**`main.py`**
- Ponto de entrada. Inicializa e delega o controle para a classe `JogoCobrinha`.

**`classeJogo.py`**
- Gerencia **estados** (`start_menu`, `game`), **loop principal**, **eventos de teclado**, pontuação, desenho da UI e verificação de colisões.
- Carrega **sons** (`eating.wav`, `gameover.wav`, `sucess.wav`) e **skins** (`skin1.png`–`skin4.png`).
- Exibe texto usando a fonte **Arial** via `pygame.font`.

**`classeCobra.py`**
- Mantém a estrutura do **corpo da cobra** (lista de segmentos).
- Controla a **direção** e o **movimento**, impedindo reversão imediata.
- Realiza **desenho** dos segmentos com a **skin** selecionada.
- Verifica **colisão com o próprio corpo**.

**`classeComida.py`**
- Gera **posições aleatórias** na grade com `random.randrange` (alinhadas ao `TAMANHO_BLOCO`).
- Desenha a **maçã** (`apple.png`) na tela.

---

## 🧪 Testes manuais sugeridos
1. **Seleção de skins**: varie entre `1–4` no menu e inicie com `Espaço`.
2. **Controles**: valide WASD e setas.
3. **Crescimento**: confirme o aumento do corpo a cada maçã.
4. **Colisões**: teste bordas e auto-colisão.
5. **Áudio**: verifique se os três *samples* tocam nos momentos corretos.
6. **Desempenho**: ajuste `FPS` e avalie a jogabilidade.

---

## 🧰 Solução de problemas
- `ModuleNotFoundError: pygame`  
  → Instale com `pip install pygame` (ou use o gerenciador da sua distro).
- `pygame.error: mixer not initialized` ou ausência de som  
  → Garanta que `pygame.init()` é chamado antes de carregar sons; em alguns sistemas pode ser necessário instalar codecs/SDL adicionais.
- **Recursos não encontrados** (`img/...`, `sounds/...`)  
  → Execute o jogo **a partir da pasta `src/`** para manter os caminhos relativos.
- **Janela muito grande**  
  → Reduza `LARGURA_TELA/ALTURA_TELA` e/ou `TAMANHO_BLOCO` mantendo múltiplos consistentes.

---

## 🚀 Roadmap (sugestões)
- **Pausa** e **reinício** do jogo via teclado.
- **Tabela de pontuações** (persistência em arquivo).
- **Dificuldade** progressiva (aumento de `FPS`).
- **Obstáculos** e **frutas especiais**.
- **Tela de *Game Over*** com opções de *retry*.
- **Empacotamento** para distribuição (*PyInstaller*).

---

## 📜 Licença e créditos de mídia
As imagens e sons presentes em `src/img/` e `src/sounds/` estão incluídos **apenas para execução do jogo**, tendo sido usadas fontes de domínio público.

---

## ✅ Checklist de qualidade
- [x] Código organizado em módulos e classes
- [x] Recursos de áudio e imagem versionados
- [x] Instruções de instalação e execução
- [x] Orientações de solução de problemas
- [x] Sugestões de evolução

---

## 📣 Como contribuir
- Abra **issues** descrevendo bugs e melhorias.
- Envie **pull requests** com mudanças pequenas e bem documentadas.
- Siga a estrutura de pastas e mantenha os caminhos relativos a `src/`.

---

**Bom jogo!**
