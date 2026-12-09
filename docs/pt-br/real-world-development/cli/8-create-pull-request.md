---
title: "Lição 8 - Crie e mescle a PR do recurso"
description: "Revise juntas a filtragem, as instruções, a atualização da skill, o perfil de QA e os testes; depois, crie uma PR e use o Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Sua implementação de filtragem, as atualizações das instruções, a atualização da skill, o perfil de garantia de qualidade (QA) e os testes foram salvos em uma branch. Agora é hora de revisá-los juntos e abrir uma pull request. Você mesclou a pull request (PR) da classificação por estrelas manualmente; desta vez, permitirá que o **Agent Merge** gerencie o processo.

> [!NOTE]
> Normalmente, separaríamos o recurso, as atualizações das instruções, a atualização da skill e o agente de QA em algumas PRs. Para simplificar o workshop, você manteve todo o fluxo de filtragem e qualidade em uma conversa e branch, com todo esse trabalho incluído nesta PR.

Nesta lição, você vai:

- aprender o que é o Agent Merge e como ele automatiza o ciclo de vida da mesclagem;
- inspecionar a alteração completa do recurso e as evidências de verificação;
- criar a PR de filtragem;
- ativar o Agent Merge somente após a revisão e confirmar que a PR foi mesclada.

## Cenário

Ao longo do fluxo de filtragem, você usou o Copilot para planejar, implementar e verificar um recurso. Agora a Tailspin Toys deseja automatizar o restante do trabalho da PR, mantendo a autorização de mesclagem sob controle da pessoa desenvolvedora.

## Introdução ao Agent Merge

O **Agent Merge** automatiza o trabalho restante necessário para concluir uma pull request. Quando você o ativa, o Copilot trata os bloqueios da PR — corrigindo verificações de integração contínua (CI) com falha, respondendo a comentários de revisão e fazendo rebase quando necessário — e, depois, ativa a mesclagem automática do GitHub quando o repositório permitir.

Até aqui, você selecionou **Merge pull request** manualmente. O Agent Merge pode assumir essa responsabilidade. Revise o trabalho e decida que ele está pronto antes de ativar o Agent Merge.

## Use o Agent Merge para gerenciar a PR

Com todo o código criado, vamos revisá-lo em conjunto, criar a PR e permitir que o Agent Merge gerencie o restante do processo.

1. Volte ao Codespace.
2. Abra o diálogo de agentes digitando `/agent`.
3. Selecione **Default** na lista de opções e pressione <kbd>Enter</kbd>.
4. Crie uma nova PR usando o comando `/pr create`.
5. Ative o Agent Merge usando `/pr agentmerge`.
6. O Copilot acompanhará o processo de integração contínua da PR. Quando tudo tiver sido aprovado, ele realizará a mesclagem.
7. Confirme que aparece uma mensagem do Copilot semelhante a "PR #14 was squash-merged successfully."

> [!IMPORTANT]
> O Agent Merge não contorna aprovações obrigatórias, proteções de branch, filas de mesclagem, configurações do repositório ou permissões ausentes. Se estiver bloqueado, leia o motivo informado e conclua manualmente a mesclagem revisada, desde que seu repositório permita.

## Resumo e próximos passos

Você automatizou várias partes do processo de desenvolvimento, incluindo a geração de código, os testes e a validação, além do processo de pull request. Você:

- aprendeu o que é o Agent Merge e como ele automatiza o ciclo de vida da mesclagem;
- inspeccionou a alteração completa do recurso e as evidências de verificação;
- criou a PR de filtragem;
- ativou o Agent Merge somente após a revisão e confirmou que a PR foi mesclada.

Em seguida, você [explorará outros comandos de barra úteis do Copilot CLI][next-lesson] para contexto, modelos, compartilhamento e delegação opcional para a nuvem.

## Recursos

- [Gerencie pull requests com o Copilot CLI][manage-prs]
- [Referência de comandos do Copilot CLI][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
