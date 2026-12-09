---
title: "Exercício 5: Iterar sobre o trabalho do GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: Gerenciar agentes][previous-lesson] |
|:--|

## Revisando o trabalho

Neste laboratório, você trabalhou com o GitHub Copilot em várias tarefas voltadas à melhoria da experiência do usuário e à adição de funcionalidades. Pediu ao Copilot que adicionasse documentação ao código, criasse um recurso de jogos relacionados para a equipe de design e implementasse funcionalidades de acessibilidade, incluindo alternância de alto contraste e modo claro. Vamos explorar as alterações de código e, se necessário, enviar feedback ao Copilot para aprimorar o trabalho.

### Cenário

Como foi destacado várias vezes, os fundamentos de design de software e DevOps não mudam com a IA generativa. Sempre devemos revisar o código gerado e seguir o processo normal de DevOps. Com isso em mente, vamos revisar as sugestões do GitHub Copilot para criar documentação, o recurso de jogos relacionados e as funcionalidades de acessibilidade antes de solicitar revisão da equipe.

## Segurança e agente de nuvem do GitHub Copilot

Como o agente de nuvem executa tarefas de forma assíncrona e sem supervisão direta, algumas restrições de segurança foram implementadas:

- o Copilot tem acesso de leitura ao repositório e acesso de gravação somente à branch usada para o código;
- o agente de nuvem é executado dentro do GitHub Actions em um ambiente separado e temporário;
- qualquer workflow do GitHub Actions exige aprovação humana antes da execução;
- o [acesso a recursos externos é limitado por padrão][agent-firewall], inclusive servidores MCP.

## Revisando a documentação gerada

Comece explorando a primeira pull request (PR) gerada pelo agente de nuvem — a adição de documentação ao código. Você fará isso pela interface padrão de PR no GitHub.com.

> [!NOTE]
> Ao explorar a PR, você pode ver um aviso de que o GitHub Copilot foi bloqueado por um firewall. Isso é esperado, pois o Copilot tem acesso limitado a recursos externos por padrão, inclusive chamadas a servidores MCP externos. Se quiser, [personalize ou desative o firewall do agente de nuvem][agent-firewall].

1. Volte ao repositório no github.com.
2. Selecione **Pull Requests**.
3. Abra a PR com título semelhante a **Add missing documentation** ou outro título equivalente.

> [!NOTE]
> Se o Copilot ainda estiver trabalhando, a PR terá a marca **[WIP]**. Nesse caso, aguarde a conclusão. Pode levar alguns minutos.

4. Quando a PR estiver pronta, selecione a guia **Files changed** e revise as alterações.

   ![Guia Files changed](../../../_images/shared-pr-files-changed.png)

5. Explore o código atualizado, incluindo os novos comentários TSDoc e outras documentações. As alterações exatas podem variar.

   Ao revisar, procure comentários TSDoc, convenções de TypeScript e cabeçalhos de comentário. Eles vêm dos arquivos de instruções personalizados revisados no Exercício 2.

6. Depois de revisar as atualizações e confirmar que estão corretas, volte à guia **Conversation** e role até o final.
7. Verifique se alguns workflows aguardam aprovação.
8. Se workflows estiverem aguardando, selecione **Approve and run workflows**.

   ![Aprovar e executar workflows](../../../_images/shared-approve-workflows.png)

9. Os workflows serão adicionados à fila de verificações da PR. Se tudo estiver correto, as verificações do projeto serão aprovadas para a aplicação Astro única. Isso pode levar alguns minutos.

## Solicite alterações ao GitHub Copilot

Trabalhar com o Copilot em uma PR não é um processo unilateral. Você também pode marcar o Copilot em comentários, como faria com outras pessoas da equipe, na PR ou em comentários inline no código. O Copilot observará os comentários e iniciará outra sessão.

Ideias de solicitações de atualização:

- adicione cabeçalhos de comentário no início de cada arquivo com uma breve descrição de sua finalidade;
- adicione comentários TSDoc a arquivos TypeScript e Astro;
- crie um README descrevendo a estrutura da aplicação Astro.

1. Adicione um comentário solicitando uma alteração na documentação gerada e marque **@copilot**. Use uma das ideias acima ou outra sugestão.
2. Selecione **View Session** para acompanhar o trabalho. Observe o início de uma nova sessão.
3. Selecione **Back to pull request** para voltar à PR.

   ![Voltar à pull request](../../../_images/ex7-back-to-pr.png)

4. Depois que o Copilot concluir as alterações, haverá um novo commit na PR.
5. Selecione **Files changed** para revisar as alterações.

