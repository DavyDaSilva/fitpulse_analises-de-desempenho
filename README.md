# FitPulse — Análise de Dados e Consultoria para a Diretoria

Projeto de **Análise de Dados e Big Data** desenvolvido para a diretoria da rede de academias **FitPulse** (Grupo 7 · Prof. Giuliano Richards Ribeiro · 25/09/2026).

---

## Sobre a Empresa

A **FitPulse** é uma rede de academias com **4 unidades** (**Zona Sul**, **Centro**, **Zona Norte** e **Shopping**), que oferece **5 modalidades principais** (Musculação, Dança, Crossfit, Pilates e Natação), **4 tipos de plano** (Mensal, Trimestral, Anual e Avulso), aplicativo próprio de treino e uma equipe de **12 instrutores**.

Para apoiar a tomada de decisão da diretoria, analisamos uma base de **400 alunos** e **25 variáveis originais** (além de 4 colunas auxiliares de segmentação), abrangendo matrículas entre janeiro de 2025 e março de 2026.

| Indicador Geral da Base | Valor |
| :--- | ---: |
| Total de alunos analisados | **400** |
| Unidades | **4** (Zona Sul: 115 · Centro: 110 · Zona Norte: 99 · Shopping: 76) |
| Taxa geral de cancelamento | **38,8%** (155 cancelados · 245 ativos) |
| Nota média de satisfação geral (1 a 5) | **3,50** |
| Gasto mensal total com manutenção de equipamentos | **R$ 213.118,74** |
| Alunos que utilizam o app de treino | **47,8%** (191 alunos · nota média do app: 3,92) |

### 📌 0 — Mind Map dos Dados

![📌 0 — Mind Map dos Dados da FitPulse](fitpulse-analise_images/0.png)

> **Cuidados metodológicos com a base (4 armadilhas tratadas):** (1) **Brancos legítimos** em `Avaliacao_App` (209 vazios de quem não usa o app) foram ignorados na média — tratá-los como zero derrubaria a nota de 3,92 para 1,87; (2) **Sintoma vs. causa** controlado por estratificação para temperatura, custo de manutenção e `Meses_Permanencia`; (3) **Intuição sobre a equipe** testada isolando o instrutor sobrecarregado (`INS_7`); (4) **Separadores do CSV** (vírgula entre colunas e ponto decimal) importados corretamente como números.

---

## Pergunta da diretoria

A diretoria trouxe **3 perguntas centrais** e um **Desafio Extra** (escolher uma única intervenção prioritária e estimar seu impacto).

---

### 1. Por que os alunos estão cancelando?

**Resposta direta:** A **frequência mensal** é o fator mais forte. Quem faz **até 4 check-ins por mês** cancela **78,6%** das vezes; quem faz **5 ou mais** cancela **28,2%** — quase **3 vezes menos** (2,8×). Esse padrão se mantém dentro de todos os planos, e na faixa intermediária (5 a 8 check-ins), o uso do app reduz o cancelamento de **53,6%** para **23,4%**.

![📌 1 — Taxa de cancelamento por check-ins e por plano](fitpulse-analise_images/1.png)

#### Tabela 1.1 — Taxa de cancelamento por faixa de check-ins no mês

| Faixa de check-ins/mês | Alunos | Cancelados | Taxa de cancelamento | Nota média |
| :--- | ---: | ---: | ---: | ---: |
| **0–4 (abaixo do corte)** | **84** | **66** | **78,6%** | **3,33** |
| 5–8 | 116 | 48 | 41,4% | 3,54 |
| 9–12 | 115 | 34 | 29,6% | 3,46 |
| 13+ | 85 | 7 | 8,2% | 3,65 |
| **No corte ou acima (5+)** | **316** | **89** | **28,2%** | **3,54** |

#### Tabela 1.2 — Cruzamento de frequência com plano (corte em 5 check-ins/mês)

| Plano | Alunos (< 5 check-ins) | Taxa (< 5 check-ins) | Alunos (≥ 5 check-ins) | Taxa (≥ 5 check-ins) |
| :--- | ---: | ---: | ---: | ---: |
| Anual | 8 | **62,5%** | 85 | 15,3% |
| Trimestral | 17 | **52,9%** | 81 | 18,5% |
| Mensal | 31 | **83,9%** | 132 | 35,6% |
| Avulso | 28 | **92,9%** | 18 | 77,8% |

**Ação recomendada:** Gerar toda semana uma lista de alunos abaixo de 5 check-ins no mês para contato ativo do instrutor e envio do treino pelo aplicativo.

---

### 2. Onde estamos perdendo dinheiro sem perceber?

