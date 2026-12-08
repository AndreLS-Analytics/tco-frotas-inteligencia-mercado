# 🚗 Motor de Decisão TCO: Flex vs. Híbrido/Elétrico

**Inteligência de Mercado para Frotas Corporativas (São Paulo, 2026)**

---

## 📌 O Problema de Negócio

Gestores de frota enfrentam um dilema financeiro recorrente: renovar com veículos **Flex** (menor custo de aquisição, tecnologia madura) ou migrar para **Híbrido/Elétrico** (menor custo operacional, mas com maior investimento inicial e depreciação incerta)?

A maioria das comparações limita-se ao custo por quilômetro (CPK) de combustível. Este projeto compara o custo de combustível/energia por km e a diferença de preço de aquisição, com os dados que estão neste repositório — e deixa explícito o que **não** foi calculado (ver "Limitações"). Não é um TCO completo.

---

## 🛠 Stack Técnica

* **Linguagem:** Python (Pandas) para ETL e modelagem de custos.
* **Visualização:** Power BI (Dashboard em desenvolvimento).
* **Fontes de Dados:** ANP (combustíveis), FIPE (valor de mercado), SEFAZ-SP (tributação).

---

## 📁 Arquivos do Repositório

```text
tco-frotas-inteligencia-mercado/
├── README.md                 # Esta documentação
├── analise_tco.ipynb         # Notebook com todos os cálculos abaixo
└── assets/
    ├── dim_veiculo.csv       # Veículo, categoria e preço de aquisição
    ├── fato_consumo.csv      # Tipo de energia, consumo urbano e preço unitário
    ├── tco_frotas_dim_veiculo.png   # Diagrama da dimensão
    └── tco_frotas_fato_consumo.png  # Diagrama do fato
```

Correção em relação à versão anterior do README: a pasta é `assets`, não `/ativos`. E não existe um arquivo `fato_simulacao` neste repositório — só `dim_veiculo.csv` e `fato_consumo.csv`. Os cálculos de simulação (custo por km, custo mensal e break-even) estão no notebook `analise_tco.ipynb`, não em um CSV `fato_simulacao`.

---

## 🏗 Arquitetura do Modelo (Star Schema)

O projeto utiliza uma modelagem em **Star Schema** para garantir escalabilidade e facilitar a integração com ferramentas de BI:

* **Dimensão:** `dim_veiculo` (cadastro e especificações técnicas).
* **Fato:** `fato_consumo` (eficiência energética e preço unitário da energia).

Os diagramas da modelagem estão na pasta `assets`.

---

## 📊 Dados de Entrada (dos arquivos do repositório)

### Veículos — `assets/dim_veiculo.csv`

| Veículo | Categoria | Preço de aquisição |
| --- | --- | --- |
| Toyota Corolla Sedan XEi 2.0 | Flex | R$ 163.481,00 |
| Toyota Corolla Cross XRV Hybrid | Híbrido | R$ 179.273,00 |
| BYD Dolphin GS 38kWh | Elétrico | R$ 149.990,00 |

### Consumo e preço da energia — `assets/fato_consumo.csv`

| Veículo | Tipo de energia | Consumo urbano | Preço unitário |
| --- | --- | --- | --- |
| Flex | Gasolina | 11,6 km/l | R$ 5,80 |
| Flex | Etanol | 8,0 km/l | R$ 3,90 |
| Híbrido | Gasolina | 17,8 km/l | R$ 5,80 |
| Elétrico | Eletricidade | 6,2 km/kWh | R$ 0,85 |

---

## 📊 Resultados — só combustível, sem IPVA/depreciação/manutenção

**Ressalva importante, válida para todos os números abaixo: são só custos de combustível/energia. Não incluem IPVA, depreciação, manutenção, seguro nem infraestrutura de recarga, porque o dataset não traz esses dados. Não somar esses itens aos valores abaixo.**

### Custo por km

Fórmula: `custo_por_km = preco_unitario_energia / consumo_urbano`

| Veículo | Custo por km |
| --- | --- |
| Flex — Gasolina | R$ 0,5000 |
| Flex — Etanol | R$ 0,4875 |
| Híbrido — Gasolina | R$ 0,3258 |
| Elétrico | R$ 0,1371 |

### Custo mensal de combustível/energia