Continue iterando até ficar satisfeito. Depois, converta a PR de rascunho para pronta e mescle-a na branch principal.

![Converter PR em pronta](../../../_images/ex7-ready-for-review.png)

## Revise o recurso de jogos relacionados

Volte à PR criada pelo Copilot para resolver a issue sobre jogos relacionados na página de detalhes.

1. Retorne ao repositório no GitHub.com.
2. Selecione a guia **Pull Requests**.
3. Abra a PR cujo título seja semelhante a **Show related games on the game details page**.
4. Selecione **Files changed** e revise o código gerado.
5. Depois de confirmar as alterações, volte à guia **Conversation** e role até o final.
6. Verifique se workflows aguardam aprovação.
7. Se houver workflows aguardando, selecione **Approve and run workflows**.

   ![Aprovar e executar workflows](../../../_images/shared-approve-workflows.png)

8. Os workflows serão adicionados à fila de verificações. Se tudo estiver correto, as verificações serão aprovadas para a aplicação Astro.
9. **Opcional:** alterne para essa branch no Codespace para testar manualmente o recurso. Abra o terminal e execute:

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

O Copilot criou o recurso de jogos relacionados. Você pode trabalhar iterativamente com o agente para solicitar alterações, como ajustar o número de jogos exibidos ou garantir cabeçalhos de comentário e comentários TSDoc.

## Revise os recursos de acessibilidade

Por fim, revise os recursos de acessibilidade implementados com o agente personalizado. Esta PR deve incluir o modo de alto contraste atribuído no Exercício 3 e o modo claro solicitado no Exercício 4.

1. Volte ao repositório no GitHub.com.
2. Selecione **Pull Requests**.
3. Abra a PR com título semelhante a **Add high contrast mode to website**.

> [!NOTE]
> Se o Copilot ainda estiver trabalhando, a PR terá a marca **[WIP]**.

4. Selecione **Files changed** e revise o código.
5. Revise a implementação, especialmente:
   - os componentes de UI usados para alternar modos;
   - o uso de armazenamento local para persistir preferências;
   - as alterações CSS dos modos de alto contraste e claro;
   - atributos de acessibilidade, como rótulos ARIA e navegação por teclado;
   - código JavaScript/TypeScript responsável pela troca de modo.

6. Depois de revisar as alterações, volte à guia **Conversation**.
7. Verifique se workflows aguardam aprovação.
8. Se estiverem aguardando, selecione **Approve and run workflows**.

   ![Aprovar e executar workflows](../../../_images/shared-approve-workflows.png)

9. Aguarde as verificações. Depois, execute opcionalmente a aplicação no Codespace e teste os modos no navegador:

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

Observe como o agente de acessibilidade orientou o Copilot a seguir práticas recomendadas. Se encontrar uma preocupação de acessibilidade, marque **@copilot** em um comentário para solicitar atualizações.

## Exercício opcional — continue delegando

O agente de nuvem funciona melhor quando recebe itens reais do backlog. Algumas ideias:

- criar um formulário de interesse em apoio na página de detalhes do jogo;
- implementar paginação na lista de jogos;
- adicionar validação de entrada e tratamento de erro aos helpers de acesso a dados.

## Resumo

Você concluiu o workshop do agente de nuvem. Ao longo das lições, você:

- inspeccionou os arquivos de instruções personalizados;
- atribuiu issues ao agente de nuvem e acompanhou a configuração, o planejamento e a execução assíncrona;
- criou e usou um agente personalizado de acessibilidade;
- usou a página de agentes como centro de controle;
- revisou e iterou sobre pull requests, marcando `@copilot` e aprovando workflows.

## Revisão e próximos passos

Você concluiu o workshop do agente de nuvem. Os demais workshops complementam esta prática:

- [workshop do VS Code](../../vscode/), com modo agente do Copilot Chat e integração MCP;
- [workshop do CLI](../../cli/), com Plan, Autopilot, skills, QA, Playwright MCP e Agent Merge.

Em seu próprio repositório, tente:

- atribuir uma issue de refatoração ou cobertura de testes ao agente de nuvem;
- criar um agente personalizado para outra área;
- configurar `copilot-setup-steps.yml` para outra pilha tecnológica.

## Recursos

- [GitHub Copilot][github-copilot]
- [Sobre agentes do Copilot][copilot-agents]
- [Atribuir issues do GitHub ao Copilot][assign-issue]
- [Práticas recomendadas do workflow de configuração][cloud-agent-best-practices]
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
