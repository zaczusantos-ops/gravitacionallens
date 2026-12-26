<div align="center">

# 🕳️ Schwarzschild Gravitational Lensing Simulator

**Simulador interativo de deflexão da luz e lentes gravitacionais no espaço-tempo de Schwarzschild (Relatividade Geral)**  
*Interactive HTML5 Canvas simulator for gravitational lensing and light deflection in Schwarzschild spacetime (General Relativity)*

[![Live Demo](https://img.shields.io/badge/Live_Demo-Launch_Simulator-38BDF8?style=for-the-badge&logo=googlechrome&logoColor=0B1020&labelColor=0B1020)](https://zaczusantos-ops.github.io/gravitacionallens/)
[![HTML5 Canvas](https://img.shields.io/badge/HTML5-Canvas_2D-F59E0B?style=for-the-badge&logo=html5&logoColor=white&labelColor=0B1020)](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API)
[![JavaScript](https://img.shields.io/badge/Vanilla_JS-Zero_Dependencies-818CF8?style=for-the-badge&logo=javascript&logoColor=white&labelColor=0B1020)](#english)

[🇧🇷 Português](#português) · [🇺🇸 English](#english) · [🚀 Abrir Simulador](https://zaczusantos-ops.github.io/gravitacionallens/)

</div>

---

## Português

Um simulador científico leve e interativo em **HTML5 Canvas + JavaScript puro** (zero dependências) para visualizar a deflexão gravitacional de um raio de luz ao passar próximo a uma massa esférica $M$ no espaço-tempo de **Schwarzschild** — um resultado clássico da **Relatividade Geral** e tema recorrente em olimpíadas avançadas de Física e Astronomia (IPhO / IOAA).

### 📐 Modelo Físico (Unidades Geométricas $G = c = 1$)

Em unidades geométricas ($G = c = 1$), o simulador calcula e renderiza em tempo real:

- **Raio de Schwarzschild ($R_s$):**
  $$R_s = 2M$$

- **Ângulo de Deflexão Teórico de Einstein (aproximação de campo fraco):**
  $$\Delta\phi = \frac{4M}{b}$$

- **Equação da Trajetória Geodésica Nula (1ª ordem em $M/b$):**
  $$u(\theta) = \frac{1}{r(\theta)} = \frac{\sin\theta}{b} + \frac{M}{b^2}\left(1 + \cos^2\theta\right)$$

onde $b$ é o **parâmetro de impacto** e $M$ é a **massa gravitacional** central.

### ✨ Recursos Interativos

- **Controles em Tempo Real:** Sliders e campos numéricos sincronizados para variar o parâmetro de impacto $b \in [5, 200]$ e a massa $M \in [1, 50]$.
- **Painel de Telemetria:** Exibe instantaneamente $b$, $M$, o raio de Schwarzschild $R_s$ e o ângulo de deflexão teórico $\Delta\phi$ (em radianos).
- **Comparação Visual:** Plota simultaneamente o objeto massivo, a linha tracejada da trajetória retilínea não-defletida ($b$) e a curva geodésica verde do fóton.

### 📁 Arquivos

- [`index.html`](index.html) — Simulador interativo completo de órbita de luz (Schwarzschild), servido no GitHub Pages.
- [`Index.html`](Index.html) — Diagrama estático inicial ilustrativo do parâmetro de impacto $b$.

### 🚀 Como Usar

- **Online:** Acesse diretamente em **[zaczusantos-ops.github.io/gravitacionallens](https://zaczusantos-ops.github.io/gravitacionallens/)**.
- **Localmente:** Basta clonar o repositório e abrir `index.html` em qualquer navegador moderno.

---

## English

A lightweight, zero-dependency interactive physics simulator built with **HTML5 Canvas + Vanilla JavaScript** to visualize the gravitational deflection of light passing near a spherical mass $M$ in **Schwarzschild spacetime** — a foundational prediction of **General Relativity** and a classic topic in advanced Physics and Astronomy Olympiads (IPhO / IOAA).

### 📐 Physical Model (Geometric Units $G = c = 1$)

In geometric units ($G = c = 1$), the simulator computes and plots in real time:

- **Schwarzschild Radius ($R_s$):**
  $$R_s = 2M$$

- **Einstein Deflection Angle (weak-field limit):**
  $$\Delta\phi = \frac{4M}{b}$$

- **First-Order Null Geodesic Trajectory ($u = 1/r$):**
  $$u(\theta) = \frac{1}{r(\theta)} = \frac{\sin\theta}{b} + \frac{M}{b^2}\left(1 + \cos^2\theta\right)$$

where $b$ is the **impact parameter** and $M$ is the central **gravitational mass**.

### ✨ Interactive Features

- **Real-Time Parameter Controls:** Synchronized range sliders and numeric inputs for impact parameter $b \in [5, 200]$ and mass $M \in [1, 50]$.
- **Live Telemetry Readout:** Continuously updates $b$, $M$, Schwarzschild radius $R_s$, and theoretical deflection $\Delta\phi$ (in radians).
- **Visual Reference Comparison:** Renders the central mass, the undeflected straight-line impact reference path, and the deflected light geodesic curve together on a 2D canvas.

### 🚀 Usage

- **Live Web App:** Open **[zaczusantos-ops.github.io/gravitacionallens](https://zaczusantos-ops.github.io/gravitacionallens/)**.
- **Offline:** Clone the repository and open [`index.html`](index.html) directly in any browser — no build step required.

---

<div align="center">
  <sub>Part of the <a href="https://zaczusantos-ops.github.io">zaczusantos-ops Scientific & Olympiad Portfolio</a> · <a href="https://github.com/zaczusantos-ops">@zaczusantos-ops</a></sub>
</div>
