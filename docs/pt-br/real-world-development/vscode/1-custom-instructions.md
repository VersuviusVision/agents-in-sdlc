---
title: "Exercício 1 - Instruções personalizadas (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Exercício anterior: Pré-requisitos][previous-lesson] · [Próximo exercício: Modo de agente →][next-lesson]

O contexto é fundamental ao trabalhar com IA generativa. Se uma tarefa precisar ser executada de uma forma específica ou houver informações gerais que o Copilot deva conhecer, você precisa garantir que esse contexto esteja acessível. Há várias maneiras de compartilhar contexto específico com o Copilot. Uma das principais são os [arquivos de instruções][instruction-files], usados para fornecer orientações sobre a geração de código.

Neste exercício, você vai:

- explorar como o contexto específico do projeto, as diretrizes de código e os padrões de documentação chegam ao Copilot por meio das instruções personalizadas do repositório e dos arquivos de instruções com escopo de caminho;
- gerar a primeira fatia de dados para filtragem, um auxiliar de editoras, com as instruções atuais;
- adicionar um novo padrão para todo o repositório em `.github/copilot-instructions.md`;
- executar novamente o mesmo prompt e observar o código gerado adotando o novo padrão;
- confirmar as alterações das instruções e da fatia de filtragem em `main` para que o Copilot possa usar as novas orientações no próximo exercício.

> [!CAUTION]
> O código gerado pode divergir de alguns padrões definidos. O Copilot não é determinístico. O objetivo deste exercício é observar a tendência de mudança após atualizar as instruções, não reproduzir exatamente o mesmo resultado caractere por caractere.

## Arquivos de instruções

### Cenário

Como toda boa equipe de desenvolvimento, a Tailspin Toys possui diretrizes e requisitos para suas práticas de desenvolvimento. Eles incluem:

- A camada de dados sempre precisa de testes de unidade.
- A interface deve usar modo escuro e uma aparência moderna.
- A documentação deve ser incluída no código como comentários de documentação TSDoc.
- Um bloco de comentários deve ser colocado no início de cada arquivo descrevendo sua finalidade.

Ao usar arquivos de instruções, você garante que o Copilot tenha as informações necessárias para executar as tarefas de acordo com essas práticas.

### Instruções personalizadas

As instruções personalizadas permitem fornecer contexto e preferências ao Copilot para que ele compreenda melhor seu estilo de programação e seus requisitos. Esse recurso ajuda a obter sugestões e blocos de código mais relevantes. Você pode especificar convenções de código preferidas, bibliotecas e até os tipos de comentários que deseja incluir. É possível criar instruções para todo o repositório ou para tipos específicos de arquivos.

Há dois tipos de arquivos de instruções:

- `.github/copilot-instructions.md`: um único arquivo enviado ao Copilot em todas as solicitações relacionadas ao repositório. Ele deve conter informações do projeto relevantes para a maioria das solicitações de chat ou CLI.
- `.github/instructions/*.instructions.md`: arquivos criados para tarefas ou tipos de arquivo específicos, como TypeScript, Astro ou testes de unidade.

> [!NOTE]
> Ao trabalhar no IDE, os arquivos de instruções são usados para geração de código no Copilot Chat, não para preenchimento automático ou sugestões de próxima edição.
>
> O Copilot Chat, o Copilot CLI e o agente na nuvem do Copilot usam arquivos no nível do repositório e arquivos `*.instructions.md` com frontmatter `applyTo`.
>
> Por fim, o Copilot [oferece suporte a instruções em outros padrões][custom-instructions-support], incluindo AGENTS.md e CLAUDE.md.

### Práticas recomendadas para gerenciar arquivos de instruções

Uma explicação completa sobre a criação de arquivos de instruções está além do escopo deste workshop. Os exemplos do projeto de demonstração mostram uma abordagem representativa:

- mantenha `copilot-instructions.md` concentrado em orientações do projeto, estrutura e padrões globais;
- use `*.instructions.md` para tipos de arquivo, tarefas ou linguagens específicas;
- use linguagem natural, mantenha as orientações claras e forneça exemplos do que fazer e do que evitar.

Não existe uma única maneira correta de criar arquivos de instruções. Por meio de experimentos, você descobrirá o que funciona melhor para seu projeto.

> [!TIP]
> Todo projeto que usa o GitHub Copilot deve ter uma coleção robusta de arquivos de instruções. Ao explorar este projeto, observe arquivos para vários tipos de tarefa, incluindo [atualizações de interface][ui-instructions] e [Astro][astro-instructions].
>
> O Copilot também pode ajudar a gerar arquivos de instruções. No VS Code, por exemplo, use **Configure Chat → Generate Agent Instructions**. Na CLI, use `/init`.
>
> Procura um ponto de partida? Explore o [awesome-copilot][awesome-copilot], um repositório de arquivos de instruções, agentes personalizados e outros recursos.

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## Explorar os arquivos de instruções personalizados deste projeto

Reserve um momento para ler os arquivos de instruções fornecidos pelo repositório: há um `copilot-instructions.md` principal e uma coleção de arquivos `*.instructions.md`.

1. Abra `.github/copilot-instructions.md`.
2. Observe a breve descrição do projeto e seções como **Agent notes**, **Code standards**, **Scripts** e **Repository Structure**.
3. Abra a pasta `.github/instructions`.
4. Abra `.github/instructions/unit-tests.instructions.md` e observe o campo `applyTo`, que determina quais arquivos correspondem às instruções.
5. Abra `.github/instructions/drizzle.instructions.md` e observe os links para outros arquivos de instruções e arquivos existentes no projeto.

