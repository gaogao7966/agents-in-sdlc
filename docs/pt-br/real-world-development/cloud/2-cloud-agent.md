---
title: "Exercício 2 - Agente de nuvem do GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: Instruções personalizadas][previous-lesson] |
|:--|

Provavelmente poucas organizações não enfrentam dívida técnica. Isso pode incluir problemas de segurança não resolvidos, código legado que precisa ser atualizado ou solicitações de recursos que ficaram no backlog por falta de tempo. O agente de nuvem do GitHub Copilot foi criado para realizar tarefas como atualizar código e adicionar funcionalidades de forma autônoma. Depois que conclui o trabalho, o agente gera uma PR em rascunho pronta para revisão por uma pessoa desenvolvedora. Isso permite delegar tarefas repetitivas e acelerar o desenvolvimento, liberando pessoas desenvolvedoras para se concentrar em questões mais amplas.

Você explorará os seguintes pontos com o agente de nuvem:

- personalização do ambiente de geração de código;
- execução segura das operações;
- importância de issues claramente definidas;
- atribuição de issues ao Copilot.

## Cenários

A Tailspin Toys deseja resolver parte de sua dívida técnica. Os contratados que criaram a primeira versão do site deixaram a documentação em estado insatisfatório — ela está praticamente ausente. Como primeiro passo, a equipe deseja adicionar comentários TSDoc a todas as funções exportadas do aplicativo.

Além disso, a equipe de design quer melhorar a descoberta de jogos. Ela deseja que a página de detalhes de cada jogo mostre jogos relacionados — títulos da mesma categoria — para que as pessoas possam continuar navegando. Ainda não é necessário um recurso polido; a equipe quer algo utilizável para testes de aceitação da UX. Este é um bloqueio, mas há issues com prioridade maior no momento.

Esses são exemplos de tarefas que podem facilmente perder prioridade e são ideais para serem atribuídas ao agente de nuvem do Copilot. O agente pode trabalhá-las de forma assíncrona, permitindo que a pessoa desenvolvedora se concentre em outras tarefas e retorne para revisar o trabalho do Copilot e confirmar que está correto.

## Apresentando o agente de nuvem

O [agente de nuvem do GitHub Copilot](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) pode executar tarefas em segundo plano, de forma semelhante a uma pessoa desenvolvedora. Assim como no trabalho com uma pessoa, isso pode ser feito de várias maneiras, inclusive [atribuindo uma issue do GitHub ao Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions). Depois da atribuição, o Copilot criará uma pull request em rascunho para acompanhar o progresso, configurará um ambiente e começará a trabalhar na tarefa. Você pode acompanhar a sessão do Copilot enquanto ela estiver em execução ou depois de concluída. Quando estiver pronta para revisão, o Copilot marcará você na pull request.

## A importância de instruções bem definidas

Não há mágica no GitHub Copilot — você não pode eliminar o raciocínio necessário. Mesmo operações aparentemente simples ganham complexidade ao serem analisadas em detalhes, portanto [defina tarefas com cuidado para o agente de nuvem][cloud-agent-best-practices]. Trate-o como uma pessoa parceira de programação com IA: trabalhe por etapas, aprenda, experimente e adapte conforme avança. Os fundamentos do desenvolvimento de software não mudam com a IA generativa.

## Instruções personalizadas neste repositório

Os exercícios anteriores apresentaram instruções personalizadas e como elas orientam o Copilot. Se você já realizou a prática de instruções personalizadas, viu `.github/copilot-instructions.md` em ação; caso contrário, este é um bom momento para analisar rapidamente o arquivo. Antes de atribuir trabalho ao agente de nuvem, faça uma leitura somente dos arquivos já incluídos no repositório para observar seus efeitos posteriormente.

Abra os arquivos a seguir na interface web do GitHub do repositório ou em um codespace:

- `.github/copilot-instructions.md`: revise a seção **Code standards**, especialmente as expectativas para convenções de TypeScript e comentários TSDoc;
- `.github/instructions/unit-tests.instructions.md`: observe o frontmatter `applyTo`, que limita essas instruções a arquivos `**/*.test.ts`.

Quando você atribuir a issue `Code lacks documentation` ao agente de nuvem na próxima seção, observe a pull request resultante em busca de comentários TSDoc, convenções de TypeScript e cabeçalhos de comentário — eles vêm desses arquivos de instruções.

## Configurando o ambiente de desenvolvimento do agente de nuvem

Criar código, independentemente de quem o faça, normalmente exige um ambiente específico e scripts de configuração que garantam o estado adequado do projeto. O mesmo vale ao atribuir tarefas ao Copilot, que realiza o trabalho de forma semelhante a uma pessoa engenheira de software.

O agente de nuvem usa [GitHub Actions][github-actions] como ambiente. Você pode personalizá-lo criando um [workflow especial de configuração][setup-workflow], definido em `.github/workflows/copilot-setup-steps.yml`, para executar antes de o agente começar. Isso permite que ele acesse as ferramentas e dependências necessárias. O laboratório já o configurou para instalar Node.js, dependências do projeto, navegadores para testes ponta a ponta e o banco SQLite migrado e populado da aplicação Astro:

