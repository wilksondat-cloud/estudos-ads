# Dia 1 — Arquitetura de Computadores: Von Neumann

Estudos de ADS (UniCV) — recapitulação com vídeo + prática + explicação com as próprias palavras.
Data: 17/12/2026

## A ideia central
O computador trabalha com programa guardado na memória. A CPU busca a instrução,
a Unidade de Controle organiza o serviço e a ULA (Unidade Lógica e Aritmética)
faz as contas e comparações.

Analogia da oficina:
- **CPU = o técnico** que executa o serviço.
- **RAM = a bancada**: onde ficam as peças do serviço em andamento. Rápida, mas temporária.
- **Disco (HD/SSD) = o almoxarifado**: onde tudo fica guardado, mesmo com o PC desligado.

## O que eu respondi (e acertei)
1. **Fechar um programa libera RAM, não disco.** Ao fechar, as informações em execução
   saem da memória RAM e o espaço fica livre para outro programa. O programa continua
   gravado no disco; só sai de lá se for desinstalado. Ao abrir de novo, ele é carregado
   do disco para a RAM outra vez.
2. **ULA faz a conta, Unidade de Controle organiza.** A ULA faz somas e cálculos;
   a Unidade de Controle organiza o que vai ser executado dentro do processador.
3. **PC lento com muita coisa aberta: geralmente RAM cheia.** Meu primeiro instinto
   estava certo. O gargalo de Von Neumann é outra coisa: é o limite da via (barramento)
   entre CPU e memória — muita informação para passar por uma via só.

## Ajustes finos que aprendi
- Largura do barramento se mede em **bits** (quantos bits passam de uma vez).
- **Hertz** é o relógio da CPU (quantos ciclos por segundo), não a largura da via.
- Confundir os dois é comum; agora ficou separado: bits = largura, hertz = ritmo.

## Próximo passo
Dia 2: sistemas de numeração — binário, octal e hexadecimal, convertendo números
na mão e conferindo na calculadora do Windows (modo Programador).
