# Dia 5 — Lógica digital: portas e tabela verdade

Tabela verdade = lista de todas as combinações possíveis de entrada, com a saída de cada uma.

Método: linhas sempre 0/0, 0/1, 1/0, 1/1 (B alterna 0,1,0,1; A fica 0,0 depois 1,1).
Pergunta falada por linha. Parêntese na coluna do meio, depois inverte essa coluna.

- AND (E): só sai 1 se os dois forem 1 → 0,0,0,1
- OR (OU): sai 1 se algum for 1, inclusivo → 0,1,1,1
- NOT (NÃO): 1 entrada só, inverte → 0→1, 1→0
- NAND, NOT (A AND B): inverte o AND → 1,1,1,0
- De bônus: XOR é o "só um" (1,1 dá 0); NOR é o NOT do OR → 1,0,0,0

Explicação com minhas palavras: AND só positivo quando os dois positivos;
OR positivo se algum positivo, só dá 0 com os dois negativos;
NOT de A AND B inverte os valores, dois positivos viram 0.
