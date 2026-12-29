# Quais produtos merecem investigação pelos cancelamentos?

[**Ler a análise no navegador**](https://gaabdevai.github.io/cancelamentos-varejo-python/) · [Baixar projeto completo (.zip)](https://github.com/GaabDevAI/cancelamentos-varejo-python/archive/refs/heads/main.zip)

[Leia o notebook executado](Cancelamentos.ipynb) · [Consulte os indicadores por produto](produtos.csv)

**Dois documentos reuniram 57,48% das unidades canceladas. O suporte para bolos 22423 foi o item mais recorrente, com 180 documentos em 126 dias.** A prioridade depende da pergunta. Uma equipe pode auditar os grandes lançamentos e outra verificar os motivos de cancelamento do produto que reaparece ao longo do ano.

## A história em três gráficos

![Unidades canceladas por mês com os dois maiores documentos destacados](graficos/01-picos.png)

Há vendas do mesmo produto e quantidade minutos antes dos dois maiores cancelamentos. Verifique se houve expedição antes de dimensionar uma operação de retorno.

![Recorrência por produto, em faturas distintas](graficos/02-recorrencia.png)

O produto 23843 somou 80.995 unidades em uma fatura. O suporte para bolos 22423 reuniu 855 em 180 faturas distintas.

![Faturas com cancelamento por 100 faturas de venda do mesmo produto](graficos/03-exposicao.png)

O suporte registrou 9,05 documentos de cancelamento por 100 de venda. A mediana entre 189 itens com pelo menos 500 faturas de venda foi de 1,17. Sem vincular cada cancelamento à venda original, não podemos estimar a probabilidade de uma compra ser devolvida.

## Reproduzir

1. Instale Python 3.12. Na pasta do estudo, crie um ambiente com `python -m venv .venv`. No Windows, use `.venv\Scripts\python -m pip install -r requirements.txt`.
2. Abra `Cancelamentos.ipynb` no VS Code com a extensão Jupyter. Escolha o kernel da pasta `.venv` e clique em **Executar tudo**. Outra opção é instalar JupyterLab nesse mesmo ambiente.
3. O notebook baixa o [ZIP da UCI](https://archive.ics.uci.edu/static/public/352/online+retail.zip) na primeira execução. Para trabalhar sem rede, salve o original como `uci.zip` ao lado do notebook. O código verifica o conteúdo da planilha e recria os três PNGs e o CSV.

## Auditoria

A planilha tem 541.909 linhas e oito colunas. A limpeza elimina 5.268 repetições exatas e aplica regras explícitas de produto, preço e sinal, chegando a 531.172 linhas. Mantemos registros sem identificação de cliente. A análise de sensibilidade mostra que o produto líder se mantém quando as repetições são preservadas.

Em `produtos.csv`, cada linha representa um código de produto. `unidades`, `faturas_c` e `dias` medem unidades canceladas, documentos de cancelamento distintos e dias com cancelamento. `faturas_v` conta documentos de venda. `por_100` é a razão de documentos de cancelamento por 100 de venda, vazia se não há venda. A descrição é a última não nula observada nas linhas de cancelamento e fica vazia para produtos sem cancelamentos.

Dados reais de uma única empresa britânica, de 1º de dezembro de 2010 a 9 de dezembro de 2011. Estudo educacional com assistência de IA. Os dados não informam os motivos, o custo das devoluções ou qualquer resultado de melhoria.

Fonte original de D. Chen (2015), [Online Retail, UCI Machine Learning Repository](https://doi.org/10.24432/C5BW33), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Adaptações incluem limpeza, agregação e tradução dos rótulos.