**Resposta direta:** Em **manutenção corretiva de equipamentos em estado Crítico**. Eles atendem apenas **13,0% dos alunos** (52 alunos), mas consomem **35,5% de todo o gasto mensal de manutenção** (**R$ 75.704,75** de R$ 213.118,74). O custo médio por aluno no estado Crítico é de **R$ 1.455,86** — **4,8× maior** que no equipamento Ok (R$ 301,19) — e ainda entrega a pior satisfação (**2,29** contra 3,81) e o maior cancelamento (**51,9%** contra 36,6%).

![📌 2 — Participação de alunos vs. gasto de manutenção e concentração por unidade](fitpulse-analise_images/2.png)

#### Tabela 2.1 — Custo de manutenção, satisfação e cancelamento por estado do equipamento

| Status dos equipamentos | Alunos | % dos alunos | Custo total (R$) | % do custo | Custo médio/aluno (R$) | Nota média | Cancelamento |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Ok | 246 | 61,5% | 74.092,52 | 34,8% | 301,19 | 3,81 | 36,6% |
| Manutenção Parcial | 102 | 25,5% | 63.321,47 | 29,7% | 620,80 | 3,35 | 37,3% |
| **Crítico** | **52** | **13,0%** | **75.704,75** | **35,5%** | **1.455,86** | **2,29** | **51,9%** |
| **Total** | **400** | **100,0%** | **213.118,74** | **100,0%** | **532,80** | **3,50** | **38,8%** |

#### Tabela 2.2 — Distribuição dos equipamentos críticos e custo de manutenção por unidade

| Unidade | Ok | Manutenção Parcial | Crítico | Total de alunos | Custo total (R$) | % do custo |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| **Zona Norte** | 33 | 36 | **30** | 99 | **74.536,35** | **35,0%** |
| Zona Sul | 79 | 26 | 10 | 115 | 54.978,24 | 25,8% |
| Centro | 85 | 18 | 7 | 110 | 47.334,12 | 22,2% |
| Shopping | 49 | 22 | 5 | 76 | 36.270,03 | 17,0% |

> **Observação:** **57,7%** dos casos críticos (30 de 52) estão concentrados na **Zona Norte**. Dentro do grupo Crítico, gastar acima da mediana em manutenção não melhora a nota (2,19 vs. 2,38 abaixo da mediana): é dinheiro gasto em remendo.

**Ação recomendada:** **Trocar, não consertar**, os equipamentos em estado Crítico, começando pela unidade **Zona Norte**.

---

### 3. O que estraga a experiência do aluno?

**Resposta direta:** **Sala lotada no horário de pico** (acompanhada de alto nível de ruído, correlação `r = 0,80`). Quando a lotação atinge **80% a 100%**, a nota média despenca para **2,69**, contra **4,11** quando fica abaixo de 40%. O gargalo acontece à **Noite** (83,4% de lotação média e nota 2,93). Já **temperatura** e **experiência do instrutor** parecem culpadas à primeira vista, mas não explicam a queda na nota quando controladas adequadamente.

![📌 3 — Nota média de satisfação por lotação no pico e por horário](fitpulse-analise_images/3.png)

#### Tabela 3.1 — Lotação, ruído, temperatura, satisfação e cancelamento por horário preferencial

| Horário | Alunos | Lotação média | Ruído médio (dB) | Temperatura média (°C) | Nota média | Cancelamento |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| Almoço | 55 | 41,3% | 60,9 | 24,6 | 3,89 | 36,4% |
| Tarde | 89 | 47,5% | 63,8 | 24,7 | 3,87 | 38,2% |
| Manhã | 117 | 52,3% | 65,2 | 24,8 | 3,71 | 37,6% |
| **Noite** | **139** | **83,4%** | **78,4** | **25,7** | **2,93** | **41,0%** |

#### Tabela 3.2 — Controle de confusão: nota média por faixa de lotação × temperatura da sala

| Lotação \ Temperatura (°C) | Até 23,9 °C | 24,0–25,9 °C | 26,0 °C ou mais |
| :--- | ---: | ---: | ---: |
| 0–39% | 4,07 | 4,17 | 4,00 |
| 40–59% | 4,03 | 3,78 | 3,76 |
| 60–79% | 3,05 | 3,40 | 3,35 |
| **80–100%** | **2,50** | **2,76** | **2,68** |

> **Sobre a equipe de instrutores:** O instrutor **`INS_7`** (2 anos de casa) atende em média **45,7 alunos** — o dobro dos demais (~23 alunos) — e registra nota **2,83** e **51,6%** de cancelamento. Retirando o `INS_7`, novatos (0 a 2 anos: nota **3,69**) e veteranos (10+ anos: nota **3,72**) entregam a mesma experiência. O problema é **sobrecarga**, não falta de experiência.

**Ação recomendada:** Espalhar o pico noturno (reserva de horário e limite de lotação pelo app, além de planos promocionais no almoço e à tarde) e **dividir a carteira do instrutor `INS_7`**.

---

