# Robô conversa

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

[![Robô conversa](guia/assets/banner.jpg)](https://inematds.github.io/robo-conversa/guia/en/)

**[Português](README.md) · [English](README.en.md) · [Español](README.es.md)**

## What it is

A desktop robot that listens and responds. A Raspberry Pi 3 sits behind the official 7-inch screen, in a 3D-printed stand that attaches to the desk. An animated face (yellow eyes and mouth) runs on the screen. You tap, speak, and the Pi sends your voice to your Jarvis server, plays the response, and moves its mouth in sync. The stand works with the Pi in a case and without a case.

**Honest status:** the 3D design and software have been checked on a computer (geometric checks and 4 automated tests with a fake Jarvis). Nothing has been printed, sliced, or connected to a real screen or microphone. The `/conversa` route does not yet exist in anyone’s Jarvis: the contract is in the guide.

## Guide and downloads

**https://inematds.github.io/robo-conversa/guia/en/**

Includes a render of the actual model, an interactive 3D model, dimensions, a bill of materials, STL, a ZIP of the parts, a ZIP of the software, and step-by-step instructions for printing, assembly, and software.

## How much it costs

The guide, the 3D parts, and the software are free. You pay for the parts (Raspberry Pi 3, screen, microphone, speaker, filament) and you need a 3D printer and a Jarvis server of your own. The robot doesn't charge per use, but the AI on your server might. Check prices on the official websites.

- **🧠 AI:** The kit doesn't include AI or require a subscription. Your Jarvis is what understands your voice and responds. If an AI helps you create the /conversa route, it uses up your plan's limit.
- **⚙️ Software, no AI:** The Raspberry Pi runs the animated face, the recording, the audio, and the simple fallback voice (espeak-ng). The tests use a mock Jarvis. None of this uses AI.
- **🔌 External service:** The only call that leaves the Pi goes to your Jarvis server. If it uses a paid voice or AI service, the charge comes from that service, depending on what you choose.

## What’s in the kit

This kit helps you build a desktop robot with an animated face that records your voice, sends it to your Jarvis server, and plays the response. It is a study: nothing has been printed yet. Here’s what you get:

**The main parts**

- **[3D parts for the large version](guia/downloads/robo-conversa-pecas.zip)**: includes seven models for printing the stand for the 7-inch screen, with an adapter for a Pi without a case and an optional speaker box.
- **[3D parts for the compact version](guia/downloads/robo-conversa-compacta-pecas.zip)**: includes three models for the 2.4-inch screen: head front, cover, and post with base. Measure your screen first.
- **[Jarvis bridge](software/ponte/robo.py)**: records your voice on the Pi, sends it to your server, and plays the response. If no audio comes back, it uses the Pi's basic voice. Requires Python 3.
- **[Face for the large screen](software/rosto/index.html)**: shows eyes and a mouth in the browser that change at each stage of the conversation. The mouth opens according to the volume of the response.
- **[Face for small screens](software/rosto/rosto_fb.py)**: draws the same face directly on the screen, with no browser, and saves a preview image. Requires Python and two libraries.
- **[Part generators](cad)**: recalculate the models when you change the measurements and stop if a check fails. Require Python and 3D libraries.

**What comes with it**

- **[Mock Jarvis](software/ponte/jarvis_falso.py)**: imitates the server on your computer: it returns a fixed sentence and a 1-second sound, so you can test without the real Jarvis.
- **[Automated tests](software/testes)**: check the simulated conversation, a server outage, the face drawings, and touch, with no real microphone or screen.
- **[3D assemblies](estudo)**: show the parts of each version already fitted together, so you can rotate and inspect them in a 3D viewer. They are not meant for printing.
- **[Verification reports](estudo/verificacao.json)**: list the part sizes and the fit checks done on the computer, one list for each version.
- **[Measurement table](referencias/dimensoes.md)**: shows where the measurements for the large version come from and flags which ones are estimates and need to be checked with calipers.
- **[Notes before printing](guia/downloads/LEIA-ANTES-DE-IMPRIMIR.txt)**: tell you what to measure, the print order, and the screws for each version.

## The process, from start to finish

Who does what: 🧠 session with Nei · ⚙️ script · 🤖 `claude -p`.

1. 🧠 Decide on the screen, Pi, and how to use it (with/without a case). Dimensions and limits are in `cad/gerar.py` (parameters at the top).
2. ⚙️ Generate the parts and run verification: `../robos-impressos/.venv/bin/python cad/gerar.py` (writes to `estudo/`: STL, GLB, `verificacao.json`, `partes-mundo/`, `partes-explodida/`). Stops at the first failed check.
3. ⚙️ Quick preview of the parts: `blender -b -P scripts/previa.py -- estudo/partes-mundo estudo/previa`.
4. ⚙️ Face preview: `chromium --headless=new --screenshot=estudo/rosto-<estado>.png "file://$PWD/software/rosto/index.html?estado=<estado>"`; assemble `estudo/rosto-estados.png` (contact sheet of 5 states).
5. ⚙️ Final renders (Blender, CPU, ~4 min), using the render queue: `~/projetos/wifi/scripts/fila-vaga render robo-conversa -- env AMOSTRAS=320 blender -b -P scripts/render_guia.py -- estudo estudo/renders`; copy to `guia/assets/r-*.jpg`.
6. ⚙️ Banners from the actual render: `python3 scripts/banners.py` (no AI artwork: the robot has not been printed yet).
7. 🧠 Software: `python3 software/testes/test_ponte.py` (4 tests; starts a fake Jarvis, checks states, token, mouth, and server failure).
8. 🧠 Copy STL, GLB, and `verificacao.json` to `guia/downloads/` and rebuild both ZIPs (parts and software).
9. 🧠 Write the PT guide (`python3 scripts/monta_guia.py` → `guia/index.html`); ⚙️ translate to EN/ES: `python3 ~/projetos/wifi/scripts/traduz-pagina-codex.py html --base guia --pages index.html --langs en es --site-url https://inematds.github.io/robo-conversa/guia/en/` and then `python3 scripts/pos_guia.py`.
10. 🤖 Independent guide reviewer; check at 360 px and 1280 px over local HTTP.
11. 🧠 Commit and push (author inematds); GitHub Pages publishes automatically. Push over SSH (the HTTPS token does not have the `workflow` scope).
12. 🧠 Portal (inema.club) and INEMA.ROBOT topic; the guide video will be added later at the `<!-- VIDEO -->` marker.
13. 🧠 Compact version (2.4″ GPIO screen, USB microphone): `../robos-impressos/.venv/bin/python cad/gerar_compacta.py` (writes `estudo/compacta/`); small-screen face: `python3 software/testes/test_rosto_fb.py` (7 tests) and `python3 software/rosto/rosto_fb.py --png <state> x.png`.
14. 🧠 Pending: print, measure (the 2.4″ screen uses TYPICAL dimensions), and assemble; expose `/conversa` in Jarvis; real test with a microphone and speaker.

## Files

- `cad/gerar.py`: generates the 7 parts of the large version (7″ screen, with a microphone pocket and a speaker box), the assembly, and the checks.
- `cad/gerar_compacta.py`: compact version (Pi 3 + 2.4″ screen + USB microphone): 3 parts and checks.
- `software/rosto/`: animated face (HTML). `software/ponte/robo.py`: Pi bridge (standard library only). `software/ponte/jarvis_falso.py`: test server.
- `guia/`: PT/EN/ES page, images, and downloads.
- `referencias/dimensoes.md`: where each dimension comes from.