Fórmula: `custo_mensal = custo_por_km x km rodados no mês`

| Veículo | 1.000 km/mês | 2.000 km/mês | 3.000 km/mês | 4.000 km/mês |
| --- | --- | --- | --- | --- |
| Flex — Gasolina | R$ 500,00 | R$ 1.000,00 | R$ 1.500,00 | R$ 2.000,00 |
| Flex — Etanol | R$ 487,50 | R$ 975,00 | R$ 1.462,50 | R$ 1.950,00 |
| Híbrido — Gasolina | R$ 325,84 | R$ 651,69 | R$ 977,53 | R$ 1.303,37 |
| Elétrico | R$ 137,10 | R$ 274,19 | R$ 411,29 | R$ 548,39 |

### Diferença de aquisição e break-even — só combustível

Fórmulas:

```
diferenca_aquisicao = preco_aquisicao (veículo comparado) - preco_aquisicao (Flex)
economia_por_km = custo_por_km (Flex) - custo_por_km (veículo comparado)
break-even (km) = diferenca_aquisicao / economia_por_km
```

| Comparação | Diferença de aquisição | Economia por km | Break-even (só combustível) |
| --- | --- | --- | --- |
| Híbrido vs Flex Gasolina | R$ 15.792,00 a mais | R$ 0,1742/km | **≈ 90.677 km** (≈ 45,3 meses a 2.000 km/mês, preços constantes) |
| Híbrido vs Flex Etanol | R$ 15.792,00 a mais | R$ 0,1617/km | **≈ 97.688 km** (≈ 48,8 meses a 2.000 km/mês, preços constantes) |
| Elétrico vs Flex Gasolina | R$ 13.491,00 a menos | R$ 0,3629/km | **Não há break-even a pagar** — o elétrico já é mais barato na compra e economiza por km |

Leitura: só em combustível, o híbrido se paga em ≈ 90.677 km contra o Flex a gasolina e em ≈ 97.688 km contra o Flex a etanol. O elétrico não precisa "se pagar": além de custar R$ 13.491,00 a menos na compra, ele economiza R$ 0,3629/km contra o Flex a gasolina. Isso não decide a compra sozinho — sem IPVA, depreciação e manutenção, não dá para afirmar qual veículo tem o menor TCO total.

---

## ⚖️ Premissas e Limitações

* Análise baseada em dados de mercado de 2026.
* Escopo restrito ao estado de São Paulo.
* **Não foi calculado TCO completo.** O dataset não traz taxa de IPVA, taxa de depreciação, custo de manutenção, seguro nem custo de recarga/infraestrutura — portanto nenhum desses itens foi calculado neste projeto.
* CAPEX não inclui instalação de infraestrutura de recarga.
* Preços e consumos são exatamente os dos arquivos `assets/dim_veiculo.csv` e `assets/fato_consumo.csv`, sem reajuste e sem projeção.
* Os meses de break-even acima assumem 2.000 km/mês constantes e preços constantes, só para ilustrar a ordem de grandeza.

---

## ✅ Status do Projeto

* ✅ **Modelagem de Dados (Python/Pandas):** Concluída — notebook `analise_tco.ipynb` com os cálculos acima.
* ✅ **Estrutura de Arquivos (Star Schema):** Organizada na pasta `assets`.
* ⏳ **Dashboard (Power BI):** Em desenvolvimento.

---

## 🚀 Como Reproduzir

Pré-requisitos: Python 3 com Pandas instalado.

```bash
# 1. Clonar o repositório e entrar na pasta
git clone https://github.com/AndreLS-Analytics/tco-frotas-inteligencia-mercado.git
cd tco-frotas-inteligencia-mercado

# 2. Abrir o notebook (ele lê assets/dim_veiculo.csv e assets/fato_consumo.csv)
jupyter notebook analise_tco.ipynb
# ou, sem Jupyter, executar as células de código em um arquivo .py
# com os mesmos comandos do notebook, a partir da raiz do repositório
```

O notebook carrega os dois CSVs, faz o merge por `veiculo_id`, calcula custo por km, custo mensal para 1.000/2.000/3.000/4.000 km, diferença de aquisição e break-even só de combustível, e termina com a seção de limitações.

---

*Projeto desenvolvido como parte do portfólio de Inteligência de Mercado.*
