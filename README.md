# vramos-lab.github.io

Site pessoal de Vinícius Ramos sobre segurança digital e golpes, publicado com Jekyll no GitHub Pages.

## Como o conteúdo está organizado

Tudo é **artigo**, em `_posts/`. Cada artigo tem um tema:

| Tema | Página |
|---|---|
| Golpes | `/golpes/` |
| Laboratório | `/laboratorio/` |
| Conceitos | `/conceitos/` |

Rascunhos ficam em `_drafts/` e não aparecem no site. A página Sobre é `sobre.md`, e o "Estudando agora" da página inicial vem de `_data/agora.yml`.

O visual fica em `assets/css/site.css`. As fontes (Bricolage Grotesque e Instrument Sans) estão em `assets/fonts/`, então o site não faz nenhuma requisição ao Google.

## Publicar um artigo

Crie um arquivo em `_posts/` com o nome `AAAA-MM-DD-titulo-curto.md`:

```markdown
---
title: Título do artigo
categoria: Conceitos            # Golpes, Laboratório ou Conceitos
resumo: Uma frase que aparece abaixo do título e no destaque.
capa: { texto: DNS, cor: azul } # palavra curta; cor: coral, azul, amarelo, lilas, menta ou tinta
relacionados: [handshake-tcp]   # opcional: nome do arquivo sem a data e sem .md
margem:                         # opcional: notas ao lado do texto
  - Uma observação curta.
fontes:                         # opcional
  - Autor, *Título*, capítulo.
---

Texto em Markdown. Use `## Subtítulo` para as seções.
```

O artigo mais recente aparece em destaque na página inicial. Para fixar outro, coloque `destaque: true` nele (e tire dos demais).

### Artigos de golpe

Artigos de golpe podem ter o raio-x da mensagem, que aparece no topo do texto e no destaque da página inicial:

```markdown
mensagem_origem: Mensagem de texto de BANCO-ALERTA
mensagem: 'Texto da mensagem com os trechos suspeitos entre <mark>marcas</mark>.'
sinais:
  - nome: O remetente
    texto: pode ser falsificado.
```

Nunca use nome de banco real, dados de clientes ou detalhes de casos atendidos. Escreva endereços maliciosos com `[.]` no lugar do ponto.

## Ver o site no seu computador antes de publicar

No Debian 13:

```bash
sudo apt install jekyll ruby-jekyll-feed ruby-jekyll-seo-tag ruby-jekyll-sitemap
JEKYLL_NO_BUNDLER_REQUIRE=true jekyll serve --drafts
```

Abra http://localhost:4000. O `--drafts` mostra também os rascunhos.

## Publicar

Todo `git push` na branch `main` atualiza o site em cerca de um minuto.
