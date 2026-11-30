# vramos-lab.github.io

Site pessoal de Vinícius Ramos sobre segurança digital, golpes e fraude, publicado com Jekyll no GitHub Pages.

## Como o conteúdo está organizado

| Tipo | Pasta | Endereço no site |
|---|---|---|
| Notas (laboratórios, ensaios, diário) | `_posts/` | `/notas/ANO/nome/` |
| Rascunhos de notas | `_drafts/` | não são publicados |
| Espécimes (golpes dissecados) | `_especimes/` | `/especimes/nome/` |
| Fichas (um conceito por vez) | `_fichas/` | `/fichas/nome/` |
| Neste momento | `_data/agora.yml` | página inicial |
| Sobre | `sobre.md` | `/sobre/` |

O visual fica em `assets/css/site.css`. As fontes (Archivo e Spectral) estão em `assets/fonts/`, então o site não faz nenhuma requisição ao Google.

## Publicar uma nota

Crie um arquivo em `_posts/` com o nome `AAAA-MM-DD-titulo-curto.md`:

```markdown
---
title: Título da nota
resumo: Uma frase que aparece na lista e abaixo do título.
categoria: Laboratório        # ou Ensaio, Diário
ambiente: Feito no Debian 13. # opcional
tags: [redes, Linux]          # opcional
fichas: [handshake-tcp]       # opcional: nome do arquivo da ficha, sem .md
margem:                       # opcional: notas na lateral
  - Uma observação curta.
fontes:                       # opcional
  - Autor, *Título*, capítulo.
---

Texto em Markdown. Use `## Subtítulo` para as seções.
```

Para escrever com calma, deixe o arquivo em `_drafts/` (sem a data no nome). Quando estiver pronto, mova para `_posts/` com a data.

## Publicar um espécime

Crie `_especimes/NNN-nome.md`. O espécime de número mais alto aparece na página inicial.

```markdown
---
numero: 2
title: Nome do golpe
resumo: Uma frase.
canal: Mensagem de texto      # ou E-mail, WhatsApp, Ligação
hora: hoje, 14:02
mensagem: 'Texto da mensagem com os trechos suspeitos entre <mark>marcas</mark>.'
sinais:
  - nome: O remetente
    texto: Por que esse trecho denuncia o golpe.
---

Análise em Markdown.
```

Nunca use nome de banco real, dados de clientes ou detalhes de casos atendidos. Escreva endereços maliciosos com `[.]` no lugar do ponto.

## Publicar uma ficha

Crie `_fichas/nome.md` com `title` e `resumo` no cabeçalho e o texto abaixo.

## Ver o site no seu computador antes de publicar

No Debian 13:

```bash
sudo apt install jekyll ruby-jekyll-feed ruby-jekyll-seo-tag ruby-jekyll-sitemap
JEKYLL_NO_BUNDLER_REQUIRE=true jekyll serve --drafts
```

Abra http://localhost:4000. O `--drafts` mostra também os rascunhos.

## Publicar

Todo `git push` na branch `main` atualiza o site em poucos minutos.
