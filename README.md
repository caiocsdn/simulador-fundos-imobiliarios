# Renda em Cotas: simulador de fundos imobiliários

Planilha em Excel com cara de aplicativo. A pessoa informa quanto quer investir, por quanto tempo e a que taxa, e vê o patrimônio que pode acumular, os dividendos mensais e como dividir o aporte entre seis tipos de fundo imobiliário.

**[Baixar a planilha](simulador-fundos-imobiliarios.xlsx)**: altere só as células amarelas. As cinzas são calculadas.

> Projeto educativo. O salário, as taxas e os percentuais são exemplos, não recomendação de investimento.

## A ferramenta em uso

A mesma simulação (R$ 500 por mês, 10 anos, 0,9% ao mês) em dois perfis. Só muda a divisão do aporte.

**Conservador**

![Simulação com o perfil Conservador](prints/perfil-conservador.png)

**Agressivo**

![Simulação com o perfil Agressivo](prints/perfil-agressivo.png)

Também há um print do [perfil Moderado](prints/perfil-moderado.png).

## Perguntas que ela responde

Todas as respostas ficam na aba `Simulador`, bloco **2. Sua simulação**.

| Pergunta | Célula | Tipo | No exemplo |
|---|---|---|---|
| Quanto investir por mês? | `C14` | você preenche | R$ 500,00 |
| Por quantos anos? | `C15` | você preenche | 10 |
| Qual a taxa de rendimento mensal? | `C16` | você preenche | 0,90% |
| Quanto de patrimônio vai acumular? | `C17` | calculado | R$ 107.249,33 |
| Quanto vai receber de dividendos por mês? | `C18` | calculado | R$ 750,75 |

A coluna D repete a simulação com a sugestão de 30% do salário. O bloco 3 projeta 2, 5, 10, 20 e 30 anos, e o bloco 4 divide o aporte conforme o perfil.

## Como funciona por dentro

### `VF`: patrimônio acumulado

```excel
=VF(taxa_mensal;qtd_anos*12;-aporte)
```

`VF` (valor futuro) soma os aportes mensais com juros compostos. Os anos são multiplicados por 12 porque a taxa é mensal. O aporte entra negativo porque é dinheiro que sai do bolso, e assim o resultado fica positivo.

Os dividendos partem do patrimônio:

```excel
=patrimonio*rendimento_carteira
```

Nos cenários, só o prazo muda de linha para linha. A coluna fica travada (`$F7`) e os nomes já funcionam como referências absolutas, então a fórmula pode ser arrastada:

```excel
=VF(taxa_mensal;$F7*12;-aporte)
```

### `PROCV`: percentual de cada fundo

O `PROCV` procura um único valor, mas o percentual depende de dois: perfil e tipo de fundo. Por isso, a aba `Apoio` junta os dois em uma chave, como `Moderado-Papel`, e o simulador monta a mesma chave para buscar:

```excel
=PROCV(perfil&"-"&$K8;tabela_perfis;4;FALSO)
```

O `4` é a coluna do percentual, e `FALSO` exige correspondência exata.

![Aba de apoio](prints/aba-apoio.png)

## Intervalos nomeados

| Nome | Local | O que guarda |
|---|---|---|
| `salario` | `Simulador!C6` | Salário mensal |
| `rendimento_carteira` | `Simulador!C7` | Dividendos mensais da carteira, em % |
| `percentual_sugerido` | `Simulador!C8` | Parte do salário para investir |
| `sugestao_aporte` | `Simulador!C9` | Aporte sugerido |
| `aporte` | `Simulador!C14` | Aporte mensal informado |
| `qtd_anos` | `Simulador!C15` | Prazo em anos |
| `taxa_mensal` | `Simulador!C16` | Taxa de rendimento mensal |
| `patrimonio` | `Simulador!C17` | Patrimônio com o aporte informado |
| `patrimonio_sugestao` | `Simulador!D17` | Patrimônio com o aporte sugerido |
| `perfil` | `Simulador!L6` | Perfil escolhido na lista |
| `tabela_perfis` | `Apoio!A5:D22` | Chave, perfil, tipo de fundo e percentual |
| `lista_perfis` | `Apoio!F5:F7` | Opções da lista de perfis |
| `projecao_anos` | `Apoio!J5:J35` | Anos da projeção, de 0 a 30 |
| `projecao_patrimonio` | `Apoio!K5:K35` | Patrimônio ano a ano |
| `projecao_investido` | `Apoio!L5:L35` | Total investido ano a ano |

## Percentuais de cada perfil

| Tipo de fundo | Conservador | Moderado | Agressivo |
|---|---:|---:|---:|
| Papel | 40% | 30% | 20% |
| Tijolo | 35% | 35% | 25% |
| Híbridos | 10% | 10% | 10% |
| FOFs | 15% | 10% | 10% |
| Desenvolvimento | 0% | 10% | 25% |
| Hotelaria | 0% | 5% | 10% |
| **Total** | **100%** | **100%** | **100%** |

**De onde vieram:** são exemplos definidos para este projeto, sem fonte de mercado. O critério foi aumentar o peso de desenvolvimento e hotelaria, tratados aqui como os de maior risco, conforme o perfil fica mais agressivo. Dá para trocar os valores na aba `Apoio`. Se um perfil deixar de somar 100%, a planilha avisa.

## O que mudou em relação à ferramenta do Expert

- **Segunda simulação:** compara o aporte informado com a sugestão baseada no salário.
- **Sugestão ajustável:** os 30% ficam em uma célula própria, não dentro da fórmula.
- **Projeção ano a ano:** gráfico de patrimônio e total investido em 30 anos, com tabela de apoio.
- **Gráfico de pizza:** muda junto com o perfil.
- **Conferência de 100%:** aviso no simulador e na aba de apoio.
- **Entradas validadas:** valores fora do limite são recusados com uma mensagem.
- **Células protegidas:** só as amarelas podem ser editadas. A proteção não tem senha: use *Revisão > Desproteger Planilha* para explorar.
- **Mais intervalos nomeados:** inclusive na tabela do `PROCV` e na lista de perfis.
- **Percentuais e visual próprios.**

## Testes no Excel

- Nenhum erro nas 123 fórmulas.
- Com os dados da planilha do Expert (R$ 200, 5 anos, 1,079% ao mês e rendimento de 0,6%), o resultado foi o mesmo: patrimônio de R$ 16.755,38 e dividendos de R$ 100,53. Os cinco cenários também bateram.
- Os três perfis somam 100%, e trocar o perfil muda a divisão.
- Taxa e salário zerados não geram erro.

## Limites

Os valores são nominais: não consideram inflação, impostos, taxas nem variação do preço das cotas. A taxa é tratada como constante em todo o período.
