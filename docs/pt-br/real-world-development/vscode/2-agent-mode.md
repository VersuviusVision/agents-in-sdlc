---
title: "Exercício 2 - Adicionar novas funcionalidades com o modo de agente do Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Até as menores atualizações em um aplicativo normalmente exigem alterações em vários arquivos e operações como a execução de testes. Como pessoa desenvolvedora, seu fluxo envolve localizar todos os arquivos necessários, fazer alterações, executar testes, depurar, descobrir qual arquivo ficou de fora, fazer outra atualização e assim por diante.

É aí que entra o modo de agente do Copilot.

O modo de agente foi criado para agir de forma mais autônoma no IDE. Ele funciona de maneira semelhante à de uma pessoa desenvolvedora: começa explorando a estrutura do projeto, realiza as alterações necessárias, executa tarefas como testes e corrige automaticamente os problemas encontrados. Vamos explorar como usar o modo de agente para introduzir novas funcionalidades no site.

> [!NOTE]
> Embora os nomes sejam semelhantes, o modo de agente e o agente na nuvem foram criados para experiências diferentes. O modo de agente executa tarefas no IDE, permitindo ciclos rápidos de feedback e interação. O agente na nuvem funciona como uma pessoa parceira de programação assíncrona, atuando como membro da equipe e interagindo por issues e pull requests.

Neste exercício, você aprenderá como:

- o modo de agente do Copilot explora o projeto, identifica arquivos relevantes e faz alterações coordenadas;
- o modo de agente implementa novos recursos na interface e na camada de dados;
- revisar alterações e testes gerados pelo modo de agente antes de integrá-los ao código.

## Cenário

À medida que a lista de jogos cresce, você deseja permitir que as pessoas filtrem por categoria e editora. No exercício anterior, você já adicionou um auxiliar de editoras e agora concluirá a camada de dados, a interface e os testes restantes com o modo de agente.

## Executar o site da Tailspin Toys

Antes de fazer alterações, vamos explorar o site para entender sua funcionalidade atual.

O site é uma plataforma de financiamento coletivo para jogos de tabuleiro com temática de desenvolvimento. Ele permite listar jogos e mostrar seus detalhes. O site é um único aplicativo Astro que renderiza páginas como HTML estático no momento do build. As páginas consultam diretamente um banco SQLite local no frontmatter por meio do Drizzle ORM, sem uma API de backend separada ou framework de interface no cliente. Auxiliares reutilizáveis de acesso a dados ficam em `src/lib/`, e toda interatividade é adicionada por um pequeno bloco Astro `<script>` com APIs DOM padrão.

### Iniciar o site

Para facilitar a execução, há uma tarefa `npm run dev` que inicia o servidor de desenvolvimento Astro único.

1. Retorne ao codespace. Após o exercício anterior, você deverá estar novamente em `main`.
2. Abra um novo terminal no codespace pressionando <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
3. Crie e mude para uma nova branch para o trabalho de filtragem:

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. Execute o comando:

   ```bash
   npm run dev
   ```

   Quando o servidor estiver pronto, você verá um banner indicando a URL:

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> Se um diálogo solicitar a abertura do navegador em `http://localhost:4321`, feche-o selecionando **x**.

5. Abra o site mantendo <kbd>Command</kbd> (Mac) ou <kbd>Ctrl</kbd> (Windows/Linux) pressionado e selecionando o endereço `http://localhost:4321` no terminal.

> [!NOTE]
> Em um codespace, selecionar o link da URL local no terminal abrirá automaticamente `https://<nome-do-seu-codespace>-4321.app.github.dev/`, um túnel privado para o codespace que hospeda o servidor.

### Explorar o site

Com o site em execução, explore suas funcionalidades. Os principais recursos são:

- **Home Page**: mostra uma lista de jogos de tabuleiro com título, imagens e descrições.
- **Game Details Page**: ao selecionar um jogo, abre uma página de detalhes com título, descrição, editora e categoria.

## Explorar a lista de pendências com o Copilot

> [!TIP]
> **Abrir o Copilot Chat**
>
> Antes de iniciar os exercícios abaixo, retorne ao codespace, abra o painel do Copilot Chat e selecione **New Chat**.

A implementação inicial funciona, mas queremos aprimorá-la com novos recursos. Vamos começar revisando a lista de pendências. Ao configurar o projeto a partir do modelo, as issues foram criadas automaticamente. Peça ao GitHub Copilot que mostre esses itens.

1. Selecione **Agent** no seletor de agentes da visualização Chat.

   ![Captura de tela mostrando o seletor de agentes](../../../_images/shared-chat-mode-selector.png)

2. Selecione **Claude Sonnet 4.5** na lista de modelos.

> [!CAUTION]
> Os autores deste workshop não indicam preferência por um modelo específico. Ao criar o workshop, usamos Claude Sonnet 4.5 e, por isso, incluímos essa opção nas instruções. Esperamos que as sugestões sejam relativamente consistentes para garantir uma boa experiência. Como os LLMs são probabilísticos, os resultados podem diferir do indicado. Isso é normal.

