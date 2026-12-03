# Stock Control

*Language:* **English** | [Português (pt-BR)](README.pt-BR.md)

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![Interface](https://img.shields.io/badge/Interface-CLI-4D4D4D)
![Storage](https://img.shields.io/badge/Storage-In--memory-lightgrey)
![Dependencies](https://img.shields.io/badge/Dependencies-None-brightgreen)

A single-file, interactive command-line application for managing a small product inventory. It lets you register, list, sort, search, update and remove products, and produces financial summaries (total stock value, presumed profit and a formatted general report). All data lives in memory and is seeded with 12 sample IT products.

---

## Architecture & System Overview

* **Problem:** Small businesses and learners often need a minimal tool to track stock quantities, costs and sale prices without setting up a database.
* **Solution:** A menu-driven Python script. The inventory is held in a single delimited string (`estoque_inicial`); each menu option is a function that parses that string, operates on it and prints the result.

```mermaid
flowchart TD
    U["User (terminal)"] --> M["main(): menu loop"]
    M --> I["introducao(): print menu"]
    M --> D{"Selected option 1-11"}
    D -->|"1, 5, 8"| W["Write operations: cadastro, remover, atualizar"]
    D -->|"2, 3, 4, 6, 7"| R["Read operations: list, sort, search, sold-out, low stock"]
    D -->|"9, 10, 11"| F["Financial operations: total value, profit, report"]
    W --> S[("estoque_inicial: delimited string")]
    R --> S
    F --> P["processar_estoque(): list of dicts"]
    P --> S
    W --> M
    R --> M
    F --> M
    M --> E["finalizar(): continue or exit"]
```

### Data format

Products are separated by `#`, and fields within a product by `;`:

```text
descricao;codigo;quantidade;custo;preco_venda#descricao;codigo;...
```

---

## Technology Stack

| Component / Layer | Technology | Role in Architecture |
| :--- | :--- | :--- |
| Language | Python 3.10+ | Entire application (uses `match`/`case`, introduced in 3.10) |
| Interface | `input()` / `print()` | Interactive terminal menu |
| Persistence | In-memory string | Inventory kept in `estoque_inicial` for the session only |
| Dependencies | Standard library only | No third-party packages required |

---

## Project Structure

```text
stock-control/
├── README.md                  # This document (English)
├── README.pt-BR.md            # Brazilian Portuguese version
└── stock-control-code.py      # Whole application (~420 lines)
    ├── introducao()                    # Prints the 11-option menu
    ├── finalizar()                     # Asks whether to run another action
    ├── cadastro_produto()              # [1] Register products
    ├── listagem_produtos()             # [2] List products
    ├── ordenar_produtos_quantidade()   # [3] Sort by quantity
    ├── buscar_produto()                # [4] Search by name or code
    ├── remover_produto()               # [5] Remove / reduce quantity
    ├── consultar_produto_esgotado()    # [6] Sold-out products (qty = 0)
    ├── filtrar_baixa_quantaide()       # [7] Low stock (default limit 5)
    ├── validar_atualizacao()           # Validation helper for updates
    ├── atualizar_estoque()             # [8] Update a product field
    ├── processar_estoque()             # Parses the string into dicts
    ├── calcular_valor_total_estoque()  # [9] Total stock value
    ├── calcular_lucro_presumido()      # [10] Presumed profit
    ├── gerar_relatorio_estoque()       # [11] Formatted general report
    └── main()                          # Menu loop / entrypoint
```

---

## Menu Options

| # | Action | Function |
| :-: | :--- | :--- |
| 1 | Register product | `cadastro_produto()` |
| 2 | List products | `listagem_produtos()` |
| 3 | Sort products by quantity | `ordenar_produtos_quantidade()` |
| 4 | Search product (name or code) | `buscar_produto()` |
| 5 | Remove product / reduce quantity | `remover_produto()` |
| 6 | List sold-out products | `consultar_produto_esgotado()` |
| 7 | Filter low-quantity products | `filtrar_baixa_quantaide()` |
| 8 | Update product | `atualizar_estoque()` |
| 9 | Calculate total stock value | `calcular_valor_total_estoque()` |
| 10 | Calculate presumed profit | `calcular_lucro_presumido()` |
| 11 | Generate general report | `gerar_relatorio_estoque()` |

---

## Key Features & Code Examples

Parsing the stock string into structured records:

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

Presumed profit (margin × quantity, summed over all items):

```python
lucro_total = sum((p['preco_venda'] - p['custo']) * p['quantidade'] for p in produtos)
```

Update rules in `atualizar_estoque()`: the field is chosen with `d` (description), `c` (code), `q` (quantity), `ci` (item cost) or `pv` (sale price). For `q`, the value entered is a **delta** added to the current quantity, and the update is rejected if it would make stock negative. For `pv`, it is rejected if the price is below the item's cost.

---

## Data Model

| Field | Type | Description |
| :--- | :--- | :--- |
| `descricao` | `str` | Product name |
| `codigo` | `int` | Product code |
| `quantidade` | `int` | Units in stock |
| `custo` | `float` | Unit cost |
| `preco_venda` | `float` | Unit sale price |

---

## Getting Started / How to Run

### Prerequisites
- Python **3.10 or newer** (required for `match`/`case`)

### Installation & Environment Setup
```bash
git clone https://github.com/jluispbraga/stock-control.git
cd stock-control
```
No virtual environment or dependency installation is needed.

### Running Locally
```bash
python stock-control-code.py
```
Type an option number (1–11) at the prompt. After each action you are asked `Deseja executar outra ação?`; answer `n`, `nao` or `não` to exit.

### Running Tests
The repository has no automated tests yet.

---

## Technical Highlights & Known Limitations

* **Zero dependencies:** runs anywhere Python 3.10+ is installed.
* **String-based storage:** simple to seed and inspect, but data is lost when the program exits.
* **Known limitations (candidates for improvement):**
  * Options 9, 10 and 11 use the list built once at startup, so they do **not** reflect products registered, removed or updated during the session. Calling `processar_estoque()` again before each calculation would fix this.
  * `validar_atualizacao()` returns `True` when validation **fails** (the name suggests the opposite), and its price check is also applied to quantity updates with the default price of `0.0`.
  * Sorting (option 3) compares quantities as strings, so `10` sorts before `5`.
  * Numeric input is not wrapped in `try/except`, so invalid input (for example letters instead of a number) raises an exception.
  * The first prompt in the search function lacks a trailing space/colon, and the function name `filtrar_baixa_quantaide` contains a typo.

---

## License
No license has been specified yet.
