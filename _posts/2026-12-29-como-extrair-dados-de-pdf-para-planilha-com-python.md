---
title: "Como extrair dados de PDF para planilha com Python"
description: "Um script curto em Python que lê dezenas de PDFs e joga o texto de cada um numa linha de planilha, sem digitar nada na mão."
categories: [Documentos e processos]
tags: [python, pdf, documentos, automação]
---

Nota fiscal, contrato, comprovante, relatório de fornecedor: tudo chega em PDF. E aí alguém da equipe abre arquivo por arquivo e digita os dados numa planilha para conseguir conferir, somar ou arquivar. É o trabalho manual mais clássico que existe: a informação já chegou pronta, mas precisa ser redigitada para virar dado utilizável.

Com um script curto em Python, você aponta para a pasta dos PDFs e ele devolve uma planilha com uma linha por documento, pronta para filtrar, conferir e arquivar.

## O código

Você só precisa do Python e de duas bibliotecas (instale com `pip install pdfplumber pandas openpyxl`). Salve o script como `extrair_pdfs.py` na pasta dos documentos e rode:

```python
from pathlib import Path
import pandas as pd
import pdfplumber

linhas = []
for arquivo in sorted(Path(".").glob("*.pdf")):
    with pdfplumber.open(arquivo) as pdf:
        texto = "\n".join((pagina.extract_text() or "") for pagina in pdf.pages)
    linhas.append({
        "arquivo": arquivo.name,
        "paginas": len(pdf.pages),
        "texto": texto,
    })

pd.DataFrame(linhas).to_excel("documentos.xlsx", index=False)
print(f"{len(linhas)} PDFs extraídos para documentos.xlsx")
```

O que ele faz, em português claro:

1. Lista todos os PDFs da pasta.
2. Abre cada um e extrai o texto de todas as páginas.
3. Salva uma planilha com nome do arquivo, número de páginas e o texto completo, uma linha por documento.

A partir daí, conferir vira busca na planilha, não abertura de arquivo por arquivo. E se os seus PDFs seguem um padrão, como notas fiscais com número e valor sempre no mesmo lugar, dá para ir além e extrair cada campo direto para a sua coluna.

## Antes e depois

- **Antes:** abrir 80 PDFs, ler, digitar, conferir. Uma tarde inteira, com erro de digitação no meio.
- **Depois:** rodar um comando e receber a planilha pronta em segundos, igual toda vez.

Um cuidado: PDF que é foto ou documento escaneado não tem texto para extrair, ele é uma imagem. Nesse caso a solução é OCR, reconhecimento óptico de caracteres, que também dá para automatizar, só muda a ferramenta.

## E se na sua empresa for maior que isso?

Extrair o texto é o primeiro passo. Se o fluxo completo é receber o PDF por email, extrair os campos, lançar no sistema e arquivar o documento na pasta certa, aí já é um processo inteiro pedindo automação. É exatamente esse tipo de operação que a W2Corp monta para você, integrada às ferramentas que sua empresa já usa.