> [!NOTE]
> A seção **Code formatting requirements** em `copilot-instructions.md` documenta os padrões do projeto, mas ainda não exige documentação no código. Nas próximas etapas, você adicionará regras para comentários TSDoc e cabeçalhos de arquivos.

## Criar uma branch para as alterações

Vamos seguir uma prática recomendada e criar uma branch para as alterações.

1. Retorne ao codespace do exercício anterior.
2. Abra um novo terminal pressionando <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
3. Crie e mude para uma nova branch:

   ```bash
   git checkout -b custom-instructions
   ```

## Usar o Copilot Chat antes de atualizar as instruções

> [!TIP]
> **Abrir o Copilot Chat**
>
> Antes de iniciar os exercícios abaixo, retorne ao codespace, abra o painel do Copilot Chat e selecione **New Chat**.

Para observar o impacto das instruções personalizadas, comece enviando um prompt com o arquivo atual em vigor. Depois, você o atualizará e reenviará o mesmo prompt.

1. Feche as abas abertas em exercícios anteriores para evitar contexto desnecessário.
2. Abra `src/lib/publishers.ts` para que o Copilot saiba onde o auxiliar deve ficar.
3. Selecione **Agent** no seletor de agentes da visualização Chat.

   ![Captura de tela mostrando o seletor de agentes](../../../_images/shared-chat-mode-selector.png)

4. Envie o seguinte prompt:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. O Copilot explorará o projeto e aplicará alterações no auxiliar e nos testes.
6. Observe que o auxiliar proposto é uma função tipada que recebe um cliente `db` como primeiro argumento e retorna uma matriz tipada de editoras, conforme as convenções da instrução Drizzle.
7. Observe que o código proposto não contém comentários TSDoc nem cabeçalho no nível do arquivo.

> [!CAUTION]
> Como o Copilot é probabilístico, ele pode adicionar comentários mesmo sem ser instruído. Nesse caso, a melhoria de consistência após a atualização das instruções continua sendo o ponto principal.

## Adicionar um novo padrão ao repositório

Como destacado anteriormente, `.github/copilot-instructions.md` fornece informações do projeto ao Copilot. Vamos garantir que os padrões de código estejam documentados.

1. Reabra `.github/copilot-instructions.md`.
2. Localize a seção **Code formatting requirements**, próxima da linha 27.
3. Adicione as seguintes linhas logo abaixo dos padrões existentes:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. Salve `copilot-instructions.md`.

> [!TIP]
> Os arquivos de instruções podem ser criados no nível do repositório para orientações globais ou em `*.instructions.md` para linguagens, tipos de arquivo ou tarefas específicas. O arquivo do repositório é o local adequado para padrões gerais do projeto.

## Executar novamente o prompt e observar a mudança

1. Retorne ao Copilot Chat e selecione **New Chat**.
2. Reabra `src/lib/publishers.ts`.
3. Envie o **mesmo prompt**:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. Observe que o arquivo agora começa com um bloco de comentários semelhante a:

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. Observe que a função agora inclui um comentário TSDoc semelhante a:

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

Você orientou o Copilot a seguir um novo padrão do projeto e aplicá-lo a código real que será usado no próximo exercício.

## Confirmar as instruções e enviar a branch

Os arquivos de instruções são ativos do repositório e seguem a mesma abordagem de controle de versão dos demais itens.

1. Abra um novo terminal pressionando <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
2. Confirme as alterações:

   ```bash
   git status
   ```

3. Prepare e confirme a atualização das instruções e os arquivos alterados pelo auxiliar:

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # Se git status mostrar outras atualizações, como testes, adicione esses arquivos também.
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. Envie a branch:

   ```bash
   git push -u origin custom-instructions
   ```

## Criar e integrar um pull request

Com a branch enviada, criaremos um pull request associado à issue de padrão de documentação. O Copilot pode fazer isso usando as ferramentas do GitHub já conectadas ao projeto.

> [!NOTE]
> Este é o primeiro exercício em que o Copilot age no GitHub em seu nome. O modelo já conecta as ferramentas do projeto. Na primeira utilização, o VS Code pode solicitar autenticação no GitHub.

1. Abra o Copilot Chat no codespace.
2. Pressione <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) para abrir o Copilot Chat e selecione **Agent**.
3. Peça ao Copilot que encontre a issue relacionada às instruções e crie um PR da branch atual:

   ```plaintext
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. O Copilot encontrará a issue e criará o PR.
5. Quando solicitado a **Allow** executar ações no GitHub, revise o comando e selecione **Allow**.
6. Depois que o PR estiver criado, peça que ele seja integrado e que sua branch local retorne a `main`:

   ```plaintext
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. Aprove as ações no GitHub e os comandos de terminal solicitados pelo Copilot.

Agora você criou e integrou um pull request com a ajuda do GitHub Copilot.

## Resumo e próximos passos

Você explorou como o Copilot obtém contexto dos arquivos de instruções e usou o Copilot Chat no VS Code para:

- enviar um prompt de geração de código e observar o resultado com as instruções existentes;
- adicionar um novo padrão para todo o repositório;
- executar novamente o mesmo prompt e observar o código adotando o padrão;
- confirmar a atualização das instruções e o auxiliar em `main`.

Em seguida, você colocará essas instruções em ação no [modo de agente][next-lesson] enquanto o Copilot adiciona um novo recurso ao código.

## Recursos

- [Arquivos de instruções para personalização do GitHub Copilot][instruction-files]
- [Práticas recomendadas para criar instruções personalizadas][instructions-best-practices]
- [5 dicas para escrever instruções melhores para o Copilot][copilot-instructions-five-tips]
- [Instruções personalizadas pessoais para o GitHub Copilot][personal-instructions]
- [Awesome Copilot — coleção de arquivos de instruções][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
[awesome-copilot]: https://github.com/github/awesome-copilot
