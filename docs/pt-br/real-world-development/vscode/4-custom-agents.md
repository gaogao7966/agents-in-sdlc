---
title: "Exercício 4 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-09-16
---

Agentes personalizados permitem definir funções especializadas para tarefas específicas no GitHub Copilot.

## O que é um agente personalizado?

Um agente personalizado é descrito em um arquivo Markdown na pasta `.github/agents`. Ele pode definir:

- objetivo e responsabilidade;
- instruções e padrões;
- ferramentas disponíveis;
- limites do trabalho.

O frontmatter deve incluir pelo menos `name` e `description`.

## Crie um agente

1. Abra ou crie `.github/agents/accessibility.md`.
2. Defina uma responsabilidade clara, como revisar o site quanto à acessibilidade.
3. Inclua requisitos de contraste, navegação por teclado, rótulos ARIA e testes.
4. Mantenha o agente restrito à área de responsabilidade.

Exemplo de instrução:

```markdown
Review user interface changes against WCAG guidance. Do not change implementation code unless explicitly asked. Report findings with evidence and severity.
```

## Use o agente

1. Abra o Copilot Chat.
2. Selecione o agente personalizado.
3. Solicite uma revisão específica.
4. Revise o relatório antes de aplicar alterações.

> [!IMPORTANT]
> Um agente personalizado não substitui revisão humana ou testes. Valide todas as descobertas.

## Próximos passos

Continue para [gerenciamento de agentes][next-lesson].

[next-lesson]: ../5-managing-agents/
