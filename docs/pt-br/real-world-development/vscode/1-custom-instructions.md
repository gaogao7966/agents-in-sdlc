---
title: "Exercício 1 - Instruções personalizadas"
description: "Explore instruções do repositório, adicione um padrão de documentação e aplique-o ao código de filtragem no VS Code."
authors:
  - geektrainer
lastUpdated: 2026-09-16
---

O contexto é essencial ao trabalhar com IA generativa. Os [arquivos de instruções][instruction-files] descrevem não apenas *o que* o código deve fazer, mas *como* ele deve ser estruturado. Neste exercício, você explorará instruções existentes, adicionará uma regra de documentação e aplicará essa orientação ao recurso de filtragem.

Nesta lição, você vai:

- explorar como instruções do repositório e arquivos com escopo por caminho chegam ao Copilot;
- atualizar o arquivo de instruções para garantir padrões de codificação;
- observar o impacto das instruções no código.

## Cenário

A Tailspin Toys possui diretrizes de desenvolvimento que incluem:

- comentários devem explicar intenção e decisões não óbvias;
- funções exportadas devem documentar finalidade, parâmetros e valor de retorno;
- componentes reutilizáveis devem documentar seus contratos de `Props`;
- formatação e lint existentes devem ser preservados.

## Arquivos de instruções

Há dois tipos principais:

- `.github/copilot-instructions.md`, enviado ao Copilot em todas as solicitações do repositório;
- `.github/instructions/*.instructions.md`, usado para linguagens, tipos de arquivo ou tarefas específicas.

> [!NOTE]
> Outros formatos podem variar conforme o ambiente. Consulte o suporte a [instruções personalizadas][custom-instructions-support].

## Explore os arquivos do projeto

1. Volte ao Codespace.
2. No editor dos Codespaces, abra `.github/copilot-instructions.md`.
3. Observe a descrição do projeto e as orientações de codificação.
4. Abra `.github/instructions` e examine os arquivos para Astro, Drizzle, testes e outros aspectos.
5. Abra `.github/instructions/unit-tests.instructions.md` e observe o campo `applyTo`.
6. Abra `.github/instructions/drizzle.instructions.md` e observe os links para outros arquivos e exemplos do projeto.

> [!NOTE]
> A seção **Code formatting requirements** documenta padrões de código, mas ainda não exige documentação no próprio código.

## Atualize as instruções da equipe

1. Em `.github/copilot-instructions.md`, localize a seção **Code formatting guidance**.
2. Adicione este item como última regra:

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

Salve o arquivo.

## Aplique a orientação atualizada

Use o Copilot Chat no modo agente para atualizar o código gerado e fazer o recurso seguir as novas regras.

1. Abra o Copilot Chat.
2. Selecione o modo agente.
3. Envie:

   ```plaintext
   We just updated our instructions and code guidance. Update the code you generated to match that guidance.
   ```

4. Revise o diff e confirme que os novos comentários TSDoc explicam corretamente o código.

## Resumo e próximos passos

Você explorou como o Copilot obtém contexto de arquivos de instruções e aplicou um novo padrão ao recurso.

Em seguida, use o [modo agente][next-lesson] para implementar e revisar alterações no VS Code.

## Recursos

- [Instruções personalizadas do GitHub Copilot][instruction-files]
- [Suporte a instruções personalizadas][custom-instructions-support]

[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[next-lesson]: ../2-agent-mode/
