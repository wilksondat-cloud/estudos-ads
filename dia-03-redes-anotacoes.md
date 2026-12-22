# Dia 3 — Redes: LAN, MAN, WAN, internet, intranet e extranet

Estudo de 21/12/2026, feito no papel e explicado em áudio.

## Tamanhos de rede
- **LAN**: rede interna de um lugar só (casa, loja, empresa), até alguns km. Quintal.
- **MAN**: alcança uma cidade / vários prédios perto. Cidade.
- **WAN**: grandes estruturas interligando cidades, regiões e países. Estrada entre cidades. A internet é a maior WAN.

Observação: o limite de 255 máquinas que eu lembrava é da faixa de endereços comum de uma rede doméstica (/24 = 254 endereços úteis), não é limite da LAN em si. LAN grande de empresa pode ter milhares de máquinas, divididas em sub-redes.

## Rede da minha casa
`[provedor] → [modem/ONU] → [roteador Wi-Fi] → celular / PC / TV`

O roteador é a porteira: do provedor até ele é WAN; do roteador para dentro é minha LAN. É o roteador que entrega os endereços IP internos pros aparelhos (DHCP).

## Internet, intranet, extranet
- **Internet**: conexão de várias redes particulares interconectadas, aberta ao público.
- **Intranet**: rede particular fechada, só quem é de dentro (funcionário, aluno na rede interna).
- **Extranet**: pedaço dessa rede particular aberto pra quem está fora, com cadastro/login. O sistema da UniCV que acesso de casa é esse caso: uso a internet pra chegar, mas entro numa área particular com meu cadastro.

Cadastro/login é a chave da extranet; MAC pode ser uma trava a mais que a empresa coloca, mas não é a definição.

## Diagnóstico: caiu a internet, luzes normais
Se a ONU está sincronizada com a OLT (luz PON firme), o caminho físico até o provedor está de pé. Aí o problema costuma estar depois: PPPoE não autenticou, MikroTik do provedor derrubou a sessão, ou caiu o link que atende o provedor. Luz de internet vermelha no roteador geralmente indica PPPoE sem sincronizar. E se o Wi-Fi some mas o cabo funciona, aí sim o problema é dentro de casa, na LAN.
