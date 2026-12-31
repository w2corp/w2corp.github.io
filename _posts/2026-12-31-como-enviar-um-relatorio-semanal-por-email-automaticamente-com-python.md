---
title: "Como enviar um relatório semanal por email automaticamente com Python"
description: "Um script curto em Python que resume a planilha da semana e manda o relatório por email, sem ninguém montar nem enviar na mão."
categories: [Dados e relatórios]
tags: [python, relatório, email, automação]
---

Toda segunda-feira alguém abre a planilha de vendas, soma a semana, monta um textinho com os números e manda por email para a equipe ou para o chefe. São quinze minutos que parecem pouco, até você multiplicar por cinquenta e duas semanas: são mais de doze horas por ano só copiando número de um lugar para outro, com o risco de somar errado justamente no dia da pressa.

Com um script curto em Python, o relatório se monta e se envia sozinho. Você só lê.

## O código

Você precisa do Python e do pandas (`pip install pandas openpyxl`). O envio usa a biblioteca de email que já vem no Python:

```python
import os
import smtplib
from email.message import EmailMessage
import pandas as pd

# 1. Resume a planilha da semana
df = pd.read_excel("vendas.xlsx")
corpo = (
    f"Relatório semanal de vendas\n\n"
    f"Pedidos: {len(df)}\n"
    f"Total vendido: R$ {df['valor'].sum():,.2f}\n"
    f"Ticket médio: R$ {df['valor'].mean():,.2f}\n"
)

# 2. Monta o email
msg = EmailMessage()
msg["Subject"] = "Relatório semanal de vendas"
msg["From"] = os.environ["EMAIL_REMETENTE"]
msg["To"] = "equipe@empresa.com"
msg.set_content(corpo)

# 3. Envia (senha vem de variável de ambiente, nunca do código)
with smtplib.SMTP_SSL("smtp.gmail.com", 465) as smtp:
    smtp.login(os.environ["EMAIL_REMETENTE"], os.environ["EMAIL_SENHA"])
    smtp.send_message(msg)

print("Relatório enviado.")
```

O que ele faz, em português claro:

1. Lê a planilha e calcula pedidos, total e ticket médio.
2. Monta o email com o resumo já formatado.
3. Envia usando as credenciais guardadas em variáveis de ambiente, nunca escritas no código. Senha em código é senha vazada esperando acontecer.

Agende esse script para rodar toda segunda às 8h, no Agendador de Tarefas do Windows ou no cron do Linux, e o relatório passa a chegar sozinho, igual toda semana, sem depender de ninguém lembrar.

## Antes e depois

- **Antes:** quinze minutos toda segunda, número copiado na mão, relatório atrasado quando a pessoa falta.
- **Depois:** o email chega às 8h em ponto, com os números calculados direto da planilha, sem erro de soma.

## E se na sua empresa for maior que isso?

O relatório semanal é só o começo. Se os dados vêm de vários sistemas, se o relatório precisa de gráfico, comparação com a semana anterior e envio para pessoas diferentes com recortes diferentes, aí já é um fluxo de dados inteiro pedindo automação. É exatamente esse tipo de operação que a W2Corp monta para você.
