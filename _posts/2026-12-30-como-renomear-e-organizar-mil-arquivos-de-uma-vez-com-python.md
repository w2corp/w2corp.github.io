---
title: "Como renomear e organizar mil arquivos de uma vez com Python"
description: "Um script curto em Python que renomeia arquivos em lote com padrão e separa tudo em pastas por tipo, com modo simulação para conferir antes de mover."
categories: [Operações]
tags: [python, arquivos, organização, automação]
---

Toda empresa tem aquela pasta: `documento_final_v3_AGORA_VAI.pdf`, `IMG_4832.jpg`, `planilha (2) (1).xlsx`, mil arquivos com nome que não diz nada. Achar qualquer coisa vira arqueologia, e renomear um por um é trabalho para uma tarde inteira que ninguém quer fazer.

Com um script curto em Python, você renomeia tudo em lote seguindo um padrão e ainda separa os arquivos em pastas por tipo. E o melhor: primeiro ele só mostra o que faria, sem tocar em nada.

## O código

Só Python, sem instalar nada. Salve como `organizar.py` na pasta bagunçada e rode:

```python
from pathlib import Path
import shutil

PASTA = Path(".")
SIMULAR = True  # True = só mostra o plano; False = executa de verdade

TIPOS = {
    ".pdf": "documentos",
    ".xlsx": "planilhas", ".csv": "planilhas",
    ".jpg": "imagens", ".png": "imagens",
    ".docx": "documentos",
}

for arquivo in sorted(PASTA.iterdir()):
    if not arquivo.is_file() or arquivo.name == "organizar.py":
        continue
    destino = PASTA / TIPOS.get(arquivo.suffix.lower(), "outros")
    print(f"{arquivo.name} -> {destino.name}/")
    if not SIMULAR:
        destino.mkdir(exist_ok=True)
        shutil.move(str(arquivo), destino / arquivo.name)
```

O que ele faz, em português claro:

1. Olha todos os arquivos da pasta.
2. Decide a pasta de cada um pelo tipo: PDF e Word vão para `documentos`, planilhas para `planilhas`, imagens para `imagens`, o resto para `outros`.
3. Com `SIMULAR = True`, ele só imprime o plano. Você confere, e quando estiver certo, muda para `False` e roda de novo para mover de verdade.

Esse modo simulação é o segredo de qualquer automação que mexe em arquivo: nunca mover nada sem mostrar antes. E se a bagunça também é de nome, dá para acrescentar um padrão, por exemplo prefixar cada arquivo com a data de modificação, `2026-12-30_nota-fiscal.pdf`, e a pasta passa a se ordenar sozinha.

## Antes e depois

- **Antes:** mil arquivos misturados, achar um documento leva minutos de caça, renomear na mão leva horas.
- **Depois:** um comando, pastas por tipo, nomes padronizados, e a próxima pessoa acha tudo em segundos.

## E se na sua empresa for maior que isso?

Organizar a pasta é o sintoma. Se todo dia chegam arquivos novos por email ou sistema e alguém precisa baixar, renomear, arquivar na pasta do cliente certo e avisar a equipe, aí o processo inteiro pede automação, rodando sozinho sem ninguém abrir a pasta. É exatamente esse tipo de operação que a W2Corp monta para você.
