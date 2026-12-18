# Dia 2 — Arquitetura: sistema binário

## O que eu entendi
O computador trabalha com dois estados: desligado e ligado.
Por isso ele conta usando só **0 e 1**.

Cada casinha vale o dobro da anterior:

| 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |
|---:|---:|---:|---:|---:|---:|---:|---:|

## O truque das casinhas
Da maior casinha para a menor, pergunto: "cabe?"
- Se cabe, escrevo **1** e subtraio.
- Se não cabe, escrevo **0**.

Exemplo: 13 = 8 + 4 + 1, então **13 em binário é 1101**.

## Minha prática
Versão leve de hoje:
- 9 em binário: **1001** (8 + 1)
- 25 em binário: **11001** (16 + 8 + 1)
- 1010 em decimal: **10** (8 + 2)

Feitas na mesma noite, porque gostei do método:
- 5 em binário: **101** (4 + 1)
- 42 em binário: **101010** (32 + 8 + 2)
- 100 em binário: **1100100** (64 + 32 + 4)
- 111 em decimal: **7** (4 + 2 + 1)
- 11111 em decimal: **31** (16 + 8 + 4 + 2 + 1)
- 100000 em decimal: **32**

## Com minhas palavras
Por que o computador usa só 0 e 1?

> O computador é uma máquina de eletrônica: ele entende energia, o desligado representado pelo 0 e o ligado representado pelo 1. Nós humanos contamos de 0 a 9, mas a máquina só tem esses dois estados. Então todas as informações e arquivos são convertidos para zeros e uns, que é o que o processador entende, e depois convertidos de volta em informações que o ser humano entende.

## Ligação com o Dia 1
- 1 bit = um 0 ou um 1.
- 8 bits = 1 byte.
- Texto, foto e programa viram sequências de bits guardadas na memória.
