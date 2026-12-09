---
title: "Exercício 5 - Gerenciamento de agentes"
authors:
  - geektrainer
lastUpdated: 2026-09-16
---

Gerencie sessões de agentes para acompanhar o progresso, fornecer orientação e validar os resultados no VS Code.

## Monitore o trabalho

Revise:

- o plano apresentado pelo agente;
- os arquivos alterados;
- os comandos executados;
- os testes e verificações;
- os erros ou bloqueios.

Interrompa ou redirecione uma sessão quando ela sair do escopo ou aplicar alterações que não correspondam aos requisitos.

## Forneça orientação

Use mensagens específicas:

```plaintext
The implementation is out of scope. Keep changes limited to category and publisher filtering, update the tests, and run the project checks.
```

Confirme que o agente compreendeu a orientação antes de permitir que continue.

## Finalize a tarefa

1. Execute os testes relevantes.
2. Revise o diff completo.
3. Confirme que os critérios foram atendidos.
4. Teste a funcionalidade no navegador.
5. Confirme ou crie uma pull request somente após a revisão.

> [!IMPORTANT]
> Uma sessão pode continuar trabalhando em segundo plano. Feche-a somente depois de confirmar o estado do repositório e a persistência das alterações.
