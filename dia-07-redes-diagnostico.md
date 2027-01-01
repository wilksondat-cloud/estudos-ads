# Dia 7 — Redes: diagnóstico na prática (01/01/2027)

Revisão das 3 perguntas que ficaram do dia 30/12. Acertei 3/3.

## 1. Wi-Fi sumiu, cabo navega
A internet chega na casa. O problema está dentro, na interface
sem fio (wireless) do roteador.
Ordem do teste: reiniciar o roteador → reset para descartar
configuração → se o Wi-Fi não voltar, interface pode ter queimado.

## 2. ONU sincronizada, nada navega
ONU com sincronismo firme enxergando a OLT = fibra não está cortada.
Caminho do diagnóstico:
1. Reiniciar o roteador e ver se volta a ficar online.
2. Na página WAN/Internet, verificar se o PPPoE pegou IP.
3. Sem IP: pode ser o servidor do provedor — ligar e confirmar.
4. Com IP e sem navegar: verificar MTU (mudar o número de
   pacotes às vezes faz voltar a sincronizar e navegar).
5. Verificar o DNS, testando ping em um IP externo.
   Ping no número responde e site pelo nome não abre = DNS,
   porque o DNS traduz nome para número.

## 3. LAN, intranet e extranet
- LAN: rede local da residência/empresa, conecta as máquinas
  de uma rede particular, não vai longe.
- Intranet: rede particular DENTRO da instituição.
- Extranet: área particular acessada de FORA, pela internet,
  com login e senha (ex.: sistema da UniCV acessado de casa).
- Regra: mudou o lugar de onde acessa, muda o nome.
