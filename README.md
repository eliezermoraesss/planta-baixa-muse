# 🏠 Casa K10 3D — versão Muse

Tour 3D da planta da **Casa K10**: casa térrea de **66 m²** em terreno de **10 m × 20 m** (projeto K10 Construtora). Esta é a **versão do Muse**, criada juntando o melhor das versões Claude e Gemini do mesmo projeto — leve como a do Claude, completa como a do Gemini, em um único arquivo HTML sem Tailwind.

🌐 **Site publicado:** https://casa-k10-3d-muse.vercel.app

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

## Controles

| Ação | Desktop | Celular |
|---|---|---|
| Andar | `W A S D` ou setas (`Shift` corre) | D-pad ou dedo na metade esquerda |
| Olhar | Arrastar o mouse | Dedo na metade direita |
| Altura da câmera | `Q` / `E` | — |
| Vista aérea | Botão 🛸 + arrastar/scroll | Botão 🛸 + arrastar |
| Teto / Dia-noite | Botões 🏠 e ☀️/🌙 | Idem |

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

- **Versão Claude** (leve e direta): https://casa-k10-3d-claude.vercel.app · repo `planta-baixa-claude`
- **Versão Gemini** (completa, Tailwind + OrbitControls): https://casa-k10-3d-gemini.vercel.app · repo `planta-baixa-gemini`
