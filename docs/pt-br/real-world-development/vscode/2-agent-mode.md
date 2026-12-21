---
title: "Exercício 2 - Adicionar funcionalidade com o modo de agente do Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Até uma pequena atualização de aplicativo pode exigir mudanças em vários arquivos e tarefas como executar testes. Normalmente, uma pessoa desenvolvedora localiza os arquivos, implementa as alterações, executa testes, depura problemas, encontra arquivos que faltaram e repete o processo. O modo de agente do Copilot ajuda a coordenar essas etapas.

O modo de agente trabalha com mais autonomia no IDE. Ele explora a estrutura do projeto, faz alterações, executa tarefas como testes e corrige problemas encontrados. Vamos usá-lo para adicionar funcionalidade ao site.

> [!NOTE]
> Embora os nomes sejam semelhantes, o modo de agente e o agente de nuvem oferecem experiências diferentes. O modo de agente trabalha no IDE, com ciclos rápidos de feedback e interação. O agente de nuvem trabalha de forma assíncrona, como uma pessoa da equipe, usando issues e pull requests.

Neste exercício, você vai:

- permitir que o modo de agente explore o projeto, encontre arquivos relevantes e faça alterações coordenadas;
- implementar funcionalidades na interface e na camada de dados;
- revisar alterações e testes antes do merge.

## Cenário

À medida que o catálogo cresce, as pessoas precisam filtrar jogos por categoria e editora. Você já criou um helper de editoras na lição anterior; agora completará as alterações restantes na camada de dados, na interface e nos testes.

## Executar o site Tailspin Toys

Antes de alterar o código, explore o site para conhecer o comportamento atual. O Tailspin Toys é uma plataforma de financiamento coletivo para jogos de tabuleiro com tema de desenvolvimento. O aplicativo é um único projeto Astro que gera páginas HTML estáticas durante o build. As páginas consultam diretamente um banco de dados SQLite local com Drizzle ORM. Não há uma API de backend separada nem framework de interface no cliente. Os helpers de acesso a dados ficam em `src/lib/` e a interatividade usa pequenos elementos `<script>` do Astro com APIs padrão do DOM.

### Iniciar o site

O comando `npm run dev` inicia o servidor de desenvolvimento Astro.

1. Volte ao codespace. Você deve estar na branch `main` após a lição anterior.
2. Abra um terminal com <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
3. Crie uma branch para o trabalho de filtragem:

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. Inicie o site:

   ```bash
   npm run dev
   ```

   Quando o servidor Astro estiver pronto, será exibido um endereço semelhante a `http://localhost:4321`.

> [!NOTE]
> Se uma caixa de diálogo pedir para abrir `http://localhost:4321`, feche-a selecionando **x**.

5. Abra o site mantendo <kbd>Command</kbd> (Mac) ou <kbd>Ctrl</kbd> (Windows/Linux) pressionado e selecionando `http://localhost:4321` no terminal.

> [!NOTE]
> No Codespace, o link de localhost do terminal redireciona para `https://<your-codespace-name>-4321.app.github.dev/`, um túnel privado para o servidor do codespace.

### Explorar o site

O site tem uma página inicial com os jogos e seus títulos, imagens e descrições. Ao selecionar um jogo, você abre a página de detalhes, que apresenta outras informações, como título, descrição, editora e categoria.

## Explorar o backlog com o Copilot

> [!TIP]
> **Abrir o Copilot Chat**
>
> No codespace, abra o painel Copilot Chat e selecione **New Chat** para iniciar uma conversa limpa. O exercício indicará o modo e o modelo quando for importante.

O template cria automaticamente um backlog de issues. Peça ao Copilot que as apresente.

1. Na lista de agentes da visualização Chat, selecione **Agent**.

   ![Seletor de agente na visualização Chat](../../../_images/shared-chat-mode-selector.png)

2. Selecione **Claude Sonnet 4.5** na lista de modelos.

