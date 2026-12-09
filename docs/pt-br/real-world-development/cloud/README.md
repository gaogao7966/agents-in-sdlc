---
slug: pt-br/real-world-development/cloud
title: "GitHub Copilot — agente de nuvem"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

O **[GitHub Copilot — agente de nuvem](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent)** permite que o GitHub Copilot trabalhe de forma assíncrona na nuvem. Você atribui trabalho no GitHub e o agente de nuvem o seleciona em segundo plano — explorando o repositório, fazendo alterações e abrindo uma pull request — enquanto você fica livre para realizar outras atividades.

Nos exercícios, você adicionará instruções personalizadas que o agente de nuvem seguirá, atribuirá uma issue do GitHub e permitirá que ele implemente o trabalho. Você revisará o trabalho, usará agentes personalizados para orientar sua abordagem, monitorará e dirigirá sessões no painel de agentes e concluirá revisando as pull requests e iterando sobre os resultados.

## Exercícios

| Exercício | Tópico | Descrição |
|----------|-------|-------------|
| [0. Pré-requisitos][ex0] | Configuração | Crie seu repositório e codespace |
| [1. Instruções personalizadas][ex1] | Contexto | Adicione instruções que o agente de nuvem seguirá |
| [2. Agente de nuvem][ex2] | Agente assíncrono | Atribua issues ao agente de nuvem |
| [3. Agentes personalizados][ex3] | Agentes especializados | Revise e use agentes personalizados |
| [4. Gerenciamento de agentes][ex4] | Monitoramento | Monitore e direcione sessões de agentes |
| [5. Iteração][ex5] | Revisão | Revise PRs, itere sobre o trabalho do Copilot e escolha os próximos passos |

## Pré-requisitos

Antes de participar deste workshop, confirme se você tem:

- [ ] Uma conta do GitHub com um plano ativo **Copilot Student, Pro, Pro+, Business ou Enterprise**
- [ ] O agente de nuvem do Copilot ativado para sua conta ou organização

> [!TIP]
> Não tem um plano pago? Pessoas estudantes verificadas podem obter o GitHub Copilot gratuitamente pelo **[GitHub Education][callout-student-plan-education]**. O plano **Copilot Student** inclui os recursos de agente, MCP, revisão de código e Copilot CLI usados neste workshop, permitindo concluir todo o exercício com ele.

[callout-student-plan-education]: https://github.com/education/students

> [!NOTE]
> O agente de nuvem está disponível nos planos **Copilot Student, Pro, Pro+, Business e Enterprise** — todos, exceto o Copilot Free. No Copilot Business ou Enterprise, uma pessoa administradora deve ativá-lo para sua organização.

> [!NOTE]
> MCP não é abordado neste exercício. Para explorar servidores MCP com o Copilot, consulte o [exercício do CLI](../cli/) ou o [exercício do VS Code](../vscode/).

## Comece

**[Comece com o Exercício 0: Pré-requisitos →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-cloud-agent/
[ex3]: 3-custom-agents/
[ex4]: 4-managing-agents/
[ex5]: 5-iterating/
