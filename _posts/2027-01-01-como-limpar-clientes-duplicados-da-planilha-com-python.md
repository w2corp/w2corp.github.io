---
title: "Como limpar clientes duplicados da planilha com Python"
description: "Um script curto em Python que remove cadastros duplicados da base de clientes usando email ou CPF como chave, sem apagar ninguém por engano."
categories: [Dados e relatórios]
tags: [python, planilhas, cadastro, automação]
---

Cliente cadastrado duas vezes, três vezes, com o email escrito de um jeito em cada linha. A base cresce, a campanha vai duplicada, o relatório conta a mesma pessoa como três, e ninguém confia mais no número final. Limpar isso na mão, linha por linha, é o tipo de tarefa que consome uma tarde e ainda deixa duplicado escondido.

Com um script curto em Python, você limpa a base inteira em segundos, usando uma chave que identifica a pessoa: email, CPF ou código do cliente.

## O código

Você só precisa do Python e do pandas (`pip install pandas openpyxl`):

```python
import pandas as pd

df = pd.read_excel("clientes.xlsx")
antes = len(df)

# Padroniza a chave antes de comparar: minúsculas e sem espaços
df["email"] = df["email"].astype(str).str.strip().str.lower()

# Mantém a primeira ocorrência de cada email
df = df.drop_duplicates(subset="email", keep="first")

df.to_excel("clientes_limpos.xlsx", index=False)
print(f"{antes} -> {len(df)} linhas. {antes - len(df)} duplicados removidos.")
```

O que ele faz, em português claro:

1. Lê a planilha de clientes.
2. Padroniza o email, porque `Joao@Empresa.com` e `joao@empresa.com ` com espaço no fim são a mesma pessoa, mas o computador acha que são dois.
3. Remove as repetições mantendo o primeiro cadastro de cada um.
4. Salva numa planilha nova, sem tocar na original. Se algo sair errado, a base antiga continua intacta.

O mesmo raciocínio vale para CPF, CNPJ ou código interno: troque `"email"` pela coluna-chave da sua base. E se o problema for telefone escrito de dez jeitos diferentes, dá para padronizar tirando parênteses, traços e espaços antes de comparar.

## Antes e depois

- **Antes:** base inchada, campanha duplicada, relatório inflado e uma tarde conferindo linha por linha.
- **Depois:** um comando, base limpa, e o script avisa exatamente quantos duplicados saíram.

## E se na sua empresa for maior que isso?

Limpar a base uma vez resolve hoje. Se o cadastro entra por vários canais, site, planilha do vendedor, sistema antigo, e a duplicação volta todo mês, aí o processo de entrada pede automação: validar na origem, unificar cadastros e manter a base limpa sozinha. É exatamente esse tipo de operação que a W2Corp monta para você.
