# 🏠 Planta da Casa 3D — versão Muse

Tour 3D da planta da casa: casa térrea de **66 m²** em terreno de **10 m × 20 m** (planta da construtora). Esta é a **versão do Muse**, criada juntando o melhor das versões Claude e Gemini do mesmo projeto — leve como a do Claude, completa como a do Gemini, em um único arquivo HTML sem Tailwind.

🌐 **Site publicado:** https://casa-planta-3d-muse.vercel.app

## A planta

Garagem, entrada, sala de estar, sala de jantar, cozinha com península, lavanderia externa, hall, três dormitórios (sendo uma suíte), banheiro social e banheiro da suíte — todos mobiliados, com muros, portão e carro na garagem.

## O que veio de cada versão

**Do Claude (leveza e precisão):**
- Geometria em escala real (metros), cômodos mobiliados e **colisão** em paredes/móveis
- Arquivo único enxuto (~18 KB), abertura rápida, sem framework de CSS
- Vista aérea orbitável e **liga/desliga o teto**
- HUD com o nome do cômodo atual
- Controles touch: metade esquerda anda, metade direita olha

**Do Gemini (experiência completa):**
- ☀️🌙 **Modo dia/noite**, com luzes internas e luminárias acendendo à noite
- 📍 **Teleporte animado para 12 lugares**: fachada/garagem, sala de estar, sala de jantar, cozinha, hall, dormitório 01, banho social, dormitório 02, banho suíte, suíte, lavanderia e quintal
- ⌨️ `Q`/`E` para descer/subir a altura da câmera
- 📱 **D-pad na tela** para andar no celular
- Interface em painéis de vidro (glassmorphism) com cabeçalho do projeto

## Planta baixa, PDF e STEP

- **📐 Planta / PDF** (botão no tour): abre `planta.html`, página com a planta baixa 2D desenhada da mesma geometria do 3D (cômodos, áreas e cotas do terreno 10 m × 20 m), com botões para baixar **PDF** vetorial A4, **imagem PNG** e **SVG** — tudo gerado no navegador, sem arquivo binário no repositório.
- **⬇ Baixar STEP** (botão no tour): converte todo o projeto para **STEP AP214** e baixa o arquivo `planta-da-casa.step`, gerado no navegador a partir dos sólidos da cena (paredes, laje, piso do terreno, móveis e carro como blocos com posição e dimensões reais em metros), para abrir em CAD como FreeCAD ou SolidWorks. Cilindros viram blocos equivalentes.

## Controles

| Ação | Desktop | Celular |
|---|---|---|
| Andar | `W A S D` ou setas (`Shift` corre) | D-pad ou dedo na metade esquerda |
| Olhar | Arrastar o mouse | Dedo na metade direita |
| Altura da câmera | `Q` / `E` | — |
| Vista aérea | Botão 🛸 + arrastar/scroll | Botão 🛸 + arrastar |
| Teto / Dia-noite | Botões 🏠 e ☀️/🌙 | Idem |
| Planta / PDF / STEP | Botões 📐 e ⬇ na barra inferior | Idem |

## Como rodar localmente

Site estático de arquivo único, sem build e sem instalar nada:

```bash
open index.html
# ou
python3 -m http.server 8000   # depois http://localhost:8000
```

## Tecnologia

- HTML + CSS + JavaScript puro
- [Three.js](https://threejs.org/) (r128) via CDN (cdnjs) — **é preciso internet** para o 3D renderizar; sem a CDN a página carrega, mas o tour não abre

## Outras versões do mesmo projeto

- **Versão Claude** (leve e direta): https://casa-planta-3d-claude.vercel.app · repo `planta-baixa-claude`
- **Versão Gemini** (completa, Tailwind + OrbitControls): https://casa-planta-3d-gemini.vercel.app · repo `planta-baixa-gemini`
