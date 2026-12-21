---
title: "Exercício 1 - Instruções personalizadas (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lição anterior: Pré-requisitos][previous-lesson] · [Próxima lição: Modo de agente →][next-lesson]

O contexto é essencial ao trabalhar com IA generativa. Se uma tarefa deve ser feita de determinada maneira — ou se o Copilot precisa conhecer informações adicionais —, esse contexto precisa estar disponível. Os [arquivos de instruções][instruction-files] orientam como o código deve ser gerado.

Neste exercício, você vai:

- explorar como o contexto do projeto, as diretrizes de código e os padrões de documentação chegam ao Copilot por meio das instruções do repositório e de arquivos associados a caminhos;
- criar a primeira parte dos dados para filtragem com as instruções atuais;
- adicionar um novo padrão geral a `.github/copilot-instructions.md`;
- executar o mesmo prompt novamente e observar o novo padrão no código;
- fazer commit das instruções e da primeira parte do recurso em `main`.

> [!CAUTION]
> O código gerado pode não seguir todos os padrões definidos. O Copilot é probabilístico. O objetivo é observar a tendência de mudança após a atualização das instruções, não obter código idêntico em todos os caracteres.

## Arquivos de instruções

### Cenário

A Tailspin Toys tem diretrizes de desenvolvimento, como:

- A camada de dados sempre precisa de testes unitários.
- A interface deve usar o modo escuro e ter uma aparência moderna.
- O código deve incluir comentários de documentação TSDoc.
- Um bloco de comentários no início de cada arquivo deve explicar sua finalidade.

Os arquivos de instruções fornecerão essas informações ao Copilot.

### Instruções personalizadas

As instruções personalizadas dão contexto e preferências ao Copilot, ajudando-o a entender seu estilo de código e seus requisitos. Você pode especificar convenções, bibliotecas e tipos de comentários. As instruções podem se aplicar ao repositório inteiro ou a tipos específicos de arquivos e tarefas.

Há dois tipos de arquivos de instruções:

- `.github/copilot-instructions.md` é enviado ao Copilot em **todas** as solicitações do repositório e contém contexto geral do projeto, como pilha de tecnologias, estrutura e práticas recomendadas.
- `.github/instructions/*.instructions.md` contém diretrizes para tarefas ou tipos de arquivo específicos, como TypeScript, Astro, componentes de interface ou testes unitários.

> [!NOTE]
> No IDE, os arquivos de instruções são usados para gerar código no Copilot Chat, não para conclusões de código ou sugestões de próxima edição.
>
> O Copilot Chat, o Copilot CLI e o agente de nuvem do Copilot usam as instruções do repositório e arquivos `*.instructions.md` com frontmatter `applyTo`.
>
> O Copilot também oferece suporte a outros padrões, como AGENTS.md e CLAUDE.md. Consulte a [referência de suporte a instruções personalizadas][custom-instructions-support].

### Práticas recomendadas para gerenciar instruções

Os exemplos do projeto mostram uma abordagem possível:

- Mantenha `copilot-instructions.md` focado nas orientações gerais e na estrutura do projeto.
- Use `*.instructions.md` para tipos de arquivo e tarefas específicas.
- Escreva instruções claras em linguagem natural e inclua exemplos do que fazer e evitar.

Não há uma única maneira certa de criar instruções ou usar IA. Experimente para descobrir o que funciona no seu projeto.

> [!TIP]
> Os projetos que usam o GitHub Copilot devem ter um conjunto sólido de instruções. O Copilot também pode ajudar a gerá-las; por exemplo, com **Configure Chat → Generate Agent Instructions** no VS Code ou `/init` no Copilot CLI. Para encontrar exemplos e modelos, explore o [awesome-copilot][awesome-copilot].

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## Explorar os arquivos de instruções do projeto

Leia os arquivos incluídos no repositório: um `copilot-instructions.md` principal e vários arquivos `*.instructions.md`.

1. Abra `.github/copilot-instructions.md`.
2. Observe a descrição do projeto e seções como **Agent notes**, **Code standards**, **Scripts** e **Repository Structure**. Em **Code standards**, leia também as orientações aninhadas de **GitHub Actions Workflows**.
3. Explore `.github/instructions`. Há instruções para Astro, a camada de dados Drizzle, testes e outros tópicos.
4. Abra `.github/instructions/unit-tests.instructions.md` e observe o campo `applyTo`. Ele define um padrão relativo à raiz do repositório; arquivos TypeScript de teste, por exemplo `**/*.test.ts`, correspondem a ele.
5. Leia as instruções específicas para testes unitários.
6. Abra `.github/instructions/drizzle.instructions.md` e observe os links para outros arquivos de instruções e exemplos do projeto. Esses caminhos são relativos ao próprio arquivo de instruções.

> [!NOTE]
> A seção **Code formatting requirements** em `copilot-instructions.md` documenta os padrões, mas ainda não exige documentação no código. Nas etapas seguintes, você adicionará comentários TSDoc e cabeçalhos de arquivo.

## Criar uma branch para as alterações

Vamos seguir boas práticas e trabalhar em uma branch.

1. Volte ao codespace.
2. Abra um terminal com <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
3. Crie e selecione uma branch nova:

   ```bash
   git checkout -b custom-instructions
   ```

## Usar o Copilot Chat antes de atualizar as instruções

> [!TIP]
> **Abrir o Copilot Chat**
>
> Volte ao codespace, abra o painel do Copilot Chat e selecione **New Chat** para iniciar uma conversa limpa. O modo e o modelo variam conforme o exercício; cada etapa especificará quando necessário.