### 4. Desafio Extra — Uma única intervenção: qual escolher e quantos cancelamentos evita?

**Escolha recomendada:** **Trocar os equipamentos em estado Crítico.**

Comparando os **52 alunos** com equipamento Crítico com a taxa de cancelamento dos alunos com equipamento Ok dentro da mesma faixa de frequência, estimamos **~6 cancelamentos evitados** (de 27 reais para 20,8 esperados), uma **economia mensal de R$ 60.042,92 em manutenção** e um salto na nota média de **2,29 para 3,81**.

![📌 4 — Estimativa de impacto da troca dos equipamentos críticos](fitpulse-analise_images/4.png)

#### Tabela 4.1 — Estimativa de cancelamentos evitados com a troca dos equipamentos críticos

| Faixa de check-ins | Alunos afetados | Cancelaram (real) | Taxa de referência (Ok) | Cancelariam (esperado) |
| :--- | ---: | ---: | ---: | ---: |
| 0–4 | 12 | 10 | 78,4% | 9,4 |
| 5–8 | 14 | 9 | 35,6% | 5,0 |
| 9–12 | 21 | 7 | 28,1% | 5,9 |
| 13+ | 5 | 1 | 10,3% | 0,5 |
| **Total** | **52** | **27** | **—** | **20,8 (~6 evitados)** |

#### Tabela 4.2 — Comparativo entre as intervenções avaliadas

| Intervenção | Alunos afetados | Cancelamentos evitados | Economia mensal (R$) | Impacto na nota média |
| :--- | ---: | ---: | ---: | :--- |
| **Trocar equipamentos críticos** | **52** | **~6,2** (27 → 20,8) | **R$ 60.042,92** | **2,29 → 3,81 (+1,52)** |
| Dividir carteira do `INS_7` | 64 | ~6,0 (33 → 27,0) | R$ 0,00 | 2,83 → ~3,65 (+0,82) |

> **Por que não priorizar apenas uma campanha para quem vai pouco?** Embora a frequência seja o fator mais forte, a base não informa qual percentual de alunos uma campanha conseguiria reativar. Já a troca dos equipamentos tem estimativa defensável e **se paga com a própria economia de manutenção**.

---

## Hipóteses levantadas

Antes de abrir a planilha, o grupo formulou **8 hipóteses**. Cada uma foi testada cruzando pelo menos duas variáveis da base: **5 foram confirmadas** e **3 foram derrubadas**.

| # | Hipótese levantada | Resultado | Evidência nos dados |
| :-: | :--- | :--- | :--- |
| 1 | Quem vai pouco à academia cancela mais. | ✅ **Confirmada** (a mais forte) | Até 4 check-ins/mês: **78,6%** cancelam; 5 ou mais: **28,2%**. |
| 2 | É o preço: plano mensal cancela mais que o anual. | ✅ **Confirmada** (pesa menos que frequência) | Anual **19,4%**, Mensal **44,8%**, Avulso **87,0%**. Porém, dentro de cada plano, quem vai pouco cancela muito mais. |
| 3 | Equipamento ruim afasta o aluno. | ✅ **Confirmada** | Crítico: nota **2,29** e **51,9%** de cancelamento; Ok: nota **3,81** e **36,6%**. |
| 4 | Gastar mais com manutenção melhora a experiência. | ❌ **Derrubada** | Dentro do estado Crítico, quem gasta acima da mediana tem nota **2,19** contra **2,38** de quem gasta menos. |
| 5 | Sala quente derruba a nota. | ❌ **Derrubada** | Mantendo a lotação fixa, a nota permanece estável em todas as faixas de temperatura (calor é sintoma da lotação). |
| 6 | Instrutor mais experiente segura o aluno. | ❌ **Derrubada** | Sem o `INS_7` (sobrecarregado), novatos (0–2 anos: **3,69**) e veteranos (10+ anos: **3,72**) têm a mesma nota. |
| 7 | Sala lotada estraga a experiência. | ✅ **Confirmada** | Lotação abaixo de 40%: nota **4,11**; 80% ou mais: nota **2,69**. |
| 8 | Quem usa o app de treino cancela menos. | ✅ **Confirmada** (na faixa intermediária) | Na faixa de 5 a 8 check-ins/mês: sem app **53,6%** cancelam; com app, **23,4%**. |

---

## Estrutura do Repositório

```text
fitpulse-analise/
├── README.md
└── images/
    ├── 0.png  # Mind Map dos dados da FitPulse
    ├── 1.png  # Pergunta 1: Cancelamento por check-ins e por plano
    ├── 2.png  # Pergunta 2: Gasto de manutenção e equipamentos críticos por unidade
    ├── 3.png  # Pergunta 3: Satisfação por lotação no pico e por horário
    └── 4.png  # Desafio Extra: Impacto da troca dos equipamentos críticos
```
