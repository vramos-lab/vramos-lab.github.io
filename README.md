# vramos-lab.github.io

Código do site [vramos-lab.github.io](https://vramos-lab.github.io), sobre segurança digital e golpes. Feito com Jekyll e publicado pelo GitHub Pages.

## Estrutura

```
_posts/      artigos publicados
_drafts/     rascunhos (não aparecem no site)
_layouts/    modelos de página
_includes/   trechos reutilizados nos modelos
_data/       dados da seção "Estudando agora"
assets/      CSS e fontes
golpes/, laboratorio/, conceitos/, artigos/   páginas de listagem
sobre.md     página Sobre
```

## Novo artigo

Crie um arquivo em `_posts/` com o nome `AAAA-MM-DD-titulo.md`:

```yaml
---
title: Título do artigo
categoria: Conceitos
resumo: Uma frase de apresentação.
capa: { texto: DNS, cor: azul }
---
```

Depois do cabeçalho, escreva o texto em Markdown.

| Campo | Obrigatório | Valores |
|---|---|---|
| `title` | sim | título do artigo |
| `categoria` | sim | `Golpes`, `Laboratório` ou `Conceitos` |
| `resumo` | não | frase exibida abaixo do título |
| `capa` | não | `texto`: palavra curta; `cor`: `coral`, `azul`, `amarelo`, `lilas`, `menta` ou `tinta` |
| `destaque` | não | `true` para fixar o artigo no destaque da página inicial |
| `relacionados` | não | lista com o nome de outros artigos, sem a data e sem `.md` |
| `margem` | não | lista de notas exibidas ao lado do texto |
| `fontes` | não | lista de referências |
| `ambiente` | não | ambiente usado no laboratório |

Sem `destaque`, a página inicial destaca o artigo mais recente.

### Mensagem de golpe

Artigos sobre golpes podem exibir a mensagem analisada, com os trechos suspeitos marcados:

```yaml
mensagem_origem: Mensagem de texto
mensagem: 'Texto com os trechos suspeitos entre <mark> e </mark>.'
sinais:
  - nome: O remetente
    texto: pode ser falsificado.
```

## Rodar localmente

No Debian:

```bash
sudo apt install jekyll ruby-jekyll-feed ruby-jekyll-seo-tag ruby-jekyll-sitemap
JEKYLL_NO_BUNDLER_REQUIRE=true jekyll serve --drafts
```

O site fica disponível em http://localhost:4000. A opção `--drafts` inclui os rascunhos.

## Publicação

Cada push na branch `main` publica o site automaticamente.

## Fontes tipográficas

Bricolage Grotesque e Instrument Sans, sob a SIL Open Font License 1.1. As licenças estão em `assets/fonts/LICENCAS.txt`.
