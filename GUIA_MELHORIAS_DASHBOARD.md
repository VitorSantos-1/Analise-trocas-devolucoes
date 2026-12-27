# Guia Executivo de Redesign, Gráficos, DAX e Aplicação — Dashboard de Trocas

Este documento consolida toda a reestruturação visual, analítica e técnica aplicada ao projeto **Dashboard de Trocas e Devoluções** (`Dashboard-trocas-devolucoes`), sem sobrescrever seus arquivos originais (`Analise de trocas.pbix` e `Analise de trocas.pbit`).

---

## 1. Diagnóstico do Relatório Anterior (Problemas Corrigidos)

Antes de redesenhar, foi feita uma auditoria completa no `.pbix`, no `.pbit` e na planilha `Para analise, tendência de trocas.xlsm`:

1. **Bug silencioso de relacionamento (`BACANA` vs. `MERCADÃO`):** a tabela `DIA 1` usa `MERCADÃO` e a tabela `Alguns dados` usa `BACANA`, quebrando o relacionamento `DIA 1[LOJA] → Alguns dados[LOJA]` para a Loja 02. **Corrigido no Power Query do `Analise de trocas v2.pbit`.**
2. **Filtros duplicados e NÃO sincronizados entre abas:** a página `Trocas` tinha 6 slicers (3 visíveis + 3 numa gaveta por bookmark) e a página `Compradores` tinha 3 slicers no topo, sem nenhum `syncGroup` entre abas. **Substituídos por uma barra lateral global fixa de 5 filtros 100% sincronizados em todas as páginas.**
3. **Medidas DAX com erro lógico ou retorno de texto:**
   - `Limite Trocas por Mercadológico` e `Trocas real por Mercadológico` usavam `FORMAT(..., "0.00%")`, retornando **texto** em vez de número (impedindo ordenação e plotagem).
   - `TENDENCIA POR MERCADOLÓGICO` dividia o texto de *Trocas Real* em vez de *Tendência de Vendas*.
   - `Faturamento por comprador` tentava filtrar `Alguns dados` a partir de `DIA 1[COMPRADORES]` contra a direção do relacionamento.
   - Os cards KPI antigos usavam um hack de `RUNNINGSUM` sobre `Meta Estoque Troca`.
4. **Escolhas inadequadas de gráficos:**
   - **Pizza (`pieChart`)** para comparar compradores frente ao limite (esconde quem estourou o teto).
   - **Área (`areaChart`)** para 4 lojas discretas (área implica continuidade temporal).
   - **Barra 100% empilhada (`hundredPercentStackedBarChart`)** para Real vs. Limite (esconde a magnitude em R$ e distorce o que é estouro vs. economia).
5. **Layout vermelho saturado com mascote 3D cobrindo gráficos:** baixo contraste de rótulos, fadiga visual e perda de 25% da área útil na direita.

---

## 2. Nova Arquitetura Visual (Identidade Carmesim Corporativa — Zero Cara de IA)

- **Resolução:** Full HD 16:9 (`1920 × 1080 px`).
- **Paleta:**
  - **Sidebar global (esquerda, 268 px):** Carmesim-vinho corporativo profundo (`#3A0A12` → `#1D0408`) com acento institucional (`#C81E2B`) — preserva o DNA vermelho da marca com sobriedade executiva.
  - **Canvas principal (1652 px):** Cinza neutro claro (`#F2F3F5`) com cards brancos (`#FFFFFF`) e bordas hairline (`#E2E5EA`) — garante contraste máximo para os dados e faz o vermelho de alerta (`#B91C1C`) saltar imediatamente nos estouros!
  - **Semântica:** `#0F766E` (Controlado `<85%` / Meta batida), `#D97706` (Atenção `85%–100%`), `#B91C1C` (Estouro `>100%`), `#334155` (Dados primários), `#CBD5E1`/`#94A3B8` (Meta / Limite de referência).

### Arquivos Entregues neste Repositório

| Pasta / Arquivo | Conteúdo |
|---|---|
| `Analise de trocas v2.pbit` | **Template Power BI completo pronto para abrir**, com Power Query corrigido, 39 medidas DAX, colunas de agrupamento, tema aplicado, 3 fundos Full HD, filtros globais sincronizados em todas as abas e 5 cards dinâmicos no topo. |
| `assets/backgrounds/bg_01_visao_geral_trocas_1920x1080.png` | Fundo Full HD 16:9 — Aba 1 (Visão de Trocas & Limites). |
| `assets/backgrounds/bg_02_performance_vendas_1920x1080.png` | Fundo Full HD 16:9 — Aba 2 (Performance Comercial & Eficiência). |
| `assets/backgrounds/bg_03_pareto_diagnostico_1920x1080.png` | Fundo Full HD 16:9 — Aba 3 (Pareto 80/20 & Raio-X Crítico). |
| `assets/backgrounds/bg_base_clean_1920x1080.png` | Fundo Full HD 16:9 limpo (sidebar + 5 cards + área livre para futuras abas). |
| `assets/cards/card_01..05_*` | Os **5 Cards modernos** (moldura limpa `@2x` + versão exemplo com dados reais + `preview_5_cards_topo.png`). |
| `assets/theme/tema_trocas_executivo.json` | Tema oficial importável no Power BI (`Exibição → Temas → Procurar temas`). |
| `dax/medidas_dax_trocas.dax` | Todas as 3 colunas calculadas e 39 medidas DAX comentadas, prontas para copiar e colar. |
| `docs/preview_01..03_*.png` | Previews Full HD renderizados com os dados reais das 3 abas. |

