---
title: "Exercício 1 - Instruções personalizadas (Agente na nuvem)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Exercício anterior: Pré-requisitos][previous-lesson] · [Próximo exercício: Agente na nuvem do Copilot →][next-lesson]

O contexto é fundamental ao trabalhar com IA generativa. Se uma tarefa precisar ser executada de uma forma específica ou houver informações gerais que o Copilot deva conhecer, você precisa garantir que esse contexto esteja acessível. Os [arquivos de instruções][instruction-files] são a maneira de fornecer essas orientações para que o Copilot compreenda não apenas *o que* você deseja que ele faça, mas também *como* fazê-lo.

Neste exercício, você vai:

- explorar como o contexto específico do projeto, as diretrizes de codificação e os padrões de documentação chegam ao Copilot por meio das instruções personalizadas do repositório e dos arquivos de instruções com escopo de caminho;
- adicionar um novo padrão para todo o repositório em `.github/copilot-instructions.md`.

> [!NOTE]
> Ao contrário dos percursos do VS Code e da CLI, aqui você não executará um prompt de *antes/depois*. O agente na nuvem do Copilot trabalha de forma assíncrona em issues do GitHub, portanto o impacto é mais difícil de demonstrar lado a lado em tempo real. Você verá a influência do arquivo de instruções mais adiante neste percurso ao revisar os pull requests produzidos pelo agente na nuvem.

## Arquivos de instruções

### Cenário

Como toda boa equipe de desenvolvimento, a Tailspin Toys possui um conjunto de diretrizes e requisitos para suas práticas de desenvolvimento. Elas incluem:

- A camada de dados sempre precisa de testes de unidade.
- A interface deve usar modo escuro e ter uma aparência moderna.
- A documentação deve ser incluída no código na forma de comentários de documentação TSDoc.
- Um bloco de comentários deve ser colocado no início de cada arquivo explicando sua finalidade.

Com arquivos de instruções, você garantirá que o Copilot tenha as informações necessárias para executar as tarefas de acordo com essas práticas.

### Instruções personalizadas

As instruções personalizadas permitem fornecer contexto e preferências ao Copilot para que ele compreenda melhor seu estilo de código e seus requisitos. Esse recurso é poderoso e ajuda a orientar o Copilot para obter sugestões e blocos de código mais relevantes. Você pode especificar convenções de código, bibliotecas e até os tipos de comentários preferidos. É possível criar instruções para todo o repositório ou para tipos específicos de arquivos, a fim de fornecer contexto em nível de tarefa.

Há dois tipos de arquivos de instruções:

- `.github/copilot-instructions.md`: um único arquivo de instruções enviado ao Copilot em **todas** as solicitações relacionadas ao repositório. Ele deve conter informações do projeto, como o contexto relevante para a maioria das solicitações enviadas ao Copilot pelo chat ou pela CLI. Isso pode incluir a pilha tecnológica utilizada, uma visão geral do que está sendo criado, práticas recomendadas e outras orientações gerais.
- Arquivos `.github/instructions/*.instructions.md`: podem ser criados para tarefas específicas ou tipos de arquivo. Use-os para fornecer orientações sobre linguagens específicas, como TypeScript ou Astro, ou sobre tarefas como criar um componente de interface ou um novo conjunto de testes de unidade.

> [!NOTE]
> Ao trabalhar no IDE, os arquivos de instruções são usados apenas para a geração de código no Copilot Chat, não para preenchimento automático nem para sugestões de próxima edição.
>
> O Copilot Chat, o Copilot CLI e o agente na nuvem do Copilot usam arquivos no nível do repositório e arquivos `*.instructions.md` com frontmatter `applyTo` ao gerar código.
>
> Por fim, o Copilot [oferece suporte a arquivos de instruções que seguem outros padrões][custom-instructions-support], incluindo arquivos AGENTS.md e CLAUDE.md.

### Práticas recomendadas para gerenciar arquivos de instruções

Uma conversa completa sobre a criação de arquivos de instruções está além do escopo deste workshop. Porém, os exemplos fornecidos no projeto de demonstração mostram uma abordagem representativa. Em alto nível:

- mantenha as instruções em `copilot-instructions.md` concentradas em orientações do projeto, como uma descrição do que está sendo criado, a estrutura do projeto e padrões globais de codificação;
- use arquivos `*.instructions.md` para fornecer instruções específicas de tipos de arquivo, como testes de unidade, componentes Astro ou camada de dados, ou de tarefas específicas;
- use linguagem natural e mantenha as orientações claras, com exemplos de como o código deve ou não deve ser escrito.

Não existe uma única maneira correta de criar arquivos de instruções, assim como não existe uma única maneira correta de usar IA. Por meio de experimentos, você descobrirá o que funciona melhor para seu projeto.

> [!TIP]
> Todo projeto que usa o GitHub Copilot deve ter uma coleção robusta de arquivos de instruções. Ao explorar os arquivos deste projeto, você encontrará arquivos para vários tipos de tarefas, incluindo [atualizações de interface][ui-instructions] e [Astro][astro-instructions].
>
> O Copilot também pode ajudar a gerar arquivos de instruções. Cada superfície apresenta essa opção de forma diferente, por exemplo, **Configure Chat → Generate Agent Instructions** no VS Code ou `/init` no Copilot CLI. O exercício correspondente indicará onde essa opção é relevante.
>
> Procura modelos ou um ponto de partida? Explore o [awesome-copilot][awesome-copilot], um repositório repleto de arquivos de instruções, agentes personalizados e outros recursos.

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## Explorar os arquivos de instruções personalizadas deste projeto

