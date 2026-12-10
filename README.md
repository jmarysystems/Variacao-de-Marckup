# Variação de Marckup

Consulta do marckup dos produtos por **Categoria, Subcategoria, Família ou Produto**.
Mesmo projeto que o Variação de Margens, trocando margem por marckup: app estático (SPA),
mesmo padrão visual e de login dos projetos Produtos, Pontos Extras e Produtos por
Fornecedor. Repositório previsto: **Variacao-de-Marckup**.

## O que mostra

- Seletor de visualização com 4 modos: **Categoria | Subcategoria | Família | Produto**.
- Filtros em cascata: Categoria → Subcategoria → Família, mais busca de produto por
  SKU, EAN ou descrição.
- Tabelas (exatamente estas colunas):
  - Categoria: Categoria | % Menor Variação | % Maior Variação | % Variação Média
  - Subcategoria: Categoria | Subcategoria | % Menor Variação | % Maior Variação | % Variação Média
  - Família: Categoria | Subcategoria | Família | % Menor Variação | % Maior Variação | % Variação Média
  - Produto: Categoria | Subcategoria | Família | Descrição do Produto | % Menor Variação | % Maior Variação | % Variação Média
- Definição dos %:
  - **Categoria/Subcategoria/Família**: menor e maior `markup_total` entre os produtos do grupo;
    % Variação Média = média **ponderada** do grupo (soma `valor_lucro` ÷ soma `valor_custo` × 100).
  - **Produto**: menor/maior/média = `markup_menor_loja` / `markup_maior_loja` / `markup_media_loja`
    do produto (marckup entre as lojas com venda).
  - Marckup = lucro ÷ custo das vendas mensais, com custo = venda − lucro (mesma definição
    do Produtos por Estabelecimento). Base: **set/2026 a nov/2026** (nota exibida no rodapé da tela).
  - `markup_total` é NULL quando o custo é <= 0 (marckup indefinido): nesses casos a célula
    mostra "—", o produto não entra no menor/maior do grupo e, se nenhum produto do grupo
    tiver custo > 0, a média do grupo também fica "—".
- % com 2 casas decimais e sinal (ex.: 121,98%); marckup negativo em vermelho. Contagem de linhas
  exibida. Paginação com "Carregar mais" (100 linhas por vez). Somente consulta — sem criar,
  editar ou excluir.

## Fonte de dados

Tabela `variacao_markup` no Supabase (mesmo projeto dos outros sistemas), uma linha por produto
com venda mensal:

| coluna | tipo | conteúdo |
|---|---|---|
| produto_id | uuid | id do produto |
| sku | text | código interno |
| descricao | text | descrição do produto |
| categoria / subcategoria / familia | text | descrições ('SEM CATEGORIA' etc. quando nulas) |
| valor_venda / valor_lucro / valor_custo | numeric | totais das vendas mensais (custo = venda − lucro) |
| markup_total | numeric | % lucro/custo do produto (NULL se custo <= 0) |
| markup_menor_loja / markup_maior_loja / markup_media_loja | numeric | % mínima, máxima e média simples entre as lojas com venda |
| n_lojas | int | nº de lojas com venda |

A tabela **não** é criada por este projeto — ela precisa existir no banco e estar liberada para
leitura do usuário logado (mesmo padrão de RLS da tabela `produtos`). A busca por **EAN** consulta
a tabela `produtos` (coluna `ean`) para resolver o SKU, pois `variacao_markup` não tem EAN.

## Estrutura de arquivos

```
index.html                  shell + watchdog (igual aos outros apps)
assets/
  config.js                 SUPABASE_URL/KEY (publishable), LOGIN_DOMAIN cotacao.app
  api.js                    Supabase Auth + REST (listar/listarTudo/contar), igual ao Produtos
  ui.js                     helpers (esc, fmt, toast, modal, badge)
  app.js                    login + sidebar escura + rota única
  styles.css                visual dos outros apps + zebra + seletor de modo + % negativo
  logica.js                 lógica pura (agregação, filtros, cascata) — sem acesso a rede
  views/
    tela.js                 tela principal: modos, filtros, tabelas
teste_logica.mjs            testes da lógica com dados mock (node)
```

Versão dos arquivos: `v=20261210a`.

## Como testar

### 1. Lógica (sem Supabase — já validado)

```bash
cd ~/workspace/variacao-markup
node teste_logica.mjs
# OK teste_logica: todas as asserções passaram.
```

Cobre: definição de marckup conferida à mão (venda 100, lucro 25, custo 75 → 33,33%;
venda 1000, lucro 300, custo 700 → 42,86%), agregação por categoria/subcategoria/família
(menor/maior/média ponderada lucro/custo), modo produto, filtros (categoria, SKU, descrição,
EAN), cascata e formatação de %.
Inclui casos-limite: marckup negativo, produto sem venda (`valor_venda = 0`,
`markup_total` nulo — não entra no menor/maior) e produto com custo 0 (`markup_total`
nulo — se for o único do grupo, menor/maior/média ficam "—").

Checagem de sintaxe de todos os módulos:

```bash
for f in assets/app.js assets/api.js assets/ui.js assets/config.js assets/logica.js assets/views/tela.js; do node --check "$f"; done
```

### 2. App completo (precisa da tabela no banco)

1. Criar a tabela `variacao_markup` no Supabase com as colunas acima e RLS de leitura
   para usuários autenticados.
2. Publicar no GitHub Pages (repositório `Variacao-de-Marckup`) ou servir localmente:
   ```bash
   cd ~/workspace/variacao-markup && python3 -m http.server 8000
   # abrir http://localhost:8000 (abrir index.html direto pelo arquivo não funciona:
   # módulos ES + Supabase exigem http)
   ```
3. Entrar com CPF/CNPJ e senha (login `documento@cotacao.app`, igual aos outros apps).
4. Conferir: os 4 modos, os filtros em cascata, a busca por SKU/EAN/descrição e os valores
   de uma categoria conhecida. Referência (convertida da análise de margem de 10/12/2026,
   base set–nov/2026 — o marckup preserva a ordem da margem, pois marckup = margem ÷ (1 − margem)):
   PERFUMARIA deve mostrar menor ≈ -11,36% (106518 COND PALMOLIVE) e maior ≈ 121,98%
   (5023 DESOD SENADOR). A média ponderada deve ser conferida direto na tabela
   `variacao_markup` após a criação.
