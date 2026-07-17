# Nossas Metas

App de gerenciamento de metas para casais — individuais e compartilhadas — com planner por meta (etapas + marcos), kanban, perfis com avatar/cor/pets, contador de dias juntos, lembretes de aniversário/prazos e celebração com confete.

## Como publicar no GitHub Pages

1. Crie um repositório novo no GitHub (público).
2. Suba o arquivo `index.html` para a raiz do repositório (não dentro de nenhuma pasta).
3. Vá em **Settings → Pages**.
4. Em "Build and deployment" → "Source", escolha **Deploy from a branch**.
5. Em "Branch", selecione **main** e a pasta **/ (root)**, depois **Save**.
6. Em 1–2 minutos o site estará em `https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/`.

## Como funciona o armazenamento

Este é um app 100% estático (sem servidor/banco de dados). Os dados de cada pessoa ficam salvos no `localStorage` do navegador que acessa o site — não sincronizam automaticamente entre dispositivos diferentes.

Para compartilhar os dados entre vocês dois, use os botões **Exportar backup** / **Importar backup** no rodapé do app: um exporta um arquivo `.json` com tudo (metas, perfis, fotos), o outro importa esse mesmo arquivo.

## Estrutura

Tudo está em um único arquivo (`index.html`) — HTML, CSS e JavaScript juntos, sem dependências de build. A única chamada externa é ao Google Fonts (fonte Inter); se preferir rodar 100% offline, basta remover a tag `<link>` de fontes no `<head>` e o navegador usa uma fonte do sistema no lugar.
