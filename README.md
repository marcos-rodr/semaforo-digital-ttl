# 🚦 Semáforo Digital TTL — Cruzamento de Duas Vias

Aplicação web didática, visual e interativa que simula um **controlador de semáforo de duas vias em hardware puro** (sem microcontroladores), utilizando circuitos integrados da família TTL série `74LS` e o temporizador `NE555N`.

Todo o simulador está contido em um **único arquivo HTML** (`index.html`), sem dependências externas, facilitando o compartilhamento e a publicação instantânea (GitHub Pages, abertura local no navegador, etc.).

---

## ✨ Funcionalidades do Simulador

- **Cruzamento Animado (Via 1 × Via 2):** Semáforos sincronizados com carros animados que respeitam os sinais Verde, Amarelo e Vermelho.
- **Estágio 1 — Gerador de Clock (`NE555N` em modo astável):**
  - Ajuste em tempo real do potenciômetro $R_B$ ($1\text{ k}\Omega$ a $10\text{ k}\Omega$) com $R_A = 10\text{ k}\Omega$ e $C_1 = 100\text{ }\mu\text{F}$.
  - Cálculo instantâneo de $t_H$, $t_L$, frequência $f$ e duração do ciclo completo (16 estados).
  - Osciloscópio em tempo real mostrando a carga/descarga de $V_{C1}$ entre $\frac{1}{3}V_{CC}$ e $\frac{2}{3}V_{CC}$ e a onda quadrada no Pino 3 (`OUT`).
  - LED azul de clock em modo *sink* (ativo baixo — apaga na borda de subida $0 \rightarrow 1$, quando o contador avança).
- **Estágio 2 — Contador Síncrono de 4 Bits (`SN74LS193N`):**
  - 4 LEDs indicadores ($Q_D, Q_C, Q_B, Q_A$) com contagem crescente módulo 16 (`0000` a `1111`).
- **Estágio 3 — Lógica Combinacional (`2× HD74LS08P` + `DM74LS10`):**
  - Diagrama lógico SVG animado com fios energizados em tempo real.
  - Uso de portas NAND de 3 entradas (`DM74LS10`) com entradas extras em $+5\text{ V}$ como inversores `NOT` para gerar $\overline{Q_D}$ e $\overline{X}$.
  - Indicador contínuo de **Exclusão Mútua** entre as duas vias.
- **Tabela-Verdade Interativa:** Clique em qualquer um dos 16 estados para inspecioná-lo imediatamente.
- **Mapas de Karnaugh:** Os 6 mapas de 4 variáveis em código de Gray (`00, 01, 11, 10`) com destaque da célula ativa em tempo real.
- **Laboratório de Falhas:** Simulação de erros clássicos de montagem em protoboard (inversão $Q_A \leftrightarrow Q_B$, pinos auxiliares do `DM74LS10` sem $+5\text{ V}$, troca $X \leftrightarrow \overline{X}$ e ausência do capacitor de desacoplamento $C_2 = 470\text{ }\mu\text{F}$).
- **Compartilhamento por URL:** O botão **Compartilhar** salva o estado atual, o valor de $R_B$ e a falha selecionada no hash da URL (`#s=...&rb=...&f=...`).

---

## 🧠 Equações Lógicas

Definindo a variável auxiliar $X = Q_A \cdot Q_B \cdot Q_C$:

| Semáforo | Saída | Equação | Estados Ativos |
| :--- | :--- | :--- | :--- |
| **Via 1** | Verde ($V_1$) | $Q_D \cdot \overline{X}$ | `8` a `14` (7 pulsos) |
| **Via 1** | Amarelo ($A_1$) | $Q_D \cdot X$ | `15` (1 pulso) |
| **Via 1** | Vermelho ($R_1$) | $\overline{Q_D}$ | `0` a `7` (8 pulsos) |
| **Via 2** | Verde ($V_2$) | $\overline{Q_D} \cdot \overline{X}$ | `0` a `6` (7 pulsos) |
| **Via 2** | Amarelo ($A_2$) | $\overline{Q_D} \cdot X$ | `7` (1 pulso) |
| **Via 2** | Vermelho ($R_2$) | $Q_D$ | `8` a `15` (8 pulsos) |

---

## 🧩 Lista de Componentes do Circuito Real

- `1×` CI `NE555N` (DIP-8) — Oscilador astável
- `1×` CI `SN74LS193N` (DIP-16) — Contador binário síncrono de 4 bits
- `2×` CIs `HD74LS08P` (DIP-14) — Portas AND de 2 entradas
- `1×` CI `DM74LS10` (DIP-14) — Portas NAND de 3 entradas (usadas como inversores)
- `11×` LEDs de 5 mm (1 azul de clock, 4 binários, 2 verdes, 2 amarelos, 2 vermelhos)
- `11×` Resistores de $220\text{ }\Omega$ (limitadores de corrente dos LEDs)
- `1×` Resistor de $10\text{ k}\Omega$ ($R_A$) e `1×` Potenciômetro de $10\text{ k}\Omega$ ($R_B$)
- `1×` Capacitor eletrolítico de $100\text{ }\mu\text{F}$ ($C_1$) e `1×` de $470\text{ }\mu\text{F}$ ($C_2$)
- Fonte regulada de $5\text{ V}_{DC}$

---

## 🚀 Como Usar

1. Abra o arquivo [`index.html`](index.html) diretamente em qualquer navegador moderno, **ou**
2. Publique o repositório no **GitHub Pages** (`Settings → Pages → Deploy from a branch → main / root`) para gerar um link público instantâneo.
