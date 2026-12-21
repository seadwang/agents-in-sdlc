---
slug: pt-br/real-world-development/cli
title: "GitHub Copilot CLI"
description: "Crie, verifique e entregue duas alterações na Tailspin Toys enquanto aprende sobre modos, personalizações, ferramentas MCP e automação de pull requests no Copilot CLI."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

O **[GitHub Copilot CLI](https://docs.github.com/copilot/concepts/agents/about-copilot-cli)** leva o GitHub Copilot ao terminal como um assistente de programação baseado em agentes. Ele explora repositórios, gera código, executa comandos e se conecta a ferramentas externas — tudo pela linha de comando.

Ao longo destas lições, você instalará e autenticará o Copilot CLI, fará uma pequena alteração e, em seguida, usará os modos Plan e Autopilot para implementar um recurso com base em uma issue. Você orientará o agente com instruções personalizadas, personalizará uma skill, configurará o MCP do Playwright, criará um agente de QA e usará o Agent Merge. Por fim, explorará comandos de barra e revisará o que aprendeu. Também pode seguir uma [série opcional de três módulos com o GitHub Copilot CLI e o Foundry][foundry].

## Lições

| Lição | Tópico | Descrição |
|----------|-------|-------------|
| [0. Pré-requisitos][ex0] | Configuração | Crie seu repositório e seu codespace |
| [1. Instalar o Copilot CLI][ex1] | Instalação | Instale e autentique o Copilot CLI |
| [2. Adicionar avaliações por estrelas][ex2] | Primeira alteração | Exiba as avaliações nos cards e faça merge do primeiro PR |
| [3. Modos de agente: Plan e Autopilot][ex3] | Modos de agente | Planeje e implemente a filtragem a partir de uma issue |
| [4. Instruções personalizadas][ex4] | Contexto | Atualize as instruções do repositório e aplique-as ao código |
| [5. Skills de agente][ex5] | Verificações repetíveis | Personalize a skill `quality-checks` e execute as verificações |
| [6. Validar com o MCP do Playwright][ex6] | Testes no navegador | Use o Playwright para explorar o recurso |
| [7. Criar e usar um agente de QA][ex7] | Garantia de qualidade | Combine requisitos, verificações e evidências do navegador |
| [8. Criar e integrar o PR do recurso][ex8] | Revisão e merge | Revise o trabalho e use o Agent Merge |
| [9. Comandos de barra do Copilot CLI][ex9] | Recursos da CLI | Explore contexto, modelos, compartilhamento e delegação |
| [10. Revisão e próximos passos][ex10] | Resumo | Recapitule o fluxo e explore outros recursos |
| [Opcional: Incorpore o Foundry][foundry] | Agentes hospedados | Prepare um modelo, crie e implante um Backer Concierge baseado no catálogo e conecte-o ao site |

## Pré-requisitos

Antes de participar deste workshop, verifique se você tem:

- [ ] Uma conta do GitHub com um plano ativo **Copilot Student, Pro, Pro+, Business ou Enterprise**
- [ ] Familiaridade básica com operações de terminal e linha de comando
- [ ] O Git instalado e configurado

> [!TIP]
> Não tem um plano pago? Estudantes verificados podem obter o GitHub Copilot gratuitamente por meio do [GitHub Education][callout-student-plan-education]. O plano **Copilot Student** inclui os recursos de agente, MCP, revisão de código e Copilot CLI usados neste workshop. Portanto, você pode concluir todos os percursos com esse plano.

> [!NOTE]
> Se você usa o Copilot Business ou o Copilot Enterprise, verifique se o administrador habilitou o Copilot CLI para uso.

## Começar

[**Comece pela Lição 0: Pré-requisitos →**][ex0]

[ex0]: 0-prerequisites/
[ex1]: 1-install-copilot-cli/
[ex2]: 2-add-star-rating/
[ex3]: 3-agent-modes/
[ex4]: 4-custom-instructions/
[ex5]: 5-agent-skills/
[ex6]: 6-mcp-playwright/
[ex7]: 7-qa-agent/
[ex8]: 8-create-pull-request/
[ex9]: 9-cli-power-tools/
[foundry]: 8-foundry-agent/
[ex10]: 10-review/
[callout-student-plan-education]: https://github.com/education/students
