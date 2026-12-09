---
title: "Exercício 3 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## O que são agentes personalizados?

Os [agentes personalizados][custom-agents-concept] no GitHub Copilot permitem criar assistentes de IA especializados para tarefas ou áreas específicas do fluxo de desenvolvimento. Ao defini-los por arquivos Markdown na pasta `.github/agents` do repositório, você fornece ao Copilot instruções focadas, práticas recomendadas, padrões de codificação e conhecimento específico do domínio. As equipes podem codificar sua expertise em agentes reutilizáveis — um agente de acessibilidade que aplica [WCAG][wcag], um agente de segurança que segue práticas de codificação segura ou um agente de testes que mantém padrões consistentes.

Os agentes personalizados são definidos por arquivos Markdown em `.github/agents` do projeto ou globalmente em `~/.copilot/agents`. Cada arquivo possui frontmatter YAML com, pelo menos, `name` e `description`, seguido por um prompt Markdown que define o comportamento, a expertise e as instruções do agente.

### Agentes personalizados em comparação com skills de agente

Há alguma sobreposição lógica entre agentes personalizados e [skills de agente][agent-skills-concept]. Ambos são definidos principalmente por arquivos Markdown e instruem uma IA a executar operações. A separação mais clara é esta: um **agente personalizado** é o trabalhador e as **skills** são ferramentas.

Agentes personalizados têm sua própria janela de contexto e foram criados para orquestrar skills — e até outros agentes — ao executar o trabalho. Neste laboratório, o agente personalizado de acessibilidade revisa e atualiza o site conforme as diretrizes de acessibilidade; nesse trabalho, ele pode chamar skills como uma skill de fluxo de pull request ou outra que executa e gerencia testes.

> [!NOTE]
> Não existe uma única forma “correta” de criar um agente personalizado. Como em toda aplicação de IA, teste e itere para descobrir o que funciona nos ambientes e cenários usados.

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

Você explorará os seguintes pontos com agentes personalizados:

- como os agentes personalizados são definidos;
- atribuição de uma tarefa a um agente personalizado.

## Cenário

A Tailspin Toys deseja garantir que a plataforma de financiamento coletivo seja acessível a todas as pessoas, independentemente de limitações ou preferências visuais. Comentários recentes de usuários destacaram que algumas pessoas consideram o tema escuro atual difícil de ler devido ao contraste insuficiente entre texto e fundo. Para resolver essa preocupação, a equipe de design solicitou um modo de alto contraste que possa ser ativado e desativado.

Como a acessibilidade é crítica, você quer garantir uma implementação rápida. Usará um agente personalizado para gerar a funcionalidade.

## Revise o agente personalizado de acessibilidade

Já existe um agente personalizado de acessibilidade criado para você. Vamos revisar seu conteúdo para entender como ele orientará o Copilot.

Volte ao codespace e revise o arquivo:

1. Abra `.github/agents/accessibility.md`.
2. Observe o frontmatter YAML com os campos `name` e `description`.

> [!CAUTION]
> Os campos `name` e `description` no frontmatter são obrigatórios para agentes personalizados.

3. Em seguida, examine as seções seguintes, que destacam:
   - responsabilidades essenciais ao gerar código para um site acessível;
   - práticas recomendadas de acessibilidade;
   - exemplos de HTML, CSS e JavaScript;
   - uma lista de armadilhas e erros comuns.

## Crie e atribua uma issue

O Centro de controle é o local central para trabalhar com todos os agentes do ambiente. Você pode atribuir tarefas ao agente de nuvem do Copilot, monitorá-las e redirecioná-las ou fornecer orientação adicional. Vamos começar atribuindo uma tarefa para criar o modo de alto contraste.

1. Acesse o repositório.
2. Selecione a guia Issues.
3. Selecione **New issue**.
4. Selecione **Blank issue**.
5. Defina o título como `Add high contrast mode to website`.
6. Defina a descrição como:

   ```plaintext
   We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
   ```

7. Selecione **Create**.
8. À direita, selecione **Assign to Copilot**.
9. Selecione **Accessibility agent** na lista de agentes personalizados.

   ![Captura de tela da atribuição ao agente de nuvem com o agente personalizado e o agente de acessibilidade destacados](../../../_images/ex5-select-custom-agent.png)

10. Selecione **Assign**.
11. O Copilot começará a trabalhar na tarefa em segundo plano.

## Resumo e próximos passos

Esta lição apresentou os [agentes personalizados][custom-agents] no GitHub Copilot, assistentes de IA especializados em tarefas e áreas específicas. Com agentes personalizados, você pode codificar a expertise e os padrões da equipe em agentes reutilizáveis que orientam o Copilot a executar determinados tipos de trabalho com mais eficácia.

Você explorou estes conceitos:

- como agentes personalizados são definidos;
- como atribuir uma tarefa a um agente personalizado.

Com o Copilot implementando o modo de alto contraste, podemos agora [monitorar e direcionar a sessão do agente][next-lesson] pelo Centro de controle.

## Recursos

- [Sobre agentes personalizados][custom-agents]
- [Preparação para usar agentes personalizados em sua organização][org-custom-agents]
- [Preparação para usar agentes personalizados em sua empresa][enterprise-custom-agents]

---

| [← Lição anterior: agente de nuvem do GitHub Copilot][previous-lesson] | [Próxima lição: Monitorar e gerenciar agentes →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