> [!NOTE]
> Devido à natureza probabilística dos LLMs, o Copilot pode usar um comando MCP diferente, mas ainda deverá concluir a tarefa.

3. Pergunte ao Copilot sobre a lista de pendências enviando o prompt:

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. Selecione **Continue** para executar o comando e listar todas as issues.
5. Revise a lista gerada.

Observe como o Copilot prioriza os itens com base no que considera mais útil para a pessoa usuária.

## Revisar os arquivos de instruções

Antes de executar o agente para gerar código, revise os arquivos de instruções que fornecerão contexto ao Copilot. Você usará o arquivo [interface do usuário (UI)](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md), que contém orientações para adicionar funcionalidades ao site.

1. No codespace, abra `.github/instructions/ui.instructions.md`.
2. Observe as orientações gerais:
   - visão geral da arquitetura;
   - princípios de design de componentes, testabilidade e acessibilidade;
   - links para instruções específicas de tipos de arquivo, incluindo Astro, Tailwind CSS e Drizzle.

> [!TIP]
> Os arquivos de instruções podem referenciar outros arquivos e arquivos do projeto. Os caminhos são relativos ao arquivo de instruções, permitindo reutilização e divisão de orientações complexas em partes menores.

## Implementar a funcionalidade de filtragem

Para concluir a filtragem, são necessárias pelo menos três alterações no aplicativo:

- adicionar ou aprimorar a lógica restante na camada de dados (`src/lib/`);
- adicionar ou atualizar testes do comportamento de filtragem;
- atualizar a página de listagem de jogos para introduzir a interface de filtragem.

Além disso, os testes precisam ser executados e passar antes da integração. O modo de agente pode executar essas tarefas.

1. Continue na conversa atual ou selecione **New Chat**.
2. Selecione **Add Context**, depois **Instructions** e, por fim, `ui`.

   ![Captura de tela mostrando a seleção do arquivo de instruções UI](../../../_images/ex3-select-instructions-file.png)

3. Confirme que **Agent** continua selecionado.

   ![Captura de tela mostrando o seletor de agentes](../../../_images/shared-chat-mode-selector.png)

4. Confirme que **Claude Sonnet 4.5** continua selecionado.
5. Peça ao Copilot que implemente o recurso com base na issue relacionada:

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Observe o Copilot explorar o projeto e localizar arquivos da funcionalidade, incluindo auxiliares da camada de dados, interface e testes. Depois, ele modificará os arquivos e executará os testes.

   ![Captura de tela mostrando o Copilot explorando arquivos do projeto](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> O Copilot pode explorar arquivos, modificá-los e executar testes por alguns minutos. Durante o processo, poderão aparecer os controles **Keep** e **Undo** no editor. Ao terminar, você poderá aplicar ou reverter todas as alterações.

7. Quando solicitado pelo Copilot, selecione **Continue** para executar os testes.

   ![Captura de tela mostrando o diálogo de confirmação para executar testes](../../../_images/ex3-agent-mode-run-tests.png)

8. Pode haver pausas e testes com falha. Isso é normal. O Copilot alterna entre gerar código e executar testes até concluir a tarefa sem erros.

   ![Captura de tela mostrando uma sessão completa do modo de agente](../../../_images/ex3-agent-mode-proposed-changes.png)

9. Explore o código gerado em busca de possíveis problemas.

> [!CAUTION]
> Sempre revise o código gerado pelo Copilot ou por qualquer ferramenta de IA.

10. Retorne ao navegador com o site em execução e explore o novo recurso.
11. Depois de confirmar que tudo funciona e revisar o código, selecione **Keep** na janela do Copilot Chat.

## Resumo e próximos passos

Parabéns. Neste exercício, você explorou como usar o modo de agente do GitHub Copilot para adicionar novas funcionalidades ao site da Tailspin Toys. Você aprendeu como:

- o modo de agente implementa recursos na interface e na camada de dados;
- o modo de agente explora o projeto, identifica arquivos relevantes e faz alterações coordenadas;
- revisar alterações e testes antes da integração.

Agora [teste seu recurso com o servidor MCP do Playwright][next-lesson] e abra um pull request.

### Exercício opcional — implementar paginação

À medida que a lista de jogos cresce, será necessário habilitar paginação. Usando o que aprendeu, peça ao Copilot para implementar paginação. Considere:

- seguir as práticas existentes e usar os arquivos de instruções;
- decidir como a paginação será implementada e se a pessoa usuária poderá escolher o tamanho da página;
- fornecer orientação suficiente no prompt;
- iterar com o GitHub Copilot, solicitar alterações e fornecer contexto, conforme o fluxo normal de trabalho.

## Recursos

- [Modos Ask, Edit e Agent do Copilot: diferenças e usos][choose-mode]
- [Modo de agente no VS Code][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