Reserve um momento para ler os arquivos de instruções fornecidos por este repositório: há um `copilot-instructions.md` principal e uma coleção de arquivos `*.instructions.md` para várias tarefas. Abra-os no editor ou na interface web do GitHub.

1. Abra `.github/copilot-instructions.md`.
2. Explore o arquivo, observando a breve descrição do projeto e seções como **Agent notes**, **Code standards**, **Scripts** e **Repository Structure**. Em **Code standards**, observe o conteúdo aninhado de **GitHub Actions Workflows**. Essas orientações se aplicam a todas as interações com o Copilot.
3. Abra a pasta `.github/instructions` e examine-a. Observe que há instruções para arquivos Astro, camada de dados Drizzle, testes e muito mais.
4. Abra `.github/instructions/unit-tests.instructions.md`. Observe o campo `applyTo` no início; ele define um glob relativo à raiz do repositório e determina a quais arquivos as instruções se aplicam. Aqui, qualquer arquivo de teste TypeScript, por exemplo, um que corresponda a `**/*.test.ts`, será incluído.
5. Observe as instruções específicas para criar testes de unidade deste projeto.
6. Por fim, abra `.github/instructions/drizzle.instructions.md` e vá até o final. Observe os links para outros arquivos de instruções, como `unit-tests.instructions.md`, e para arquivos existentes no projeto. Isso permite dividir conjuntos maiores de instruções em arquivos menores e reutilizáveis e indicar ao Copilot quais exemplos seguir ao gerar código. Os caminhos são relativos ao arquivo de instruções, não à raiz do repositório.

> [!NOTE]
> A seção **Code formatting requirements** em `copilot-instructions.md` documenta os padrões de código do projeto, mas ainda não exige documentação no código. Nas próximas etapas, você adicionará regras para comentários de documentação TSDoc e cabeçalhos de comentários de arquivo.

## Adicionar um novo padrão ao repositório

O próximo passo é a única edição que você fará aqui: adicione uma regra global que exija que a documentação fique no código como comentários de documentação TSDoc e como um cabeçalho de comentário no arquivo. O agente na nuvem seguirá essa regra ao trabalhar nas issues atribuídas a ele posteriormente neste percurso.

Antes da edição, configure uma branch para trabalhar nela. O agente na nuvem lerá suas instruções a partir de qualquer branch definida como alvo da issue, mas você fará o commit das alterações de forma organizada:

1. No terminal do codespace, crie e mude para uma nova branch:

   ```bash
   git checkout -b custom-instructions-cloud
   ```

Como destacado anteriormente, `.github/copilot-instructions.md` foi criado para fornecer informações do projeto ao Copilot. Vamos garantir que os padrões de código do repositório estejam documentados para melhorar as sugestões de código.

1. Reabra `.github/copilot-instructions.md`.
2. Localize a seção **Code formatting requirements**, que deve ficar próxima da linha 27. Observe que ela documenta os padrões de código do projeto, mas ainda não contém uma regra de documentação no código, razão pela qual o auxiliar gerado não tinha comentários de documentação.
3. Adicione as linhas Markdown a seguir logo abaixo dos padrões existentes para orientar o Copilot a incluir cabeçalhos de comentário no arquivo e comentários de documentação TSDoc:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. Salve `copilot-instructions.md`.

> [!TIP]
> Como vimos no exercício anterior, os arquivos de instruções podem ser criados no nível do repositório, como `.github/copilot-instructions.md`, para orientações globais, ou como arquivos `*.instructions.md` para linguagens, tipos de arquivo ou tarefas específicas. O arquivo no nível do repositório é o local adequado para padrões gerais do projeto, como a regra de comentários de documentação que você acabou de adicionar.

## Confirmar, enviar e integrar a atualização das instruções

O agente na nuvem lê os arquivos de instruções da branch definida como alvo da issue. Quando você atribuir uma issue ao Copilot no próximo exercício, o Copilot criará uma branch a partir de `main`; portanto, suas alterações nas instruções precisam chegar a `main` para serem reconhecidas pelo agente na nuvem.

1. Prepare e confirme o arquivo:

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. Envie a branch:

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. Abra um pull request de `custom-instructions-cloud` para `main` no github.com e faça o merge. O agente na nuvem lerá essas instruções ao trabalhar nas issues atribuídas no próximo exercício.

> [!TIP]
> Se preferir trabalhar diretamente em `main` neste workshop, você pode ignorar a branch e confirmar as alterações diretamente em `main`. A etapa da branch está aqui para reproduzir como você lidaria com isso em um projeto real.

## Resumo e próximos passos

Você explorou como o Copilot obtém contexto dos arquivos de instruções deste projeto e adicionou um novo padrão para todo o repositório em `.github/copilot-instructions.md`. Você verá esse padrão aplicado nos pull requests gerados pelo agente na nuvem ao longo deste percurso.

Em seguida, você [atribuirá sua primeira issue ao agente na nuvem do Copilot][next-lesson].

## Recursos

- [Arquivos de instruções para personalização do GitHub Copilot][instruction-files]
- [Práticas recomendadas para criar instruções personalizadas][instructions-best-practices]
- [5 dicas para escrever instruções personalizadas melhores para o Copilot][copilot-instructions-five-tips]
- [Awesome Copilot — uma coleção de arquivos de instruções e outros recursos][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot
[awesome-copilot]: https://github.com/github/awesome-copilot