> [!CAUTION]
> A escolha do modelo não representa uma preferência dos autores. Ele foi usado na criação deste workshop para manter os resultados relativamente consistentes. Como modelos de linguagem são probabilísticos, suas sugestões podem ser diferentes; isso é normal.

> [!NOTE]
> O Copilot pode usar outro comando MCP, mas ainda deve conseguir concluir a tarefa.

3. Peça ao Copilot que mostre o backlog:

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. Selecione **Continue** para permitir que ele liste as issues.
5. Revise a lista e a priorização sugerida.

## Revisar os arquivos de instruções

Antes de pedir ao agente que gere código, revise o arquivo de instruções [da interface do usuário (UI)](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md), que oferece contexto sobre como adicionar funcionalidade ao site.

1. No codespace, abra `.github/instructions/ui.instructions.md`.
2. Observe as orientações sobre arquitetura, design de componentes, testabilidade e acessibilidade, além dos links para instruções de Astro, Tailwind CSS e Drizzle.

> [!TIP]
> Arquivos de instruções podem apontar para outros arquivos de instruções e arquivos do projeto. Os caminhos são relativos ao arquivo de instruções. Assim, é possível reutilizar orientações, dividir arquivos complexos em partes menores e fornecer modelos e exemplos.

## Implementar a filtragem

Para concluir a filtragem, o aplicativo precisa de alterações na camada de dados (`src/lib/`), testes do comportamento e uma interface de filtragem na página de listagem de jogos. O modo de agente pode coordenar essas tarefas.

1. Continue na conversa atual ou selecione **New Chat**.
2. Selecione **Add Context**, **Instructions** e **ui** para adicionar o arquivo de instruções.

   ![Selecionar o arquivo de instruções de UI](../../../_images/ex3-select-instructions-file.png)

3. Confirme que **Agent** está selecionado.
4. Confirme que **Claude Sonnet 4.5** continua selecionado.
5. Peça ao Copilot que implemente a funcionalidade com base na issue:

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Observe o Copilot explorar o projeto, localizar os helpers, a interface e os testes, editar os arquivos e executar os testes.

   ![Copilot explorando os arquivos do projeto](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Esse processo pode levar alguns minutos. Enquanto o Copilot trabalha, os controles **Keep** e **Undo** podem aparecer no editor. Aguarde a conclusão antes de aceitar ou desfazer alterações.

7. Quando solicitado, selecione **Continue** para executar os testes.

   ![Solicitação para executar testes no painel Copilot Chat](../../../_images/ex3-agent-mode-run-tests.png)

8. Pode haver pausas ou falhas de teste durante a execução. O Copilot alterna entre gerar código e executar testes até concluir a tarefa ou encontrar um erro que não consiga resolver.
9. Inspecione o código gerado.

   ![Sessão concluída do modo de agente do Copilot](../../../_images/ex3-agent-mode-proposed-changes.png)

> [!CAUTION]
> Sempre revise o código gerado pelo Copilot ou por qualquer outra ferramenta de IA.

10. Volte ao navegador em que o site está aberto e explore a nova funcionalidade.
11. Depois de confirmar o funcionamento e revisar o código, selecione **Keep** na janela Copilot Chat.

## Resumo e próximos passos

Você usou o modo de agente do GitHub Copilot para adicionar funcionalidades ao site Tailspin Toys. Você aprendeu como o agente implementa mudanças na interface e na camada de dados, explora o projeto, coordena alterações e executa testes que precisam ser revisados antes do merge.

Em seguida, [teste o recurso com o servidor MCP do Playwright][next-lesson] e abra um pull request.

### Exercício extra: implementar paginação

À medida que a lista de jogos cresce, será necessário oferecer paginação. Use as habilidades deste exercício para pedir ao Copilot que implemente essa funcionalidade. Siga os arquivos de instruções existentes, decida se o tamanho da página será fixo ou configurável e forneça orientações suficientes no prompt. Talvez seja necessário iterar e pedir ajustes; isso é normal.

## Recursos

- [Copilot nos modos ask, edit e agent: o que fazem e quando usar][choose-mode]
- [Modo de agente no VS Code][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
