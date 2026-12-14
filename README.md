# Gestão de Trocas, Devoluções & Prevenção de Perdas

Relatório desenvolvido em **Power BI** para o monitoramento de trocas, devoluções e prevenção de
perdas em uma rede varejista. O painel mapeia os motivos das devoluções, identifica filiais e
fornecedores críticos e mensura o impacto financeiro da perda, apoiando as equipes de Operações e
Prevenção de Perdas na ação sobre a causa raiz.

---

## Visão Geral

Toda devolução carrega um custo — financeiro, operacional e de relacionamento — que raramente é
consolidado. Esta solução reúne as ocorrências de troca, seus motivos e os cadastros de produtos e
lojas em um modelo único, transformando um problema difuso em um mapa claro de onde, por que e
quanto se perde.

> **Nota de confidencialidade:** todos os dados exibidos no arquivo `.pbix` são fictícios e
> anonimizados, criados exclusivamente para demonstração de portfólio.

---

## Contexto de Negócio

Devolução tratada como evento isolado esconde padrões. Quando as ocorrências são analisadas em
conjunto, aparecem os motivos recorrentes (defeito, validade, desacordo comercial), as filiais com
incidência acima da média e os fornecedores que puxam o índice para cima. Sem essa visão, a empresa
absorve a perda de forma passiva, sem base para negociar com fornecedor nem para corrigir processo.

O painel expõe esses padrões e o custo associado, deslocando a gestão de reativa para preventiva.

## O Problema que Resolve

- **Perda absorvida passivamente**, sem mensuração do custo total de devoluções.
- **Motivos de devolução não consolidados**, impedindo ação sobre a causa raiz.
- **Filiais e fornecedores críticos invisíveis** na análise caso a caso.
- **Falta de base objetiva** para negociação com fornecedor problemático.

## Público e Decisões Apoiadas

- **Prevenção de perdas:** ataca as causas raiz e reduz a incidência.
- **Compras / Comercial:** negocia com fornecedores de maior índice de devolução.
- **Operações:** identifica filiais críticas e padroniza processos.

## Impacto e Valor Gerado

Expôs os motivos, as filiais e os fornecedores com mais devolução e o custo financeiro da perda,
permitindo atacar a causa raiz e negociar com o fornecedor problemático — reduzindo perda e
melhorando o resultado operacional.

---

## Arquitetura de Dados e Abordagem Técnica

### Fontes de dados
- **Ocorrências de troca / devolução** (com motivo e valor).
- Cadastros de **produtos** e **lojas / filiais**.
- Base de suporte tratada em Excel (`Para analise, tendência de trocas.xlsm`).

### Transformação (Power Query / M)
Tratamento das ocorrências de troca, padronização de motivos, associação com cadastros de produto e
loja e cálculo do custo por ocorrência. A base auxiliar em Excel é integrada e higienizada na camada
de consulta.

### Modelagem dimensional (Star Schema)
- **Fato Ocorrências de Troca** — grão por devolução (quantidade e valor).
- **Dimensão Filial** — unidade onde ocorreu.
- **Dimensão Motivo** — classificação da causa.
- **Dimensão Produto / Fornecedor** — item e origem.

### Principais medidas (DAX) — lógica implementada

```DAX
Qtd de Trocas       = COUNTROWS( FatoTrocas )
Custo Total Trocas  = SUM( FatoTrocas[Valor] )
Taxa de Devolucao % = DIVIDE( [Custo Total Trocas], [Faturamento Bruto] )
Trocas por Filial   = CALCULATE( [Qtd de Trocas], ALLEXCEPT( DimFilial, DimFilial[Filial] ) )
```

> As fórmulas descrevem a lógica de cálculo do relatório e servem como referência de leitura do modelo.

---

## Indicadores e Análises (KPIs)

- **Volume & Custo Total de Trocas:** quantidade e montante financeiro de produtos devolvidos.
- **Taxa de Devolução (% sobre vendas):** proporção entre vendas brutas e devoluções por filial.
- **Matriz de Motivos de Devolução:** classificação das causas (defeito, validade, desacordo, etc.).
- **Ranking de Filiais & Fornecedores:** unidades e fabricantes com maior índice de ocorrências.

## Estrutura de Páginas do Relatório

1. **01 · Visão Executiva de Trocas & Limites Operacionais** — acompanhamento de perdas realizadas frente ao teto aceitável (`0,20%` sobre a meta) por loja, carteira de comprador, desvio mercadológico (*estouro em carmesim vs. folga em verde*) e macro-categoria.
2. **02 · Vendas & Performance Comercial × Trocas** — cruzamento direto entre tendência de faturamento, atingimento de meta comercial e árvore de decomposição do volume financeiro de trocas.
3. **03 · Pareto 80/20, Criticidade & Raio-X Analítico** — curva de concentração Classe A de trocas por setor, agrupamento Loja × Setor por faixa de criticidade (*Estouro Crítico >150%*, *Atenção*, *Controlado*) e matriz analítica expansível completa.

