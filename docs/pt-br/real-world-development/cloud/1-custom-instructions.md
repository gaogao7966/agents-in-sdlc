---
title: "Exercício 1 - Instruções personalizadas (agente de nuvem)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lição anterior: Pré-requisitos][previous-lesson] · [Próxima lição: agente de nuvem do GitHub Copilot →][next-lesson]

O contexto é essencial ao trabalhar com IA generativa. Se uma tarefa precisar ser executada de uma maneira específica — ou houver informações contextuais que o Copilot deva conhecer — você deve garantir que esse contexto esteja acessível. Os [arquivos de instruções][instruction-files] são a forma de fornecer essa orientação, para que o Copilot entenda não apenas *o que* você quer que ele faça, mas *como* deseja que seja feito.

Neste exercício, você vai:

- explorar como contexto específico do projeto, diretrizes de programação e padrões de documentação chegam ao Copilot por meio de instruções personalizadas do repositório e arquivos de instruções com escopo por caminho;
- adicionar um novo padrão global do repositório em `.github/copilot-instructions.md`.

> [!NOTE]
> Ao contrário dos exercícios do VS Code e do CLI, aqui você não executará um prompt “antes/depois”. O agente de nuvem do Copilot trabalha de forma assíncrona em issues do GitHub, portanto o efeito é mais difícil de demonstrar lado a lado em tempo real. Você verá a influência do arquivo de instruções mais adiante neste workshop ao revisar as pull requests criadas pelo agente de nuvem.

## Arquivos de instruções

### Cenário

Como em toda boa equipe de desenvolvimento, a Tailspin Toys possui diretrizes e requisitos para suas práticas de desenvolvimento. Entre eles:

- a camada de dados sempre precisa de testes unitários;
- a UI deve usar modo escuro e uma aparência moderna;
- a documentação deve ser adicionada ao código na forma de comentários TSDoc;
- um bloco de comentários deve ser colocado no início de cada arquivo descrevendo sua finalidade.

Por meio dos arquivos de instruções, você garante que o Copilot tenha as informações corretas para executar as tarefas alinhadas às práticas destacadas.

### Instruções personalizadas

As instruções personalizadas permitem fornecer contexto e preferências ao Copilot, para que ele entenda melhor seu estilo de programação e seus requisitos. Esse recurso poderoso ajuda a direcionar o Copilot para sugestões e trechos de código mais relevantes. Você pode especificar convenções de codificação, bibliotecas e até os tipos de comentários que prefere incluir no código. As instruções podem valer para todo o repositório ou para tipos específicos de arquivos e contextos de tarefas.

Há dois tipos de arquivos de instruções:

- `.github/copilot-instructions.md`, um único arquivo enviado ao Copilot em **cada** solicitação feita ao repositório. Ele deve conter informações de nível de projeto relevantes para a maioria das solicitações do chat ou do CLI, como a pilha tecnológica, uma visão geral do que está sendo criado, práticas recomendadas e outras orientações globais;
- arquivos `.github/instructions/*.instructions.md`, criados para tarefas ou tipos de arquivo específicos. Use-os para fornecer diretrizes sobre linguagens como TypeScript ou Astro ou sobre tarefas como criar um componente de UI ou uma nova coleção de testes unitários.

> [!NOTE]
> Ao trabalhar no IDE, os arquivos de instruções são usados somente para geração de código no Copilot Chat — não para conclusão de código ou sugestões de próxima edição.
>
> O Copilot Chat, o Copilot CLI e o agente de nuvem do Copilot usam arquivos no nível do repositório e arquivos `*.instructions.md` com frontmatter `applyTo` ao gerar código.
>
> Por fim, o Copilot [admite arquivos de instruções com outros padrões][custom-instructions-support], incluindo arquivos `AGENTS.md` e `CLAUDE.md`.

### Práticas recomendadas para gerenciar arquivos de instruções

Uma discussão completa sobre como criar arquivos de instruções está além do escopo deste workshop. Porém, os exemplos fornecidos no projeto demonstram uma abordagem representativa. Em linhas gerais:

- mantenha `copilot-instructions.md` voltado a orientações de nível de projeto, como o que está sendo criado, a estrutura do projeto e padrões globais de programação;
- use arquivos `*.instructions.md` para instruções específicas de tipos de arquivo, como testes unitários, componentes Astro ou a camada de dados;
- use linguagem natural e mantenha as orientações claras; forneça exemplos do formato correto e incorreto do código.

Não existe uma única forma correta de criar arquivos de instruções, assim como não existe uma única forma correta de usar IA. Por experimentação, você descobrirá o que funciona melhor para o projeto.

> [!TIP]
> Todo projeto que usa GitHub Copilot deve ter uma coleção sólida de arquivos de instruções. Ao explorar os arquivos deste projeto, você verá tipos de tarefas diferentes, incluindo [atualizações de UI][ui-instructions] e [Astro][astro-instructions].
>
> O Copilot também pode ajudar a gerar arquivos de instruções. Cada interface faz isso de modo diferente — por exemplo, **Configure Chat → Generate Agent Instructions** no VS Code ou `/init` no Copilot CLI — e a lição correspondente indicará o caminho relevante.
>
> Procura modelos ou um ponto de partida? Explore [awesome-copilot][awesome-copilot], um repositório com arquivos de instruções, agentes personalizados e outros recursos.

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## Explore os arquivos de instruções personalizados deste projeto

