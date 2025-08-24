# 💰 Análise de Viabilidade de Investimento em Franquia

[![Excel](https://img.shields.io/badge/Microsoft_Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)](https://www.microsoft.com/excel)

## 🎯 Visão Geral

**Análise de viabilidade financeira** para investimento de **R$ 320.000** em franquia alimentícia PizzaX. O estudo utiliza modelagem de fluxo de caixa livre (FCF) com **indicadores clássicos de análise de investimento** (VPL, TIR e Payback) para avaliar três cenários operacionais ao longo de **5 anos**.

## 📊 Cenários Analisados

A análise foi estruturada em três cenários distintos para refletir diferentes perspectivas sobre os custos e a remuneração do investidor.

### Cenário 1: Modelagem Base (sem Reajuste e sem Pró-Labore)

- **Descrição:** Este cenário replica a visão comercial do franqueador, que assume custos operacionais fixos, sem reajustes anuais.
- **Resultado:** Payback de **35 meses**.

### Cenário 2: Modelagem com Reajuste e sem Pró-Labore

- **Descrição:** Considera um reajuste anual de **6%** nos custos fixos (aluguel, manutenção, etc.), baseado em dados de mercado de outros franqueados. Este cenário ainda não inclui o pró-labore.
- **Resultado:** Payback de **40 meses**.

### Cenário 3: Modelagem com Reajuste e com Pró-Labore

- **Descrição:** O cenário mais completo, que além do reajuste de 6% nos custos, inclui um pró-labore para o investidor (que atuará como gerente), refletindo o custo de oportunidade do seu tempo.
- **Resultado:** O fluxo de caixa operacional não é suficiente para cobrir o investimento inicial em 5 anos. O projeto só se torna positivo com a venda do ativo no final.

## 📈 Principais Indicadores Financeiros

A tabela abaixo resume os principais indicadores de performance para cada cenário, utilizando uma Taxa Mínima de Atratividade (TMA) de **9,95% a.a.**

| Indicador                       | Cenário 1 (Base) | Cenário 2 | Cenário 3 (Completo) | Decisão (Cenário 3) |
| :------------------------------ | :--------------- | :--------------- | :------------------- | :------------------ |
| **VPL (Valor Presente Líquido)** | R$ 286.460       | R$ 160.630       | **-R$ 49.945**       | ❌ **Rejeitar**     |
| **TIR (Taxa Interna de Retorno)**| 35,4% a.a.       | 25,6% a.a.       | **5,1% a.a.**        | ❌ **Rejeitar**     |
| **Payback (Anos)**               | 2,9 anos         | 3,3 anos         | **> 5 anos**         | ❌ **Rejeitar**     |

## 🚀 Conclusão da Análise

Com base no **Cenário 3**, que apresenta a visão mais realista e completa do investimento, **o projeto não é financeiramente recomendável**.

Apesar de a TIR de 5,1% a.a. ser superior a um investimento livre de risco de 4% a.a., a margem de retorno é extremamente baixa para compensar os riscos operacionais inerentes ao negócio (variação de clientes, concorrência, custos imprevistos).

Além disso, o **VPL negativo** de **-R$ 49.945** indica que o retorno do projeto não é suficiente para cobrir o custo de oportunidade do capital (TMA de 9,95% a.a.), resultando em destruição de valor para o investidor.

**Recomendação Final:** Rejeitar o investimento na franquia PizzaX e optar por alocar o capital em um investimento alternativo que ofereça um retorno ajustado ao risco mais favorável.

## 📁 Estrutura do Projeto

```text
analise_financeira_de_investimento_excel/
│
├── reports/                          # Relatórios
│   ├── analise_investimento_v1.xlsx
│   ├── 01_analise_investimento_premissas.pdf 
│   ├── 02_analise_investimento_modelagem_base_sem_reajuste_e_sem_pro_labore.pdf
│   ├── 03_analise_investimento_modelagem_sem_pro_labore.pdf 
│   ├── 04_analise_investimento_modelagem_com_pro_labore.pdf                   
│   └── 05_analise_investimento_respostas_as_questoes.pdf
│
├── docs/                            # Documentação, Guias
│   └── 00_indicadores_financeiros_conceitos.pdf
│
└── README.md
```
