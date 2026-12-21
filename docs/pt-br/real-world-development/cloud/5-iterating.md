---
title: "Exercício 5: Iterar sobre o trabalho do GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: Gerenciar agentes][previous-lesson] |
|:--|

## Revisar o trabalho

Durante este laboratório, você trabalhou com o GitHub Copilot em várias tarefas para melhorar a experiência e adicionar funcionalidades. Você pediu ao Copilot que documentasse o código, criasse uma área de jogos relacionados para a equipe de design avaliar e implementasse recursos de acessibilidade, incluindo opções de alto contraste e modo claro. Vamos revisar as alterações e, se necessário, orientar o Copilot para melhorar o resultado.

### Cenário

Os fundamentos do design de software e do DevOps não mudam com a inclusão de IA generativa. Sempre revise o código gerado e siga o processo normal de DevOps. Vamos analisar as sugestões do GitHub Copilot para a documentação, os jogos relacionados e os recursos de acessibilidade antes de habilitar a revisão pelo restante da equipe.

## Segurança e agente de nuvem do GitHub Copilot

Como o agente de nuvem executa tarefas de forma assíncrona e sem supervisão, há restrições de segurança:

- O Copilot tem acesso de leitura ao repositório e acesso de gravação **somente** à branch que usará para suas alterações.
- O agente de nuvem é executado no GitHub Actions em um ambiente separado e temporário.
- Os workflows do GitHub Actions precisam de aprovação humana antes de serem executados.
- [O acesso a recursos externos é limitado por padrão](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall), incluindo servidores MCP.

## Revisar a documentação gerada

Vamos começar pelo primeiro pull request (PR) criado pelo agente de nuvem: a inclusão de documentação no código. Use a interface padrão de PR do GitHub.com.

> [!NOTE]
> O PR pode mostrar um aviso de que o GitHub Copilot foi bloqueado por um firewall. Isso é esperado, pois o Copilot tem acesso limitado a recursos externos por padrão, incluindo servidores MCP. Se quiser, você pode [personalizar ou desabilitar o firewall do agente de nuvem][agent-firewall].

1. Volte ao repositório no github.com.
2. Selecione **Pull Requests** para abrir a lista de PRs.
3. Abra o PR com um título semelhante a **Add missing documentation**.

> [!NOTE]
> Se o Copilot ainda estiver trabalhando, o PR terá a indicação **[WIP]**. Aguarde a conclusão, que pode levar alguns minutos.

4. Quando o PR estiver pronto, selecione a guia **Files changed** e revise as alterações.

   ![Guia Files changed](../../../_images/shared-pr-files-changed.png)

5. Explore o código atualizado, que inclui comentários TSDoc e outros tipos de documentação. As alterações exatas variam. Procure comentários TSDoc, padrões de TypeScript e cabeçalhos de arquivo, conforme as instruções personalizadas que você examinou no Exercício 2.
6. Quando terminar a revisão, volte à guia **Conversation** e role a página para baixo.
7. Você verá um indicador de que alguns workflows estão aguardando aprovação.
8. Se houver workflows aguardando, selecione **Approve and run workflows**.

   ![Aprovar e executar workflows](../../../_images/shared-approve-workflows.png)

9. Os workflows serão adicionados à seção de verificações do PR. Confirme se as verificações do projeto para o aplicativo Astro são aprovadas. Isso pode levar alguns minutos.

## Solicitar alterações ao GitHub Copilot

Trabalhar com o Copilot em um PR não é uma via de mão única. Você pode mencionar o Copilot em comentários do PR ou comentários em linha no código. Ele usará esses comentários para iniciar outra sessão e tratar as solicitações. Como os resultados não são determinísticos, não há um texto único a ser usado. Você pode pedir, por exemplo, para:

- adicionar um cabeçalho com uma breve descrição à parte superior de cada arquivo de código;
- adicionar comentários TSDoc a arquivos TypeScript e Astro;
- criar um README que descreva a estrutura do aplicativo Astro.

1. Adicione um comentário solicitando uma alteração na documentação gerada e mencione **@copilot**, como faria com qualquer pessoa da equipe. Use uma das ideias acima ou outra sugestão.
2. Selecione **View Session** para acompanhar o trabalho do Copilot. Ele iniciará uma nova sessão para fazer as atualizações.
3. Selecione **Back to pull request** para voltar ao PR.

   ![Voltar ao pull request](../../../_images/ex7-back-to-pr.png)

4. Quando o Copilot concluir as alterações, você verá um novo commit no PR.
5. Selecione **Files changed** e revise as alterações.

Continue a iterar até que o resultado esteja satisfatório. Depois, converta o PR de rascunho em pronto para revisão e faça merge na branch principal.

![Converter o PR em pronto para revisão](../../../_images/ex7-ready-for-review.png)

## Revisar o recurso de jogos relacionados

Agora vamos ao PR do Copilot para mostrar jogos relacionados na página de detalhes.

1. Volte ao repositório no GitHub.com.
2. Selecione a guia **Pull Requests**.
3. Abra o PR com um título semelhante a **Show related games on the game details page**.
4. Selecione a guia **Files changed** e revise o código gerado.
5. Quando terminar a revisão, volte à guia **Conversation** e role a página para baixo.
6. Veja se há um indicador de workflows aguardando aprovação.
7. Se houver, selecione **Approve and run workflows**.

   ![Aprovar e executar workflows](../../../_images/shared-approve-workflows.png)

