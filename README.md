# Junia Bass — link único

Página de link na bio da Junia Bass (cantora, Goiânia), publicada com GitHub Pages.
Música de trabalho: **Morena do App**.

## Como atualizar a agenda

Edite o arquivo `agenda.json` e adicione um item por show:

```json
[
  { "data": "2026-12-20", "cidade": "Goiânia (GO)", "casa": "Nome da casa" },
  { "data": "2026-12-27", "cidade": "Aparecida de Goiânia (GO)", "casa": "Outra casa" }
]
```

A data vai no formato `AAAA-MM-DD`. Se a lista estiver vazia (`[]`), a página
mostra "Agenda em atualização". Depois de editar, faça commit e push — o GitHub
Pages atualiza sozinho em poucos minutos.

## Trocar os placeholders pelos dados reais

No `index.html`, cada botão ainda sem destino está com `href="#"` e um aviso
"a definir". Para ativar:

- **WhatsApp de contratação:** troque o `href` por `https://wa.me/55DDDNUMERO`
  (55 + DDD + número, só dígitos).
- **E-mail profissional:** troque por `mailto:contato@seudominio.com.br`.
- **Instagram, TikTok, YouTube e streaming:** cole a URL completa de cada perfil.
- Apague o `<span class="todo">...</span>` do botão depois de ativar.

## Vincular um domínio próprio depois

1. Compre/registre o domínio (ex.: `juniabass.com.br`).
2. No repositório: **Settings → Pages → Custom domain**, informe o domínio e salve
   (isso cria um arquivo `CNAME` no repo).
3. No provedor do domínio, crie os registros DNS que o GitHub indicar
   (registros `A` para o domínio raiz e `CNAME` para `www` apontando para
   `kaiqueroque.github.io`).
4. Aguarde a propagação e marque **Enforce HTTPS** em Settings → Pages.

## Publicação

GitHub Pages a partir da branch `main`, pasta raiz (`/`).
URL padrão: https://kaiqueroque.github.io/junia-bass-link/
