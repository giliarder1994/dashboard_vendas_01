# 📊 Dashboard de Análise de Vendas e Desempenho Comercial

Dashboard interativo desenvolvido no **Power BI** com o objetivo de transformar dados comerciais e financeiros em uma visão executiva, analítica e orientada à tomada de decisão. O relatório está estruturado em quatro páginas complementares, conectando faturamento geral, desempenho por produto/categoria, perfil de clientes e controle de recebimentos.

---

## 🎯 Objetivos do Projeto

* Acompanhar os principais indicadores de desempenho comercial e financeiro (**KPIs**).
* Identificar tendências de faturamento, sazonalidade e categorias/produtos mais rentáveis.
* Analisar a distribuição geográfica e por segmento da carteira de clientes.
* Monitorar a situação dos pagamentos (pagos, pendentes e atrasados) e a inadimplência por estado.
* Aplicar boas práticas de **UI/UX em BI** com tema escuro em azul-petróleo e destaques em verde-menta para facilitar a leitura e reduzir a fadiga visual.

---

## 🛠️ Ferramentas e Tecnologias

* **Power BI Desktop** — Modelagem de dados, medidas DAX e construção dos visuais.
* **MySQL / SQL** — Armazenamento, higienização e tratamento das bases (`clientes`, `produtos` e `vendas`).
* **DAX** — Criação de métricas de faturamento, lucro, margem percentual, ticket médio e proporção de vendas pagas.

---

## 📑 Estrutura do Dashboard

### 1. Análise de Vendas | Visão Geral
Visão executiva consolidada para acompanhamento rápido dos resultados da operação.
* **KPIs:** Faturamento (`R$ 2,47 Mi`), Lucro Bruto (`R$ 1,00 Mi`), Margem Percentual (`40,7%`), Total de Vendas (`450`) e Ticket Médio (`R$ 5,48 Mil`).
* **Visuais:** Evolução mensal do faturamento líquido, receita por categoria, distribuição de vendas por status (*Pago*, *Atrasado* e *Pendente*) e faturamento por estado.
* **Filtros interativos:** Mês, Categoria e Estado.

> `![Visão Geral](./assets/pagina-1-visao-geral.jpeg)`

### 2. Análise Comercial
Detalhamento da performance de vendas, descontos e rentabilidade do mix de produtos.
* **KPIs:** Faturamento Bruto (`R$ 2,56 Mi`), Faturamento Líquido (`R$ 2,47 Mi`), Descontos Concedidos (`R$ 93,80 Mil`) e Lucro Bruto (`R$ 1,00 Mi`).
* **Visuais:** Quantidade vendida por produto, faturamento líquido por categoria, lucro bruto por categoria e tabela analítica detalhada (produto, categoria, quantidade, faturamento líquido, custo total, lucro bruto e margem %).

> `![Análise Comercial](./assets/pagina-2-analise-comercial.jpeg)`

### 3. Clientes e Distribuição
Análise do perfil da base de clientes e concentração de receita por segmento e região.
* **KPIs:** Total de Vendas (`450`), Faturamento Líquido (`R$ 2,47 Mi`), Total de Clientes (`243`) e Ticket Médio (`R$ 5,48 Mil`).
* **Visuais:** Total de clientes por segmento (*Varejo*, *Atacado* e *E-commerce*), faturamento líquido por estado e por segmento, e tabela detalhada de clientes com total de vendas e receita líquida.

> `![Clientes e Distribuição](./assets/pagina-3-clientes-distribuicao.jpeg)`

### 4. Situação dos Pagamentos
Acompanhamento financeiro voltado ao controle de recebimentos e atrasos.
* **KPIs:** Vendas Pagas (`332`), Vendas Pendentes (`50`), Vendas Atrasadas (`68`) e Percentual de Vendas Pagas (`73,8%`).
* **Visuais:** Total de vendas e faturamento líquido por status de pagamento, ranking de vendas atrasadas por estado e tabela detalhada com ID da venda, data, cliente, produto, estado, receita líquida e status.

> `![Situação dos Pagamentos](./assets/pagina-4-situacao-pagamentos.jpeg)`


---

## 🚀 Como Executar o Projeto

1. Faça o download do arquivo `.pbix` neste repositório.
2. Abra o arquivo utilizando o **Power BI Desktop**.
3. Caso necessário, atualize o caminho da fonte de dados em **Transformar dados > Configurações da fonte de dados** para apontar para o seu banco/arquivo local.
4. Clique em **Atualizar** para carregar os dados e navegar entre as páginas.

---

## 👨‍💻 Autor

**Giliarde Rodrigues**  
Estudante de Engenharia de Software | Foco em Análise de Dados, SQL, Python e Power BI.

* **LinkedIn:** [linkedin.com/in/seu-usuario](https://www.linkedin.com/)
* **GitHub:** [github.com/seu-usuario](https://github.com/)