Envie um prompt com o arquivo de instruções atual. Depois da atualização, você enviará o mesmo prompt para comparar o resultado.

1. Feche as guias de editor abertas em exercícios anteriores para limitar o contexto.
2. Abra `src/lib/publishers.ts` para indicar onde o helper deve ficar.
3. Na lista de agentes da visualização Chat, selecione **Agent**.

   ![Seletor de agente na visualização Chat](../../../_images/shared-chat-mode-selector.png)

4. Envie o prompt:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. O Copilot explorará o projeto e atualizará os arquivos necessários, possivelmente incluindo o helper e os testes.
6. Observe que a função proposta é tipada, recebe um cliente `db` como primeiro argumento e retorna uma matriz tipada de editoras. Essas convenções vêm de `.github/instructions/drizzle.instructions.md`, aplicável a `src/lib/*.ts`.
7. Observe também que, em geral, a proposta não inclui comentários TSDoc nem cabeçalho de arquivo.

> [!CAUTION]
> Como o Copilot é probabilístico, ele pode adicionar comentários de documentação mesmo sem instruções específicas. Tudo bem: o objetivo é observar a melhoria de consistência após atualizar as instruções.

## Adicionar um padrão ao repositório

O arquivo `.github/copilot-instructions.md` contém orientações gerais para o projeto. Vamos registrar os padrões de documentação.

1. Reabra `.github/copilot-instructions.md`.
2. Localize a seção **Code formatting requirements**, próxima à linha 27.
3. Adicione estas linhas de Markdown logo abaixo dos padrões existentes:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. Salve `copilot-instructions.md`.

> [!TIP]
> As instruções podem ficar no nível do repositório (`.github/copilot-instructions.md`) para orientar o projeto inteiro ou em arquivos `*.instructions.md` para linguagens, tipos de arquivo e tarefas específicas. O arquivo do repositório é adequado para padrões gerais, como a regra de documentação recém-adicionada.

## Executar o prompt novamente e observar a diferença

1. Volte ao Copilot Chat e selecione **New Chat** para limpar o contexto.
2. Selecione novamente `src/lib/publishers.ts`.
3. Envie **o mesmo prompt**:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. Observe que o arquivo proposto começa com um bloco de comentários semelhante a:

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. A função proposta agora também inclui um comentário TSDoc semelhante a:

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

Você orientou o Copilot a seguir um novo padrão e aplicá-lo ao código que servirá de base para o próximo exercício.

## Fazer commit das instruções e enviar a branch

Arquivos de instruções são controlados pelo mesmo sistema de controle de versão que os demais arquivos.

1. Abra um terminal com <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
2. Confirme que as instruções e as alterações do helper estão presentes:

   ```bash
   git status
   ```

3. Prepare e faça commit das instruções e de todos os arquivos modificados pelo Copilot para criar o helper:

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # Se git status mostrar outras alterações relacionadas (por exemplo, testes), adicione esses arquivos também.
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. Envie a branch:

   ```bash
   git push -u origin custom-instructions
   ```

## Criar e fazer merge de um pull request

Agora que a branch foi enviada, crie um pull request associado à issue sobre os padrões de documentação. O Copilot pode encontrar a issue, abrir o PR para encerrá-la e fazer o merge.

> [!NOTE]
> Este é o primeiro exercício em que o Copilot executa ações no GitHub. O template já configura as ferramentas do GitHub no workspace. Na primeira utilização, o VS Code talvez peça para você entrar no GitHub; siga as instruções. Mais adiante, você aprenderá como essa conexão funciona com o Model Context Protocol.

1. Abra o Copilot Chat no codespace.
2. Pressione <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) para abrir a visualização Copilot Chat e confirme que **Agent** está selecionado.
3. Peça ao Copilot que encontre a issue e crie um PR a partir da branch atual, descrevendo as instruções e o helper de editoras:

   ```plaintext
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. O Copilot localizará a issue e criará o PR.
5. Se o Copilot pedir permissão para executar ações do GitHub, revise o comando e selecione **Allow** quando apropriado.
6. Quando o PR for criado, peça ao Copilot que faça merge e retorne à branch principal:

   ```plaintext
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. Se o Copilot pedir permissão para ações do GitHub ou comandos do shell, revise o comando e selecione **Allow** quando apropriado.

Você criou e integrou um pull request com a ajuda do GitHub Copilot.

## Resumo e próximos passos

Você explorou como o Copilot usa os arquivos de instruções e usou o Copilot Chat no VS Code para:

- enviar um prompt e observar o resultado com as instruções atuais;
- adicionar um padrão geral a `.github/copilot-instructions.md`;
- enviar o mesmo prompt novamente e observar o novo padrão no código;
- fazer commit das instruções e do helper em `main` para que o próximo exercício possa usá-los.

Em seguida, use o [modo de agente][next-lesson] e veja o Copilot adicionar um recurso em várias partes do código.

## Recursos

- [Arquivos de instruções para personalizar o GitHub Copilot][instruction-files]
- [Práticas recomendadas para criar instruções personalizadas][instructions-best-practices]
- [Cinco dicas para escrever instruções melhores para o Copilot][copilot-instructions-five-tips]
- [Instruções pessoais personalizadas para o GitHub Copilot][personal-instructions]
- [Awesome Copilot — coleção de arquivos de instruções e outros recursos][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