8. Confirme se as verificações do projeto para o aplicativo Astro são aprovadas. Isso pode levar alguns minutos.
9. **Opcional:** teste o recurso manualmente no Codespace. No terminal, execute estes comandos, substituindo `<branch-name>` pelo nome da branch criada pelo Copilot (por exemplo, `copilot/fix-8`):

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

O Copilot criou o recurso de jogos relacionados. Você pode iterar e pedir ajustes, como alterar a quantidade de jogos exibida ou adicionar cabeçalhos e comentários TSDoc (lembre-se de que a issue foi atribuída **antes** da atualização das instruções). Adicione uma solicitação na guia **Conversation** para que o Copilot a processe em uma nova sessão.

## Revisar os recursos de acessibilidade

Por fim, vamos revisar os recursos de acessibilidade implementados pelo agente personalizado. Esse PR deve incluir o modo de alto contraste solicitado no Exercício 3 e o modo claro solicitado no Exercício 4.

1. Volte ao repositório no GitHub.com.
2. Selecione a guia **Pull Requests**.
3. Abra o PR com um título semelhante a **Add high contrast mode to website**.

> [!NOTE]
> Se o Copilot ainda estiver trabalhando, o PR terá a indicação **[WIP]**. Aguarde alguns minutos até que o trabalho seja concluído.

4. Selecione a guia **Files changed** e revise o código gerado.
5. Inspecione a implementação, especialmente:
   - os componentes para alternar entre modos;
   - o uso de armazenamento local para manter as preferências;
   - as alterações de CSS ou estilo dos modos de alto contraste e claro;
   - os atributos de acessibilidade (rótulos ARIA, navegação por teclado etc.);
   - o código JavaScript/TypeScript que controla a alternância.

6. Quando terminar a revisão, volte à guia **Conversation** e role a página para baixo.
7. Veja se há um indicador de workflows aguardando aprovação.
8. Se houver, selecione **Approve and run workflows**.

   ![Aprovar e executar workflows](../../../_images/shared-approve-workflows.png)

9. Confirme se as verificações do projeto para o aplicativo Astro são aprovadas.
10. **Opcional:** teste os recursos de acessibilidade manualmente no Codespace. Execute os comandos a seguir, substituindo `<branch-name>` pela branch criada pelo Copilot:

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

   Inicie o aplicativo e teste os seletores de alto contraste e modo claro no navegador. Confirme que funcionam e mantêm a preferência após recarregar a página.

O agente personalizado de acessibilidade orientou o Copilot na implementação. Se você identificar problemas ou oportunidades de melhoria, mencione **@copilot** em um comentário e solicite ajustes.

## Exercício opcional: continue delegando

O agente de nuvem é útil quando você pode delegar itens reais do backlog e se dedicar a outras tarefas. Para praticar, crie algumas issues no repositório e atribua-as ao Copilot. Algumas ideias:

- criar um formulário de interesse de apoiadores na página de detalhes de um jogo;
- implementar paginação na página de jogos;
- adicionar validação de entrada e tratamento de erros aos helpers de acesso a dados.

## Resumo

Você concluiu o percurso do agente de nuvem. Nestas lições, você:

- **Inspecionou os arquivos de instruções personalizados do repositório** e observou como influenciam o trabalho do agente.
- **Atribuiu issues ao agente de nuvem do Copilot** e acompanhou a preparação do ambiente, o planejamento e a execução assíncrona.
- **Criou e usou um agente personalizado** para acessibilidade, com modos de alto contraste e claro.
- **Usou a página de agentes do Copilot como painel de controle** para acompanhar e orientar a sessão de acessibilidade.
- **Revisou e ajustou pull requests do agente de nuvem**, mencionando `@copilot` para solicitar mudanças e aprovando workflows.

## Revisão e próximos passos

Você concluiu o percurso do agente de nuvem. Para continuar, explore outros percursos:

- 🖥️ **[Percurso do VS Code](../../vscode/)** — explore o modo de agente do Copilot Chat e a integração com MCP no IDE.
- 💻 **[Percurso da CLI](../../cli/)** — entregue duas alterações revisadas no terminal usando os modos Plan e Autopilot, skills, um agente de QA, MCP do Playwright, Agent Merge e a integração opcional `/delegate` com o agente de nuvem.

No seu próprio repositório, experimente:

- atribuir ao agente uma issue de refatoração ou cobertura de testes;
- criar um agente personalizado para outro domínio;
- configurar `copilot-setup-steps.yml` para outra pilha de tecnologias.

## Recursos

- [GitHub Copilot][github-copilot]
- [Sobre os agentes do Copilot][copilot-agents]
- [Atribuir issues do GitHub ao Copilot][assign-issue]
- [Práticas recomendadas para o workflow de configuração do agente de nuvem][cloud-agent-best-practices]
- [Configurar o firewall do agente de nuvem][agent-firewall]

---

| [← Lição anterior: Gerenciar agentes][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
