---
title: "Handshake TCP: três pacotes antes de qualquer dado"
date: 2026-11-29 18:00:00 -0300
categoria: Conceitos
resumo: SYN, SYN-ACK e ACK. Os três passos que abrem uma conexão.
capa: { texto: SYN, cor: menta }
---

O TCP é o protocolo que garante que os dados cheguem completos e em ordem. Antes de enviar qualquer coisa, os dois lados combinam a conexão em três passos:

1. **SYN:** o cliente pede para abrir a conexão e informa seu número de sequência inicial.
2. **SYN-ACK:** o servidor aceita, confirma o número recebido e envia o seu próprio.
3. **ACK:** o cliente confirma. A partir daqui, os dados podem passar.

No Wireshark, o filtro `tcp.flags.syn == 1` mostra os dois primeiros passos de cada conexão.

Entender o handshake ajuda a ler ataques que abusam dele, como o *SYN flood*, que dispara milhares de pedidos de conexão sem nunca completar o terceiro passo.
