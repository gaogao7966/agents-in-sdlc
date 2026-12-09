---
title: "Exercício 3 - MCP"
authors:
  - geektrainer
lastUpdated: 2026-09-16
---

Use o Model Context Protocol (MCP) para fornecer ao GitHub Copilot ferramentas e contexto adicionais no VS Code.

## O que é MCP?

MCP permite que agentes se comuniquem com ferramentas e serviços externos em tempo real. Um servidor MCP atua como ponte entre o agente e esses recursos.

## Configure um servidor

1. Abra a paleta de comandos no VS Code.
2. Localize os comandos relacionados a servidores MCP.
3. Adicione ou selecione o servidor necessário para o exercício.
4. Confirme que o servidor aparece como disponível no Copilot Chat.

## Use ferramentas MCP

Ao solicitar uma tarefa ao agente, permita que ele use as ferramentas necessárias e revise a entrada e a saída antes de aceitar alterações.

Por exemplo, um servidor de navegador pode:

- abrir o aplicativo;
- navegar pelas páginas;
- testar filtros;
- verificar estados visuais;
- capturar informações para o relatório.

> [!CAUTION]
> Servidores MCP são dependências externas. Antes de usá-los, revise o editor, a fonte e as implicações de segurança.

## Valide o recurso

Use o MCP para verificar o comportamento do recurso no navegador:

1. Inicie a aplicação.
2. Abra a página de jogos.
3. Teste filtragem por categoria e editora.
4. Confirme combinações e estados vazios.
5. Reporte resultados sem alterar o código.

## Próximos passos

Continue para [agentes personalizados][next-lesson].

[next-lesson]: ../4-custom-agents/
