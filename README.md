# Shadow-Bot — Loja

Este repositório é público. Ele guarda o que o Shadow-Bot baixa e atualiza:

- **Bots** (avatares, animações e estilos)
- **Habilidades** (skills)
- **Plugins**
- **Binários** do app para download e atualização

O código-fonte e o build do app ficam em um repositório privado. O catálogo e os pacotes são publicados aqui.

## Estrutura

```
catalog/index.json   Catálogo principal que o app lê
agents/              Agentes prontos: um agent.json por agente
bots/                Bots: formas, animações e estilos, cada um em sua pasta
skills/              Habilidades: uma pasta por skill, com SKILL.md
plugins/             Plugins: uma pasta por plugin, com plugin.json
docs/formato.md      Formato dos itens e regras para publicar
NOTICE.md            Origem e licença de cada item de terceiros
```

## Como o app usa esta loja

1. Lê `catalog/index.json`.
2. Mostra os itens na Loja (Habilidades, Agentes, Bots).
3. Ao instalar ou atualizar, baixa o pacote indicado, confere o SHA-256 e só então instala.
4. Para o app, a loja é só um endereço de leitura público. Nenhum token fica dentro do app.

## Regras

- Todo item precisa de origem e licença em `NOTICE.md`.
- Itens de terceiros ficam fixados em um commit específico, nunca em branch.
- O selo "Verificada" só entra depois de revisão manual.
- Não publicar segredos, chaves ou arquivos `.env`.
- Itens MIT mantêm o aviso de copyright e a licença original.

Veja `docs/formato.md` para o formato completo.
