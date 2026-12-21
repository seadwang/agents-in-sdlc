---
title: "Exercício 5 - Monitorar e gerenciar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: Agentes personalizados][previous-lesson] |
|:--|

No modo de agente, o GitHub Copilot trabalha de forma autônoma: explora o código, propõe alterações, edita arquivos e executa comandos. Como o trabalho acontece na sua máquina em tempo real, o Copilot Chat no VS Code mostra cada chamada de ferramenta e edição de arquivo. Você pode revisar diffs, aceitar ou rejeitar mudanças específicas e orientar a conversa com prompts adicionais sem sair do editor.

Neste exercício, você vai:

- acompanhar o trabalho do agente de acessibilidade em tempo real;
- revisar e aceitar as alterações propostas;
- orientar o agente durante a sessão para incluir um modo claro além do alto contraste.

## Cenário

O agente personalizado de acessibilidade do [Exercício 4][previous-lesson] está implementando o modo de alto contraste. Durante o trabalho, a equipe de design também solicita uma opção de modo claro para pessoas que consideram o tema padrão escuro demais. Em vez de começar uma conversa nova, você orientará a sessão existente.

## Acompanhar o progresso do Copilot

A visualização Copilot Chat mostra as etapas do agente, incluindo os arquivos explorados, os comandos executados e as alterações propostas. Cada edição aparece na conversa com um diff e controles **Keep** e **Undo**.

1. Volte à visualização Copilot Chat do Exercício 4.
2. Enquanto o agente trabalha, acompanhe as chamadas de ferramentas, leituras e edições de arquivos e os comandos de terminal solicitados.
3. Quando uma edição for proposta:
   - selecione **Keep** para aceitar a alteração;
   - selecione **Undo** para desfazê-la e permitir outra tentativa.
4. Abra **Files changed** na parte superior do chat para revisar todos os arquivos modificados na sessão.

> [!NOTE]
> Se uma chamada de ferramenta exigir permissão, como a execução de um comando do terminal, o agente exibirá **Allow**. Aprove apenas comandos que você considera seguros.

5. Aguarde o agente concluir o modo de alto contraste. Ele apresentará um resumo das alterações.

## Orientar o agente para adicionar o modo claro

Agora, amplie a mesma conversa para incluir um seletor de modo claro. Como você continuará na mesma sessão, o agente manterá o contexto dos componentes, dos estilos e do padrão de armazenamento local que já criou.

1. Envie este prompt de acompanhamento no Copilot Chat:

   ```plaintext
   Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
   ```

2. O agente examinará as alterações existentes e proporá mudanças para adicionar o modo claro.
3. Revise cada edição e use **Keep** ou **Undo**.
4. Se o agente seguir uma abordagem indesejada, como refatorar os seletores de uma maneira que você não quer, interrompa-o com **Stop** ao lado da entrada do chat e envie um prompt de esclarecimento.

> [!TIP]
> Orientar uma sessão em andamento é mais rápido do que recomeçar. Use prompts adicionais para solicitar ajustes, corrigir o rumo ou ampliar o escopo.

## Revisar os arquivos alterados

Antes do commit, revise o conjunto completo de alterações.

1. Abra a visualização **Source Control** no VS Code.
2. Revise a lista de arquivos alterados, que deve incluir componentes Astro, estilos e testes relacionados.
3. Abra alguns arquivos e examine os diffs. Confirme se as práticas de acessibilidade do agente — atributos ARIA, navegação por teclado, HTML semântico e persistência com armazenamento local — foram aplicadas.
4. Quando estiver satisfeito, prepare e faça commit das alterações no painel Source Control. Você as publicará na [próxima lição][next-lesson].

## Resumo e próximos passos

Você usou o modo de agente do Copilot Chat para acompanhar e orientar uma sessão em andamento, revisar edições, aceitar ou rejeitar alterações e ampliar o trabalho sem perder contexto.

Você aprendeu a acompanhar o trabalho de um agente em tempo real, aceitar ou rejeitar edições específicas e orientar uma sessão com prompts de acompanhamento.

Na [próxima lição][next-lesson], você publicará o trabalho de acessibilidade como um pull request e revisará as alterações feitas pelo agente personalizado local durante o laboratório.

## Recursos

- [Copilot Chat no VS Code][copilot-chat-vscode]
- [Usar o modo de agente][agent-mode]

---

| [← Lição anterior: Agentes personalizados][previous-lesson] | [Próxima lição: Iterar sobre o trabalho do Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
