---
title: "Exercício 2 - Modo agente"
authors:
  - geektrainer
lastUpdated: 2026-09-16
---

Neste exercício, você usará o modo agente do GitHub Copilot no VS Code para implementar uma funcionalidade a partir de uma issue.

## Cenário

A Tailspin Toys precisa adicionar filtragem ao catálogo. O backlog contém uma issue descrevendo os requisitos, mas detalhes como combinações de categoria e editora precisam ser definidos antes da implementação.

## Prepare o ambiente

1. Abra o repositório Tailspin Toys no VS Code ou em um Codespace.
2. Confirme que a branch `main` está atualizada.
3. Crie uma branch para o recurso:

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-vscode
   ```

4. Abra o Copilot Chat e selecione o modo agente.

## Defina o trabalho

Adicione a issue ao contexto. Abra a lista de issues no GitHub ou use o contexto disponível no chat e selecione a issue `Allow users to filter games by category and publisher`.

Envie um prompt claro:

```plaintext
Implement the filtering feature described in issue #7. Plan the change first, keep implementation scoped to the issue, add tests, and run the relevant checks.
```

O agente começará a explorar o repositório, analisar a issue e propor uma abordagem.

## Revise o plano

Antes de permitir que o agente altere o projeto, revise:

- os arquivos que serão modificados;
- os componentes usados pela lista de jogos;
- o comportamento combinado de filtros;
- os testes necessários;
- os comandos de validação.

Se houver decisões ambíguas, peça ao agente que use o comportamento definido pela issue e pelas regras do projeto.

## Implemente o recurso

Autorize o agente a aplicar as alterações. Ele pode:

- editar componentes Astro;
- atualizar helpers de acesso a dados;
- adicionar ou ajustar testes;
- executar comandos de compilação e teste.

Mantenha a solicitação focada no recurso. Não aprove alterações que tenham relação distante com a issue.

> [!IMPORTANT]
> Revisar o plano não significa aprová-lo automaticamente. Confirme o escopo e a correspondência com os requisitos.

## Revise as alterações

1. Abra a visualização de alterações no VS Code.
2. Inspecione cada arquivo alterado.
3. Confirme a filtragem por categoria e editora.
4. Confirme os estados de redefinição e de nenhum resultado.
5. Revise os testes adicionados.
6. Execute o aplicativo e teste o recurso no navegador.

## Valide no navegador

1. Inicie o servidor de desenvolvimento a partir do terminal:

   ```bash
   npm run dev
   ```

2. Abra o endereço informado pelo Astro.
3. Teste filtros individuais e combinações.
4. Confirme que os estados vazios são claros e acessíveis.
5. Pare o servidor após a validação.

## Resumo e próximos passos

Você usou o modo agente para analisar uma issue, planejar uma implementação, alterar o projeto e revisar o resultado. Continue para [MCP][next-lesson] para ampliar o contexto disponível ao agente.

[next-lesson]: ../3-mcp/