```yaml
name: "Copilot Setup Steps"

on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      - name: Set up the database
        run: npm run db:setup
```

O arquivo parece outro workflow do GitHub Actions, mas apresenta pontos importantes:

- contém um único job chamado `copilot-setup-steps`;
- o gatilho `workflow_dispatch` permite executar o workflow manualmente pela guia **Actions**, útil para testar o fluxo em vez de esperar o agente.

## Adicionando documentação

Embora todos reconheçam a importância da documentação, muitos projetos têm informações desatualizadas ou não têm documentação alguma. Esse tipo de dívida técnica costuma não ser resolvido, reduzindo a produtividade e dificultando a manutenção ou a entrada de pessoas desenvolvedoras novas. Felizmente, o Copilot é eficiente na criação de documentação, e esta issue é adequada para o agente de nuvem.

1. Acesse o repositório no github.com em uma nova guia do navegador.
2. Selecione a guia **Issues**.
3. Selecione **New issue**.
4. Selecione **Blank issue**.
5. Defina o título como `Code lacks documentation`.
6. Defina a descrição como:

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

7. Selecione **Create**.
8. À direita, selecione **Assign to Copilot**.

   ![Atribuindo o Copilot a uma issue](../../../_images/shared-assign-copilot.png)

9. Selecione **Assign**.

   ![Detalhes da atribuição ao Copilot](../../../_images/ex4-assign-copilot-details.png)

10. Selecione a guia **Pull Requests**.
11. Abra a nova pull request, cujo título será semelhante a `[WIP]: Code lacks documentation`. Se não aparecer imediatamente, aguarde alguns minutos e atualize a página.
12. Depois de alguns minutos, o Copilot terá criado uma lista de tarefas.

> [!NOTE]
> Pode levar vários minutos para a lista de tarefas aparecer na PR. Nesse intervalo, o Copilot cria o ambiente, analisa o projeto e determina a melhor abordagem.

13. Revise a lista e as tarefas.
14. Role pelo histórico da pull request até ver uma atualização indicando que o Copilot começou a trabalhar.
15. Selecione **View session**.

   ![Visualização da sessão do Copilot](../../../_images/ex4-view-session.png)

> [!CAUTION]
> Pode ser necessário atualizar a janela para ver o indicador atualizado.

16. Observe que é possível percorrer a sessão ativa e acompanhar como o Copilot explora o código, entende o estado, pausa para planejar e cria código.

Esse processo pode levar vários minutos. Um dos principais objetivos do agente de nuvem é permitir que ele trabalhe de forma assíncrona, liberando você para outras tarefas. Aproveitaremos esse recurso atribuindo outra tarefa ao agente e depois criando recursos no aplicativo.

## Adicione uma seção de jogos relacionados à página de detalhes

Uma das maiores vantagens do agente de nuvem é dividir o trabalho: você pode cuidar de uma tarefa enquanto ele cuida de outra. Vamos atribuir a seção de jogos relacionados à equipe de design.

1. Volte ao repositório no github.com.
2. Selecione a guia **Issues**.
3. Selecione **New issue**.
4. Selecione **Blank issue**.
5. Defina o título como `Show related games on the game details page`.
6. Defina a descrição como:

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

7. Selecione **Create**.
8. À direita, selecione **Assign to Copilot**.

   ![Atribuindo o Copilot a uma issue](../../../_images/shared-assign-copilot.png)

9. Selecione **Assign**.

Pouco depois, você verá um conjunto de 👀 no primeiro comentário da issue, indicando que o Copilot está trabalhando nela.

![O Copilot usa o emoji de olhos para indicar que está trabalhando na issue](../../../_images/ex4-issue-eyes-emoji.png)

Agora o Copilot trabalha diligentemente em sua segunda solicitação. O agente de nuvem se comporta de forma semelhante a uma pessoa engenheira de software: não é necessário monitorá-lo continuamente, apenas revisar o trabalho concluído. Vamos criar e usar agentes personalizados.

## Resumo e próximos passos

Esta lição apresentou o [agente de nuvem do GitHub Copilot][copilot-agents]. Com ele, você pode atribuir issues ao Copilot para execução assíncrona, resolver dívida técnica, criar novos recursos ou migrar código entre frameworks.

Você explorou estes conceitos:

- personalização do ambiente de geração de código;
- execução segura das operações;
- importância de issues claramente definidas;
- atribuição de issues ao Copilot.

Com o agente trabalhando em segundo plano, podemos criar e usar agentes personalizados. [O agente de nuvem também pode usar servidores MCP][cloud-agent-mcp] e dispõe das instruções personalizadas exploradas anteriormente.

## Recursos

- [Sobre o agente de nuvem do Copilot][copilot-agents]
- [Atribuição de issues do GitHub ao Copilot][assign-issue]
- [Práticas recomendadas do workflow de configuração do agente de nuvem][cloud-agent-best-practices]

| [Próxima lição: Agentes personalizados →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