## Como Visualizar

O relatório é apresentado pelas imagens da seção **Prints** abaixo e pelo PDF executivo consolidado na pasta `docs/`. Todos os valores, filiais e carteiras são fictícios e anonimizados para demonstração de portfólio.

## Estrutura de Arquivos

```text
README.md    -> Documentacao do projeto (contexto de negocio + DER + arquitetura tecnica)
docs/        -> Prints em alta resolucao das paginas e PDF executivo para LinkedIn
etl/         -> Scripts Python (Pandas + SQLAlchemy) de carga e qualidade de dados
sql/         -> Schema DDL real do banco MySQL com chave-hash idempotente
```

## Apresentação Executiva em PDF

> 📄 **[Clique aqui para abrir o PDF da Apresentação Executiva (Carrossel LinkedIn)](docs/Dashboard_Gestao_Trocas_LinkedIn.pdf)**

---

## Prints do Relatório por Página

### 01. Capa Executiva
![Capa Executiva](docs/01_Capa_Executiva.png)

### 02. Visão Executiva de Trocas & Limites Operacionais (0,20% s/ Meta)
![Visão Executiva de Trocas e Limites](docs/02_Visao_Executiva_Limites.png)

### 03. Performance Comercial, Tendência de Vendas & Decomposição de Trocas
![Performance Comercial e Eficiência de Trocas](docs/03_Vendas_Performance_Trocas.png)

### 04. Curva de Pareto 80/20, Faixas de Criticidade & Matriz Analítica
![Pareto 80/20 e Matriz de Criticidade](docs/04_Pareto_Criticidade_Matriz.png)

## Autor

Vitor Santos — Análise de Dados e Inteligência Comercial (Varejo).

## 🗺️ Modelo de Dados (DER)

Modelo dimensional do banco MySQL `trocas`, com **duas fatos**: `fato_movimentacao` (entradas/saídas de estoque de trocas, com saldo e custo) e `fato_mensal` (metas e limites por comprador/categoria). Renderizado pelo GitHub via Mermaid. *Dados fictícios de demonstração.*

```mermaid
erDiagram
    dim_comprador ||--o{ dim_mercadologico : "responsável por"
    dim_mercadologico ||--o{ dim_produtos : "classifica"
    dim_produtos ||--o{ fato_movimentacao : "movimenta"
    dim_lojas ||--o{ fato_movimentacao : "na loja"
    dim_lojas ||--o{ fato_mensal : "meta por loja"
    dim_comprador ||--o{ fato_mensal : "meta por comprador"
    dim_mercadologico ||--o{ fato_mensal : "meta por categoria"

    dim_comprador {
        int pk_comprador PK
        varchar comprador UK
    }
    dim_lojas {
        int pk_loja PK
        varchar loja UK
    }
    dim_mercadologico {
        int pk_mercadologico PK
        varchar mercadologico UK
        int fk_comprador FK
    }
    dim_produtos {
        int pk_produto PK
        varchar produto
        int fk_mercadologico FK
    }
    fato_movimentacao {
        varchar pk_transacao_hash PK "hash idempotente (dedup)"
        datetime _data
        int fk_produto FK
        int fk_loja FK
        decimal estoque_anterior
        decimal quantidade_entrada
        decimal quantidade_saida
        decimal estoque_atual
        decimal custo_unitario
        decimal custo_total
        varchar motivo
    }
    fato_mensal {
        int pk_meta PK
        date _data
        int id_loja FK
        int fk_comprador FK
        int fk_mercadologico FK
        decimal meta_faturamento
        decimal tendencia_vendas
        decimal limite_trocas
    }
```

### 📐 Métricas e cálculos derivados (camada analítica / DAX)
- **Saldo de estoque** (`estoque_atual`) recalculado a cada movimentação (`estoque_anterior + entrada − saída`)
- **Custo total** = `quantidade × custo_unitário` (impacto financeiro da perda)
- **Trocas × limite**: % de devoluções frente ao `limite_trocas` definido por comprador/categoria
- **Meta × realizado**: `tendencia_vendas` e `meta_faturamento` vs. movimentação real
- **Qualidade de dados**: `pk_transacao_hash` garante idempotência (sem duplicatas na carga)

## ⚙️ ETL, Qualidade de Dados & Modelo físico
Pipeline que alimenta o painel (consolidado neste repositório):
- **`sql/schema.sql`** — DDL real do banco MySQL `trocas` (exportado via `SHOW CREATE TABLE`).
- **`etl/`** — scripts Python (Pandas + SQLAlchemy): carga do fluxo de trocas e rotinas de **qualidade de dados** (`normalizar_banco.py`, `corrigir_banco.py`, `fix_duplicatas.py`) com chave-hash idempotente.