Reserve um momento para ler os arquivos de instruções fornecidos pelo repositório: há um `copilot-instructions.md` central e uma coleção de arquivos `*.instructions.md` para várias tarefas. Abra-os no editor ou na interface web do GitHub.

1. Abra `.github/copilot-instructions.md`.
2. Explore o arquivo e observe a breve descrição do projeto, além de seções como **Agent notes**, **Code standards**, **Scripts** e **Repository Structure**. Em **Code standards**, observe a orientação aninhada para **GitHub Actions Workflows**. Essas informações se aplicam às interações com o Copilot.
3. Abra a pasta `.github/instructions` e navegue pelos arquivos. Observe que há instruções para arquivos Astro, a camada de dados Drizzle, testes e muito mais.
4. Abra `.github/instructions/unit-tests.instructions.md`. Observe o campo `applyTo` no início — ele define um glob relativo à raiz do repositório e determina a quais arquivos as instruções se aplicam. Aqui, qualquer arquivo de teste TypeScript, como `**/*.test.ts`, será correspondido.
5. Observe as instruções específicas para criar testes unitários neste projeto.
6. Por fim, abra `.github/instructions/drizzle.instructions.md` e role até o final. Observe os links para outros arquivos de instruções, como `unit-tests.instructions.md`, e para arquivos existentes do projeto. Isso permite dividir conjuntos maiores em arquivos menores e reutilizáveis e indicar ao Copilot quais exemplos seguir. Os caminhos são relativos ao arquivo de instruções, não à raiz do repositório.

> [!NOTE]
> A seção **Code formatting requirements** em `copilot-instructions.md` documenta os padrões de código do projeto, mas ainda não exige documentação no próprio código. Nas próximas etapas, você adicionará regras para comentários TSDoc e cabeçalhos de arquivo.

## Adicione um novo padrão ao repositório

O próximo passo é a única edição que você fará aqui: adicione uma regra global indicando que a documentação deve existir no código como comentários TSDoc e um cabeçalho de comentário no nível do arquivo. O agente de nuvem usará essa orientação ao trabalhar nas issues que você atribuir a ele posteriormente neste exercício.

Antes de editar, configure uma branch para trabalhar nela (o agente de nuvem lerá suas instruções a partir da branch configurada na issue, mas você deve confirmar a edição de forma organizada):

1. No terminal do codespace, crie e selecione uma nova branch:

   ```bash
   git checkout -b custom-instructions-cloud
   ```

Como destacado anteriormente, `.github/copilot-instructions.md` foi criado para fornecer ao Copilot informações de nível de projeto. Vamos garantir que os padrões de codificação estejam documentados para melhorar as sugestões de código.

1. Reabra `.github/copilot-instructions.md`.
2. Localize a seção **Code formatting requirements**, que deverá estar próxima da linha 27. Observe que ela documenta os padrões de codificação do projeto, mas ainda não contém uma regra de documentação no próprio código — por isso o helper gerado não tinha comentários.
3. Adicione as linhas Markdown a seguir logo abaixo dos padrões existentes para orientar o Copilot a incluir cabeçalhos de arquivo e comentários TSDoc:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. Salve `copilot-instructions.md`.

> [!TIP]
> Como você viu na lição anterior, os arquivos de instruções podem ser criados no nível do repositório (`.github/copilot-instructions.md`) para orientações globais ou como arquivos `*.instructions.md` para linguagens, tipos de arquivo ou tarefas específicas. O arquivo do repositório é o local adequado para padrões globais, como a regra de comentários que você acabou de adicionar.

## Confirme, envie e mescle a atualização das instruções

O agente de nuvem lê os arquivos de instruções da branch selecionada pela issue. Quando você atribuir uma issue ao Copilot no próximo exercício, o Copilot começará a partir da `main`; portanto, suas alterações devem chegar à `main`.

1. Prepare e confirme a alteração:

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. Envie a branch:

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. Abra uma pull request de `custom-instructions-cloud` para `main` no github.com e mescle-a. O agente de nuvem lerá essas instruções ao trabalhar nas issues atribuídas no próximo exercício.

> [!TIP]
> Se preferir trabalhar diretamente na `main` neste workshop, ignore a branch e confirme diretamente nela. A etapa da branch está aqui para que o workshop acompanhe o fluxo de um projeto real.

## Resumo e próximos passos

Você explorou como o Copilot obtém contexto dos arquivos de instruções deste projeto e adicionou um novo padrão global em `.github/copilot-instructions.md`. Você verá esse padrão aplicado nas pull requests criadas pelo agente de nuvem nas demais lições deste workshop.

Em seguida, você [atribuirá sua primeira issue ao agente de nuvem do Copilot][next-lesson].

## Recursos

- [Arquivos de instruções para personalização do GitHub Copilot][instruction-files]
- [Práticas recomendadas para criar instruções personalizadas][instructions-best-practices]
- [Cinco dicas para escrever instruções personalizadas melhores para o Copilot][copilot-instructions-five-tips]
- [Awesome Copilot — uma coleção de arquivos de instruções e outros recursos][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
