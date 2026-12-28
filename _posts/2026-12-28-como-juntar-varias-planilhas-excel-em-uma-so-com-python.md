---
title: "Como juntar várias planilhas Excel em uma só com Python"
description: "Um script curto em Python que junta dezenas de planilhas Excel em um arquivo único, sem copiar e colar linha por linha."
categories: [Dados e relatórios]
tags: [python, excel, planilhas, automação]
---

Toda empresa tem essa cena: um vendedor manda a planilha dele, outro manda a dele, cada filial tem a sua. No fim do mês, alguém abre arquivo por arquivo, copia as linhas e cola numa planilha "geral". São horas de trabalho repetitivo, e basta colar uma linha no lugar errado para o relatório inteiro ficar torto.

A boa notícia: juntar planilhas é exatamente o tipo de tarefa que o computador faz melhor que a gente. Com um script curto em Python, você aponta para a pasta onde estão os arquivos e ele devolve uma planilha única, com todas as linhas empilhadas.

## O código

Você só precisa do Python e da biblioteca `pandas` (instale com `pip install pandas openpyxl`). Depois, salve o script abaixo como `juntar_planilhas.py` na mesma pasta das suas planilhas e rode:

```python
from pathlib import Path
import pandas as pd

pasta = Path(".")  # pasta onde estão as planilhas
arquivos = sorted(pasta.glob("*.xlsx"))

tabelas = []
for arquivo in arquivos:
    tabela = pd.read_excel(arquivo)
    tabela["origem"] = arquivo.name  # guarda de qual arquivo veio cada linha
    tabelas.append(tabela)

geral = pd.concat(tabelas, ignore_index=True)
geral.to_excel("planilha_geral.xlsx", index=False)

print(f"{len(arquivos)} planilhas juntadas, {len(geral)} linhas no total.")
```

O que ele faz, em português claro:

1. Lista todos os arquivos `.xlsx` da pasta.
2. Lê cada planilha e marca cada linha com o nome do arquivo de origem, para você sempre saber de onde veio cada dado.
3. Empilha tudo numa tabela só e salva como `planilha_geral.xlsx`.

## Antes e depois

- **Antes:** abrir 50 arquivos, copiar, colar, conferir. Facilmente uma tarde inteira, todo mês.
- **Depois:** rodar um comando e esperar alguns segundos. O relatório sai igual toda vez, sem erro de copiar e colar.

Um cuidado: as planilhas precisam ter as mesmas colunas, com os mesmos nomes. Se cada filial inventa um cabeçalho diferente, o script até junta, mas o resultado vira bagunça. Padronizar o modelo da planilha é metade da automação.

## E se na sua empresa for maior que isso?

Esse script resolve a pasta de planilhas. Mas se os dados vêm de um sistema, de um formulário, de um PDF e de três planilhas ao mesmo tempo, aí já é um fluxo inteiro pedindo automação. É exatamente esse tipo de operação que a W2Corp monta para você, integrada às ferramentas que sua empresa já usa.
