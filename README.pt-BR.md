# Stock Control

*Idioma:* [English](README.md) | **Português (pt-BR)**

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![Interface](https://img.shields.io/badge/Interface-CLI-4D4D4D)
![Armazenamento](https://img.shields.io/badge/Armazenamento-Em%20mem%C3%B3ria-lightgrey)
![Dependências](https://img.shields.io/badge/Depend%C3%AAncias-Nenhuma-brightgreen)

Aplicação de linha de comando interativa, em um único arquivo, para gerenciar um pequeno estoque de produtos. Permite cadastrar, listar, ordenar, buscar, atualizar e remover produtos, além de gerar resumos financeiros (valor total do estoque, lucro presumido e um relatório geral formatado). Todos os dados ficam em memória e são iniciados com 12 produtos de informática de exemplo.

---

## Arquitetura e Visão Geral do Sistema

* **Problema:** Pequenos negócios e estudantes frequentemente precisam de uma ferramenta mínima para controlar quantidades, custos e preços de venda sem configurar um banco de dados.
* **Solução:** Um script Python orientado a menu. O estoque é mantido em uma única string delimitada (`estoque_inicial`); cada opção do menu é uma função que interpreta essa string, opera sobre ela e imprime o resultado.

```mermaid
flowchart TD
    U["Usuário (terminal)"] --> M["main(): laço do menu"]
    M --> I["introducao(): imprime o menu"]
    M --> D{"Opção selecionada 1-11"}
    D -->|"1, 5, 8"| W["Operações de escrita: cadastro, remover, atualizar"]
    D -->|"2, 3, 4, 6, 7"| R["Operações de leitura: listar, ordenar, buscar, esgotados, baixa quantidade"]
    D -->|"9, 10, 11"| F["Operações financeiras: valor total, lucro, relatório"]
    W --> S[("estoque_inicial: string delimitada")]
    R --> S
    F --> P["processar_estoque(): lista de dicts"]
    P --> S
    W --> M
    R --> M
    F --> M
    M --> E["finalizar(): continuar ou sair"]
```

### Formato dos dados

Os produtos são separados por `#` e os campos de cada produto por `;`:

```text
descricao;codigo;quantidade;custo;preco_venda#descricao;codigo;...
```

---

## Stack Tecnológica

| Componente / Camada | Tecnologia | Papel na Arquitetura |
| :--- | :--- | :--- |
| Linguagem | Python 3.10+ | Toda a aplicação (usa `match`/`case`, introduzido no 3.10) |
| Interface | `input()` / `print()` | Menu interativo no terminal |
| Persistência | String em memória | Estoque mantido em `estoque_inicial` apenas durante a sessão |
| Dependências | Somente biblioteca padrão | Nenhum pacote de terceiros necessário |

---

## Estrutura do Projeto

```text
stock-control/
├── README.md                  # Documento em inglês
├── README.pt-BR.md            # Este documento (português do Brasil)
└── stock-control-code.py      # Aplicação inteira (~420 linhas)
    ├── introducao()                    # Imprime o menu de 11 opções
    ├── finalizar()                     # Pergunta se deseja executar outra ação
    ├── cadastro_produto()              # [1] Cadastrar produtos
    ├── listagem_produtos()             # [2] Listar produtos
    ├── ordenar_produtos_quantidade()   # [3] Ordenar por quantidade
    ├── buscar_produto()                # [4] Buscar por nome ou código
    ├── remover_produto()               # [5] Remover / reduzir quantidade
    ├── consultar_produto_esgotado()    # [6] Produtos esgotados (qtd = 0)
    ├── filtrar_baixa_quantaide()       # [7] Baixa quantidade (limite padrão 5)
    ├── validar_atualizacao()           # Auxiliar de validação das atualizações
    ├── atualizar_estoque()             # [8] Atualizar um campo do produto
    ├── processar_estoque()             # Converte a string em dicts
    ├── calcular_valor_total_estoque()  # [9] Valor total do estoque
    ├── calcular_lucro_presumido()      # [10] Lucro presumido
    ├── gerar_relatorio_estoque()       # [11] Relatório geral formatado
    └── main()                          # Laço do menu / ponto de entrada
```

---

## Opções do Menu

| # | Ação | Função |
| :-: | :--- | :--- |
| 1 | Cadastro de produto | `cadastro_produto()` |
| 2 | Listagem de produtos | `listagem_produtos()` |
| 3 | Ordenar produtos por quantidade | `ordenar_produtos_quantidade()` |
| 4 | Buscar produto (nome ou código) | `buscar_produto()` |
| 5 | Remover produto / reduzir quantidade | `remover_produto()` |
| 6 | Consultar produtos esgotados | `consultar_produto_esgotado()` |
| 7 | Filtrar produtos de baixa quantidade | `filtrar_baixa_quantaide()` |
| 8 | Atualizar produto | `atualizar_estoque()` |
| 9 | Calcular o valor total do estoque | `calcular_valor_total_estoque()` |
| 10 | Calcular o lucro presumido do estoque | `calcular_lucro_presumido()` |
| 11 | Gerar relatório geral do estoque | `gerar_relatorio_estoque()` |

---

## Principais Funcionalidades e Exemplos de Código

Conversão da string de estoque em registros estruturados:

```python
def processar_estoque():
    produtos = []
    itens = estoque_inicial.split('#')
    for item in itens:
        descricao, codigo, quantidade, custo, preco_venda = item.split(';')
        produtos.append({
            'descricao': descricao,
            'codigo': int(codigo),
            'quantidade': int(quantidade),
            'custo': float(custo),
            'preco_venda': float(preco_venda)
        })
    return produtos
```

Lucro presumido (margem × quantidade, somado sobre todos os itens):

```python
lucro_total = sum((p['preco_venda'] - p['custo']) * p['quantidade'] for p in produtos)
```

Regras de atualização em `atualizar_estoque()`: o campo é escolhido com `d` (descrição), `c` (código), `q` (quantidade), `ci` (custo do item) ou `pv` (preço de venda). Em `q`, o valor informado é um **delta** somado à quantidade atual, e a atualização é rejeitada se deixar o estoque negativo. Em `pv`, é rejeitada se o preço for menor que o custo do item.

---

## Modelo de Dados

| Campo | Tipo | Descrição |
| :--- | :--- | :--- |
| `descricao` | `str` | Nome do produto |
| `codigo` | `int` | Código do produto |
| `quantidade` | `int` | Unidades em estoque |
| `custo` | `float` | Custo unitário |
| `preco_venda` | `float` | Preço de venda unitário |

---

## Como Executar

### Pré-requisitos
- Python **3.10 ou superior** (necessário para `match`/`case`)

### Instalação e Configuração do Ambiente
```bash
git clone https://github.com/jluispbraga/stock-control.git
cd stock-control
```
Não é necessário ambiente virtual nem instalação de dependências.

### Execução Local
```bash
python stock-control-code.py
```
Digite o número de uma opção (1–11) no prompt. Após cada ação, o programa pergunta `Deseja executar outra ação?`; responda `n`, `nao` ou `não` para sair.

### Execução dos Testes
O repositório ainda não possui testes automatizados.

---

## Destaques Técnicos e Limitações Conhecidas

* **Zero dependências:** roda em qualquer ambiente com Python 3.10+.
* **Armazenamento em string:** simples de popular e inspecionar, mas os dados se perdem ao encerrar o programa.
* **Limitações conhecidas (candidatas a melhoria):**
  * As opções 9, 10 e 11 usam a lista criada uma única vez na inicialização, portanto **não** refletem produtos cadastrados, removidos ou atualizados durante a sessão. Chamar `processar_estoque()` novamente antes de cada cálculo resolveria isso.
  * `validar_atualizacao()` retorna `True` quando a validação **falha** (o nome sugere o oposto), e a verificação de preço também é aplicada às atualizações de quantidade com o preço padrão `0.0`.
  * A ordenação (opção 3) compara quantidades como strings, então `10` aparece antes de `5`.
  * As entradas numéricas não são protegidas por `try/except`, então uma entrada inválida (por exemplo, letras no lugar de número) gera uma exceção.
  * O primeiro prompt da função de busca não tem espaço/dois-pontos ao final, e o nome da função `filtrar_baixa_quantaide` contém um erro de digitação.

---

## Licença
Nenhuma licença foi especificada até o momento.