---

## 3. Os 5 Cards Executivos do Topo (Coordenadas Exatas em 1920×1080)

Todos os 5 cards ocupam `y = 94..232` (`h = 138 px`), largura `w = 308 px`, espaçamento `16 px`:

| # | Card | Coordenada X | Medida Principal | Contexto Secundário / Badge |
|---|---|---|---|---|
| 1 | **Meta de Faturamento** | `x = 292` | `[Meta Faturamento R$]` | Qtd. lojas e setores filtrados |
| 2 | **Tendência de Vendas** | `x = 616` | `[Tendência de Vendas R$]` | `% Desvio vs Meta`, `% Atingimento`, `Gap R$` |
| 3 | **Limite de Trocas** | `x = 940` | `[Limite de Trocas R$]` | `0,20% da Meta` e `% sobre Tendência` |
| 4 | **Trocas Realizadas** | `x = 1264` | `[Trocas Real R$]` | `% Consumo do Limite` + barra semáforo + `Taxa s/ Venda` |
| 5 | **Saldo vs. Limite** | `x = 1588` | `[Saldo de Trocas R$]` | `Qtd Setores em Estouro` + `Estouro Bruto` vs. `Folga Bruta` |

> **Como funcionam no Power BI:** no `Analise de trocas v2.pbit`, os 5 cards já vêm montados usando o visual **`HTML Content`** (que já estava instalado no seu `.pbix` original!) alimentado pelas medidas `Card HTML 01` a `Card HTML 05`. Caso prefira usar o **Novo Cartão nativo** do Power BI, basta colocar os cartões nos mesmos slots usando as medidas base + as medidas de cor condicional da pasta `05. Formatação Condicional`.

---

## 4. Mapa de Gráficos, Melhorias de Eixos X/Y e Novas Análises

### Aba 1 — Visão Executiva de Trocas & Limites
| Posição (`x, y, w, h`) | Gráfico | Por que substitui o antigo | Melhorias de Eixos X e Y |
|---|---|---|---|
| `292, 250, 932, 378` | **Colunas Clusterizadas:** Trocas Real vs. Limite por Loja | Comparação direta lado a lado; evidencia imediatamente o estouro de **181%** no `MERCADINHO`. | Eixo Y visível em `R$ k`, linhas de grade tracejadas suaves (`#E2E8F0`), ordenação por maior perda, tooltip com `% Consumo` e `Estouro Bruto`. |
| `1242, 250, 654, 378` | **Barras Horizontais Clusterizadas:** Trocas Real vs. Limite por Comprador | Substitui a **pizza** (que não mostrava quem estava acima ou abaixo do teto — agora salta aos olhos `ANA` em 459% e `JHONNE` em 331%). | Eixo Y categórico limpo à esquerda sem truncar nomes; Eixo X em `R$ k` com rótulos precisos. |
| `292, 646, 1020, 410` | **Barras Divergentes Condicionais:** Desvio de Trocas por Mercadológico (`Real − Limite`) | Substitui a **barra 100% empilhada**; separa visualmente estouro em carmesim (`Frios -R$ 2,1k`, `Hortifrúti -R$ 1,8k`, `Padaria Terc. -R$ 994`) vs. folga em verde (`Cereais`, `Mercearia Doce`, `Bebida`). | Eixo zero centralizado, formatação condicional dinâmica via `[Cor Desvio Trocas]`, ordenado do pior ofensor para a maior economia. |
| `1330, 646, 566, 410` | **Barras Clusterizadas por Macro-Categoria (NOVO)** | **Novo agrupamento gerencial** (`Perecíveis`, `Mercearia & Secos`, `Bebidas`, `Higiene/Limpeza`, `Serviços/Pet`) — revela que **Perecíveis concentram 57% das trocas e quase 90% do estouro bruto**. | Categorias agregadas via coluna calculada `Grupo Categoria`, eliminando ruído dos 18 setores para visão de diretoria. |

