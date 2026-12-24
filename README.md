# Robô conversa

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

[![Robô conversa](guia/assets/banner.jpg)](https://inematds.github.io/robo-conversa/guia/)

## O que é

Um robô de mesa que ouve e responde. Um Raspberry Pi 3 fica atrás da tela oficial de 7 polegadas, num suporte impresso em 3D que se prende na mesa. Na tela roda um rosto animado (olhos e boca amarelos). Você toca, fala, e o Pi manda a sua voz ao seu servidor Jarvis, toca a resposta e mexe a boca no ritmo dela. O suporte serve para o Pi com caixa e para o Pi sem caixa.

**Estado honesto:** o desenho 3D e o software foram verificados no computador (checagens geométricas e 4 testes automáticos com um Jarvis de mentira). Nada foi impresso, fatiado nem ligado numa tela ou microfone reais. A rota `/conversa` ainda não existe no Jarvis de ninguém: o contrato está no guia.

## Guia e downloads

**https://inematds.github.io/robo-conversa/guia/**

Tem render do modelo real, modelo 3D girável, medidas, lista de materiais, STL, ZIP das peças, ZIP do software, passo a passo de impressão, montagem e software.

## Quanto custa

O guia, as peças 3D e o software são gratuitos. Você paga as peças (Raspberry Pi 3, tela, microfone, som, filamento) e precisa de impressora 3D e de um servidor Jarvis seu. O robô não cobra por uso, mas a IA do seu servidor pode cobrar. Confira os preços nos sites oficiais.

- **🧠 IA:** O kit não traz IA nem exige assinatura. Quem entende a voz e responde é o seu Jarvis. Se uma IA ajudar você a criar a rota /conversa, gasta o limite do seu plano.
- **⚙️ Programa, sem IA:** No Raspberry Pi rodam o rosto animado, a gravação, o som e a voz simples de reserva (espeak-ng). Os testes usam um Jarvis de mentira. Nada disso gasta IA.
- **🔌 Serviço externo:** A única chamada para fora do Pi é ao seu servidor Jarvis. Se ele usar um serviço pago de voz ou de IA, a cobrança vem desse serviço, conforme a sua escolha.

## O que vem no kit

Este kit serve para você montar um robô de mesa com rosto animado, que grava a sua voz, manda ao seu servidor Jarvis e toca a resposta. É um estudo: nada foi impresso ainda. Para isso, você recebe:

**As peças principais**

- **[Peças 3D da versão grande](guia/downloads/robo-conversa-pecas.zip)**: traz sete modelos para imprimir o suporte da tela de 7 polegadas, com adaptador para Pi sem caixa e caixa de som opcional.
- **[Peças 3D da versão compacta](guia/downloads/robo-conversa-compacta-pecas.zip)**: traz três modelos para a tela de 2,4 polegadas: frente da cabeça, tampa e poste com base. Meça a sua tela antes.
- **[Ponte com o Jarvis](software/ponte/robo.py)**: grava a sua voz no Pi, envia ao seu servidor e toca a resposta. Sem áudio pronto, usa a voz simples do Pi. Pede Python 3.
- **[Rosto para a tela grande](software/rosto/index.html)**: mostra no navegador olhos e boca que mudam a cada etapa da conversa. A boca abre conforme o volume da resposta.
- **[Rosto para telas pequenas](software/rosto/rosto_fb.py)**: desenha o mesmo rosto direto na tela, sem navegador, e salva uma prévia em imagem. Pede Python e duas bibliotecas.
- **[Geradores das peças](cad)**: recalculam os modelos quando você muda as medidas e param se uma checagem falhar. Pedem Python e bibliotecas de 3D.

**O que vem junto**

- **[Jarvis de mentira](software/ponte/jarvis_falso.py)**: imita o servidor no seu computador: devolve uma frase fixa e um som de 1 segundo, para testar sem o Jarvis real.
- **[Testes automáticos](software/testes)**: conferem a conversa simulada, a queda do servidor, os desenhos do rosto e o toque, sem microfone nem tela reais.
- **[Montagens em 3D](estudo)**: mostram as peças de cada versão já encaixadas, para girar e olhar em um visualizador 3D. Não servem para imprimir.
- **[Relatórios de verificação](estudo/verificacao.json)**: listam o tamanho das peças e as checagens de encaixe feitas no computador, uma lista para cada versão.
- **[Tabela de medidas](referencias/dimensoes.md)**: mostra a origem das medidas da versão grande e avisa quais são estimadas e precisam ser conferidas com paquímetro.
- **[Avisos antes de imprimir](guia/downloads/LEIA-ANTES-DE-IMPRIMIR.txt)**: dizem o que medir, a ordem de impressão e os parafusos de cada versão.

## O processo, do início ao fim

Quem faz: 🧠 sessão com o Nei · ⚙️ script · 🤖 `claude -p`.

1. 🧠 Decidir tela, Pi e como usar (com/sem caixa). Medidas e limites em `cad/gerar.py` (parâmetros no topo).
2. ⚙️ Gerar as peças e a verificação: `../robos-impressos/.venv/bin/python cad/gerar.py` (grava `estudo/`: STL, GLB, `verificacao.json`, `partes-mundo/`, `partes-explodida/`). Para na primeira checagem que falhar.
3. ⚙️ Prévia rápida das peças: `blender -b -P scripts/previa.py -- estudo/partes-mundo estudo/previa`.
4. ⚙️ Prévia do rosto: `chromium --headless=new --screenshot=estudo/rosto-<estado>.png "file://$PWD/software/rosto/index.html?estado=<estado>"`; montar `estudo/rosto-estados.png` (contato de 5 estados).
5. ⚙️ Renders finais (Blender, CPU, ~4 min), pela vaga de render: `~/projetos/wifi/scripts/fila-vaga render robo-conversa -- env AMOSTRAS=320 blender -b -P scripts/render_guia.py -- estudo estudo/renders`; copiar para `guia/assets/r-*.jpg`.
6. ⚙️ Banners a partir do render real: `python3 scripts/banners.py` (sem arte de IA: o robô ainda não foi impresso).
7. 🧠 Software: `python3 software/testes/test_ponte.py` (4 testes; sobe Jarvis falso, confere estados, token, boca e queda do servidor).
8. 🧠 Copiar STL, GLB e `verificacao.json` para `guia/downloads/` e refazer os dois ZIP (peças e software).
9. 🧠 Escrever o guia PT (`python3 scripts/monta_guia.py` → `guia/index.html`); ⚙️ traduzir para EN/ES: `python3 ~/projetos/wifi/scripts/traduz-pagina-codex.py html --base guia --pages index.html --langs en es --site-url https://inematds.github.io/robo-conversa/guia/` e depois `python3 scripts/pos_guia.py`.
10. 🤖 Revisor independente do guia; conferir 360 px e 1280 px por HTTP local.
11. 🧠 Commit e push (autor inematds); o GitHub Pages publica sozinho. Push pelo SSH (o token HTTPS não tem escopo `workflow`).
12. 🧠 Portal (inema.club) e tópico INEMA.ROBOT; vídeo do guia entra depois na marca `<!-- VIDEO -->`.
13. 🧠 Versão compacta (tela de 2,4″ no GPIO, microfone USB): `../robos-impressos/.venv/bin/python cad/gerar_compacta.py` (grava `estudo/compacta/`); rosto na tela pequena: `python3 software/testes/test_rosto_fb.py` (7 testes) e `python3 software/rosto/rosto_fb.py --png <estado> x.png`.
14. 🧠 Pendente: imprimir, medir (a tela de 2,4″ está com medidas TÍPICAS) e montar; expor `/conversa` no Jarvis; teste real com microfone e alto-falante.

## Arquivos

- `cad/gerar.py`: gera as 7 peças da versão grande (tela de 7″, com bolso de microfone e caixa de alto-falante), a montagem e as checagens.
- `cad/gerar_compacta.py`: versão compacta (Pi 3 + tela de 2,4″ + microfone USB): 3 peças e checagens.
- `software/rosto/`: rosto animado (HTML) e `rosto_fb.py` (rosto direto no framebuffer de telas pequenas). `software/ponte/robo.py`: ponte do Pi (só biblioteca padrão). `software/ponte/jarvis_falso.py`: servidor de teste.
- `guia/`: página PT/EN/ES, imagens e downloads.
- `referencias/dimensoes.md`: de onde vem cada medida.
