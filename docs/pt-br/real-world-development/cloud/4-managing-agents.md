---
title: "Exercício 4 - Monitorar e gerenciar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Nos exercícios anteriores, você pediu ao agente de nuvem do Copilot que executasse três tarefas para melhorar a experiência e adicionar funcionalidades. Embora o agente trabalhe de forma assíncrona e autônoma, é importante acompanhar essas tarefas.

Há várias ferramentas para gerenciar tarefas atribuídas ao agente, incluindo a [página de agentes][agents-page] do GitHub.com. Nesse painel, você pode ver tarefas com pull requests (PRs) abertos, examinar as ações executadas e orientar uma sessão em andamento.

Neste exercício, você vai:

- explorar a página de agentes para acompanhar as tarefas;
- orientar uma sessão em andamento e solicitar funcionalidade adicional.

## Cenário

Depois de atribuir ao agente a implementação do modo de alto contraste, a equipe decidiu adicionar também um modo claro. Como o trabalho já envolve atualizar o estilo do site e incluir um seletor de modo, faz sentido solicitar também essa funcionalidade. Você orientará o agente para que ele adicione os dois modos.

## Revisar as tarefas do agente de nuvem do Copilot

Vamos verificar o estado das tarefas atribuídas ao agente.

1. Acesse a [página de agentes do Copilot](https://github.com/copilot/agents).
2. Observe as tarefas listadas nos painéis principal e lateral. Você deve encontrar, entre outras:
   - atualização da documentação do código;
   - geração de APIs para modificar jogos;
   - implementação do modo de alto contraste do site.
3. Selecione uma tarefa em execução e revise as operações do Copilot. Elas podem incluir:
   - obter o código do repositório;
   - preparar o ambiente de trabalho;
   - configurar servidores MCP;
   - executar etapas para concluir a tarefa.

> [!NOTE]
> As etapas exatas variam conforme o estado do trabalho e a abordagem do Copilot.

4. Observe também o painel de pull request à direita, que mostra o PR e os arquivos alterados.

## Direcionar o agente de nuvem

Agora que você viu as tarefas em andamento, peça ao Copilot que inclua o modo claro enquanto trabalha no modo de alto contraste.

1. Selecione a sessão que menciona o modo de alto contraste. O título exato varia de acordo com o nome definido pelo Copilot e com o estado do trabalho.

   ![Sessão de acessibilidade no painel de agentes](../../../_images/ex6-accessibility-session.png)

2. Aguarde alguns minutos até que a sessão conclua a configuração e comece o trabalho.
3. Na caixa **Steer active session while Copilot is working**, adicione o prompt:

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![Tarefa do agente de nuvem com a caixa de orientação da sessão ativa destacada](../../../_images/ex6-steer-cloud-agent-task.png)

4. Pressione <kbd>Enter</kbd> para enviar o prompt.
5. Observe como o Copilot confirma a solicitação e a incorpora ao trabalho.

## Deixar o Copilot trabalhar

O Copilot incorporará a nova solicitação depois de concluir a etapa em andamento. Isso levará alguns minutos; aproveite o intervalo para refletir sobre o que aprendeu até aqui.

## Resumo e próximos passos

Este exercício apresentou a página de agentes do Copilot, o painel central para acompanhar e orientar tarefas do agente de nuvem. Você pode acompanhar tarefas ativas e concluídas, revisar o trabalho e redirecionar sessões em andamento para ajustar o escopo.

Você explorou:

- como usar a página de agentes para acompanhar tarefas;
- como direcionar uma sessão em andamento para solicitar funcionalidade adicional.

Enquanto o Copilot conclui o trabalho de acessibilidade, vamos [iterar sobre os pull requests que ele criou][next-lesson].

## Recursos

- [Página de agentes do Copilot][agents-page]
- [Sobre agentes personalizados][custom-agents]

---

| [← Lição anterior: Agentes personalizados][previous-lesson] | [Próxima lição: Iterar sobre o trabalho do Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