### Aba 2 — Performance Comercial & Eficiência
| Posição (`x, y, w, h`) | Gráfico | Evolução Aplicada | Melhorias de Eixos X e Y |
|---|---|---|---|
| `292, 250, 793, 378` | **Colunas Clusterizadas:** Tendência vs. Meta por Loja | Substitui o **gráfico de área** (inadequado para lojas discretas). | Eixo Y em `R$ M` (2 casas), ordenado por volume, tooltip com `% Atingimento` e `Índice de Eficiência`. |
| `1103, 250, 793, 378` | **Barras Horizontais:** Tendência vs. Meta por Comprador | Substitui a **pizza** e corrige o bug da medida antiga de meta por comprador. | Eixo X em `R$ M`, nomes claros no Eixo Y, sem legenda poluída. |
| `292, 646, 880, 410` | **Dispersão (Matriz de Performance — NOVO):** Tendência (X) × Taxa de Trocas % (Y) | **Nova análise de performance** por quadrantes: bolha dimensionada por `Trocas Real R$`, colorida por `Grupo Categoria` — mostra setores de alta venda com perda controlada (`Bebida`) vs. baixa venda com perda altíssima (`Padaria Terceirizada` 0,99%, `Pet Shop` 0,87%). | Títulos explícitos nos eixos X (`Tendência de Vendas R$`) e Y (`Taxa de Trocas s/ Venda %`), linha de referência em `0,20%`, grid nos dois eixos. |
| `1190, 646, 706, 410` | **Barras Horizontais:** Top Mercadológicos por Tendência vs. Meta | Substitui a barra 100% empilhada preservando a escala real de faturamento. | Eixo X em `R$ k`, ordenado por `Tendência de Vendas R$` DESC. |

### Aba 3 — Pareto 80/20, Criticidade & Raio-X Analítico (NOVA ABA)
| Posição (`x, y, w, h`) | Gráfico | Valor Analítico |
|---|---|---|
| `292, 250, 1030, 388` | **Combinado Colunas + Linha (Pareto 80/20):** Trocas por Mercadológico + `% Acumulado` | Mostra que **apenas 6 setores Classe A** (`Frios`, `Bebida`, `Hortifrúti`, `Mercearia Doce`, `Padaria Terceirizada`, `Mercearia Salgada`) concentram **80,6%** de todo o custo de trocas. Eixo Y primário em `R$ k` e Eixo Y secundário fixo de `0%` a `100%` com linha de corte em `80%`. |
| `1340, 250, 556, 388` | **Barras Horizontais (Agrupamento de Risco):** Trocas por Faixa de Criticidade | Agrupa as 72 combinações Loja × Setor em `Estouro Crítico (>150%)`, `Estouro (100–150%)`, `Sem Teto c/ Troca`, `Atenção` e `Controlado`, ordenadas logicamente por `Ordem Criticidade`. |
| `292, 656, 1604, 400` | **Matriz Expansível (`pivotTable`):** Loja → Comprador → Mercadológico | Drill-down completo com 10 indicadores (`Meta`, `Tendência`, `Ating. %`, `Limite`, `Trocas Real`, `Saldo`, `Consumo %`, `Taxa s/ Venda`, `Eficiência`, `Status`). |

---

## 5. Como Abrir e Usar no Power BI Desktop

### Opção A — Abrir o Projeto Pronto (`Analise de trocas v2.pbit`) *(Recomendado)*
1. Abra **`Analise de trocas v2.pbit`** com clique duplo no Power BI Desktop.
2. O Power BI carregará automaticamente os dados de `Para analise, tendência de trocas.xlsm` (já com o mapeamento `BACANA → MERCADÃO` corrigido!), todas as 39 medidas DAX, os 3 fundos Full HD 16:9, os 5 cards modernos e os 5 filtros globais sincronizados em todas as 3 abas.
3. Clique em **Arquivo → Salvar como** e salve como `Analise de trocas v2.pbix`.
4. *(Dica rápida)* No Power BI Desktop, selecione o visual `Pareto` ou `Matriz` se quiser ativar barras de dados ou ícones adicionais na coluna `Status`, e teste clicar em qualquer filtro na barra lateral esquerda — ele filtrará automaticamente as 3 abas simultaneamente!

### Opção B — Aplicar Manualmente no seu `.pbix` Atual
1. Importe o tema: **Exibição → Temas → Procurar temas** → selecione `assets/theme/tema_trocas_executivo.json`.
2. Ajuste o tamanho da página para **Personalizado: `1920 × 1080` px** e aplique o respectivo fundo em **Tela de fundo da tela → Imagem** (`assets/backgrounds/bg_01..03_*.png`, Ajuste: `Ajustar`, Transparência: `0%`).
3. No Power Query (`Transformar Dados`), abra a consulta `Alguns dados` e substitua `"BACANA"` por `"MERCADÃO"` na coluna `LOJA`.
4. Crie as 3 colunas calculadas e copie as medidas de `dax/medidas_dax_trocas.dax`.
5. Para sincronizar os filtros globais em todas as páginas: **Exibição → Sincronizar segmentações** e marque as colunas de sincronização e visibilidade nas 3 abas para `LOJA`, `COMPRADORES`, `Grupo Categoria`, `MERCADOLÓGICO` e `Faixa Criticidade`.
