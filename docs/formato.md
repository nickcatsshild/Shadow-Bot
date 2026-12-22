# Formato da loja

## catalog/index.json

| Campo | Descrição |
|---|---|
| `schemaVersion` | Versão do formato. Atualmente `1`. |
| `catalogVersion` | Versão do catálogo. Sobe a cada publicação. |
| `sources` | Origens de terceiros: `repository` e `commit` fixado. |
| `bots` | Lista de bots. |
| `skills` | Lista de habilidades. |
| `plugins` | Lista de plugins. |

## Item (bot, skill ou plugin)

```json
{
  "id": "nome-do-item",
  "name": "Nome exibido",
  "description": "Descrição curta",
  "slug": "nome-do-item",
  "versionId": "0.1.0",
  "icon": "icons/nome-do-item.svg",
  "iconSha256": "<sha256 do ícone>",
  "source": "shadowbot | <origem>",
  "license": "MIT | Apache-2.0 | proprietária",
  "verified": false,
  "path": "skills/nome-do-item"
}
```

Itens de terceiros também informam `upstreamSkill` e `commit` (commit fixado na origem).

## Pastas

- `bots/<slug>/`: `bot.json` (forma, cores e animação) e os arquivos de imagem ou animação.
- `skills/<slug>/`: `SKILL.md` (obrigatório) e arquivos de apoio.
- `plugins/<slug>/`: `plugin.json` (obrigatório) e `skills/`, se houver.

Cada pasta de terceiros traz `NOTICE.md` com origem e licença.

## Publicar

1. O pipeline do `Shadow-Bot-Core` gera os pacotes e o catálogo.
2. O item entra em `NOTICE.md` (se for de terceiros).
3. O catálogo sobe `catalogVersion` e recebe o novo item.
4. O resultado é publicado nesta branch `main`. Itens sem revisão ficam com `verified: false`.
