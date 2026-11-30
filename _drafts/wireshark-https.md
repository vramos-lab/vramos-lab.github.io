---
title: O que o Wireshark mostra quando você abre um site com HTTPS
categoria: Laboratório
resumo: O conteúdo vai cifrado, mas o nome do site aparece logo no primeiro pacote.
capa: { texto: TLS, cor: azul }
ambiente: Feito no Debian 13, com Wireshark.
margem:
  - SNI significa Server Name Indication. Existe uma versão cifrada, o ECH, mas ela ainda é pouco adotada.
relacionados: [handshake-tcp]
fontes:
  - Kurose e Ross, *Redes de Computadores e a Internet*, capítulo 3, sobre a camada de transporte.
---

## Objetivo

Ver com os próprios olhos o que viaja pela rede quando digito um endereço no navegador, e descobrir o que o HTTPS protege e o que ele deixa à mostra.

## O que eu fiz

Abri o Wireshark na interface de rede, iniciei a captura e acessei um site qualquer. Depois filtrei só os pacotes que abrem conexão:

```
tcp.flags.syn == 1
# depois, para ver o início da conversa cifrada:
tls.handshake.type == 1
```

O primeiro filtro mostra o handshake: meu computador manda SYN, o servidor responde SYN-ACK e eu confirmo com ACK. Só então os dados começam a passar.

## O que me surpreendeu

No pacote *Client Hello* do TLS, o nome do site aparece em texto claro, no campo SNI. Quem está na mesma rede não lê o conteúdo, mas sabe para onde eu fui.

## O que deu errado

ESCREVA AQUI o erro real que você cometeu no laboratório. É a parte que mais ensina quem lê.

## O que isso muda para o cliente do banco

O cadeado no navegador prova que a conexão é cifrada, não que o site é legítimo. Um site falso de banco também pode exibir o cadeado.
