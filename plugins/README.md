# Plugins

Cada plugin fica em `plugins/<slug>/`, com `plugin.json` na raiz.

- `plugin.json`: nome, versão, descrição e lista de habilidades (obrigatório)
- `skills/`: habilidades do plugin, se houver
- `NOTICE.md`, se o plugin veio de terceiros

O item correspondente precisa aparecer em `catalog/index.json`, na lista `plugins`.
