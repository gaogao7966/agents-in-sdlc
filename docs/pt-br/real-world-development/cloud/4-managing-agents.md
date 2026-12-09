---
title: "Exercício 4 - Monitorar e gerenciar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Nos últimos exercícios, você pediu ao agente de nuvem do Copilot que executasse três tarefas separadas voltadas à experiência do usuário e à adição de funcionalidades. Embora o agente seja criado para operar de forma assíncrona e autônoma, a capacidade de monitorar essas tarefas continua importante.

Há várias ferramentas disponíveis para gerenciar tarefas atribuídas ao agente de nuvem, incluindo a [página de agentes][agents-page] no GitHub.com. Nesse centro de controle, você pode ver todas as tarefas com pull requests abertas, examinar as operações realizadas e até direcionar uma sessão em andamento.

Nesta lição, você vai:

- explorar a página de agentes para monitorar tarefas do agente de nuvem;
- direcionar uma sessão em execução para solicitar funcionalidade adicional.

## Cenário

Depois de atribuir ao agente a criação de um modo de alto contraste, a equipe percebeu que seria oportuno adicionar também um modo claro. Como o trabalho já atualizava o estilo e adicionava um controle de alternância, parecia lógico incluir essa funcionalidade. Você deseja orientar o trabalho para que o agente adicione os dois modos.

## Revise as tarefas do agente de nuvem

Veja o estado atual de todas as tarefas atribuídas ao agente de nuvem.

1. Acesse a [página de agentes do Copilot](https://github.com/copilot/agents).
2. Observe a lista de tarefas no painel principal e no painel esquerdo. Você deverá ver as tarefas atribuídas ao Copilot, incluindo:
   - atualização da documentação da base de código;
   - geração de APIs para modificar jogos;
   - adição de um modo de alto contraste ao site.
3. Selecione uma das tarefas em execução. Revise as operações realizadas pelo Copilot, como:
   - selecionar o código do repositório;
   - criar o ambiente;
   - configurar servidores MCP;
   - executar etapas para concluir a tarefa.

> [!NOTE]
> As etapas exatas variam conforme o estado do trabalho e a abordagem adotada pelo Copilot.

4. Observe também o painel da pull request à direita. Ele permite ver a PR e os arquivos alterados para monitoramento adicional.

## Direcione o agente de nuvem

Agora que você viu as tarefas ativas, vamos pedir ao Copilot que inclua o modo claro enquanto trabalha no modo de alto contraste.

1. Selecione a sessão referente à adição do modo de alto contraste. O título exato varia conforme o nome usado pelo Copilot e o estado atual.

   ![Sessão de acessibilidade no centro de controle](../../../_images/ex6-accessibility-session.png)

2. Observe a sessão por alguns minutos até indicar que a configuração terminou e o trabalho começou.
3. Na caixa de diálogo **Steer active session while Copilot is working**, adicione o seguinte prompt:

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![Captura da tarefa do agente de nuvem com a caixa de diálogo de direção destacada](../../../_images/ex6-steer-cloud-agent-task.png)

4. Pressione <kbd>Enter</kbd> para enviar o prompt.
5. Observe o Copilot reconhecer o prompt e incorporá-lo ao fluxo.

## Deixe o Copilot trabalhar

Como antes, o Copilot continuará na tarefa atualizada e incorporará a nova solicitação ao fluxo depois de concluir a etapa em andamento.

Esse processo leva alguns minutos. Aproveite a pausa para refletir sobre os aprendizados desta atividade.

## Resumo e próximos passos

Esta lição apresentou a página de agentes do Copilot, seu centro de controle para monitorar e orientar tarefas do agente de nuvem. Nesse ambiente, você pode acompanhar tarefas ativas e concluídas, revisar o trabalho e redirecionar sessões em andamento.

Você explorou estes conceitos:

- uso do centro de controle para monitorar tarefas;
- redirecionamento de uma sessão em andamento para solicitar funcionalidade adicional.

Com o Copilot concluindo os recursos de acessibilidade, podemos agora [iterar sobre as pull requests criadas][next-lesson].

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
