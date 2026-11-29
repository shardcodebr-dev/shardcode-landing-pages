# Shard Code · Landing pages

Landing pages de venda dos infoprodutos da Shard Code. Cada pasta é uma landing page independente, publicada como um projeto próprio na Vercel, num subdomínio de shardcode.com.br.

| Pasta | Produto | Endereço |
|---|---|---|
| `opcoes-do-zero-ao-avancado/` | Guia Opções do Zero ao Avançado | https://opcoes.shardcode.com.br |

## Publicar uma landing page na Vercel

1. Vercel → Add New → Project → importar este repositório.
2. **Root Directory:** a pasta da landing page (ex.: `opcoes-do-zero-ao-avancado`).
3. **Framework Preset:** Other. Build Command e Output Directory vazios (HTML estático).
4. Settings → Domains → adicionar o subdomínio (ex.: `opcoes.shardcode.com.br`) e criar no DNS o registro CNAME que a Vercel indicar.

## Editar preço e checkout

No fim de cada `index.html` há um bloco `CONFIG` com `checkoutUrl`, `price`, `oldPrice` e `installments`. Alterou, fez commit: a Vercel publica sozinha.
