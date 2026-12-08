# Diretório Conhecimentos Gerais

Biblioteca de anotações de pontos importantes e lembretes sobre assuntos de conhecimentos gerais, de diferentes nichos.


## Seções

- **Resumos de Programas** 📺: fichas de matérias de programas informativos, organizadas por editoria e tema. Os arquivos ficam na pasta `_resumos`.

## Como o site é publicado

O site fica no Cloudflare Workers, ligado a este repositório. Toda mudança salva na branch `main` faz o Cloudflare montar e publicar o site sozinho em poucos minutos (configuração no arquivo `wrangler.jsonc`).

## Como adicionar uma ficha nova

Cada ficha é um arquivo de texto na pasta `_resumos`. O jeito mais fácil é copiar uma ficha que já existe:

1. Abra a pasta `_resumos`, clique numa ficha e copie todo o texto.
2. Volte para a pasta `_resumos`, clique em **Add file › Create new file**.
3. Dê um nome no formato `ano-mes-dia-assunto-curto.md` (ex.: `2026-12-08-nome-do-caso.md`), sem acentos nem espaços.
4. Cole o texto e troque as informações. A parte entre as linhas `---` no topo são os dados da ficha (título, data, programa, editoria, temas...). O resto é o texto da ficha, no mesmo formato do Notion.
5. Clique em **Commit changes**.

## Como criar uma seção nova

1. No arquivo `_data/secoes.yml`, copie o bloco da seção que já existe e troque nome, ícone e descrição.
2. Em `_config.yml`, acrescente a coleção nova em `collections`.
3. Crie a pasta da coleção (ex.: `_curiosidades`) e a página da seção (copie a pasta `resumos-de-programas`).

Se preferir, peça ao Claude no projeto: ele faz esses passos e abre um pedido de mudança para você aprovar.

## Como o site funciona

É um site estático simples, montado com Jekyll pelo Cloudflare, sem nada para instalar. Os arquivos principais:

- `index.html`: página inicial com as seções.
- `resumos-de-programas/index.html`: lista de fichas com busca e filtro por editoria.
- `_layouts/`: o modelo visual das páginas.
- `assets/estilo.css`: cores e aparência.
