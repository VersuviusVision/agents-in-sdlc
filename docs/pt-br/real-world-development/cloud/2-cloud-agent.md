---
title: "Exercício 2 - Agente na nuvem do GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Exercício anterior: Instruções personalizadas][previous-lesson] |
|:--|

Provavelmente, poucas organizações, ou nenhuma, não tenham dificuldades com dívida técnica. Isso pode incluir problemas de segurança não resolvidos, código legado que precisa ser atualizado ou solicitações de recursos abandonadas na lista de pendências por falta de tempo para implementá-las. O agente na nuvem do GitHub Copilot foi criado para executar tarefas como atualizar código e adicionar funcionalidades de forma autônoma. Depois que o agente conclui o trabalho, ele gera um PR em rascunho pronto para revisão por uma pessoa desenvolvedora. Isso permite delegar tarefas tediosas, acelerar o desenvolvimento e liberar pessoas desenvolvedoras para se concentrarem em questões mais abrangentes.

Neste exercício, você explorará com o agente na nuvem do Copilot:

- como personalizar o ambiente para gerar código;
- como garantir que as operações sejam realizadas com segurança;
- a importância de issues com escopo claro;
- como atribuir issues ao Copilot.

## Cenários

A Tailspin Toys tem dívidas técnicas que deseja resolver. Os contratados originalmente responsáveis pela primeira versão do site deixaram a documentação em péssimo estado — mais precisamente, ela não existe. Como primeiro passo, a equipe quer que comentários de documentação TSDoc sejam adicionados a todas as funções exportadas no aplicativo.

Além disso, a equipe de design está pronta para melhorar a descoberta de jogos. A equipe quer que a página de detalhes de cada jogo mostre jogos relacionados, ou seja, outros títulos da mesma categoria, para que as pessoas possam continuar navegando. Por enquanto, não é necessária uma implementação refinada; basta que o recurso possa ser usado em testes de aceitação da experiência do usuário. Esse trabalho é um bloqueio, mas existem outras issues com prioridade maior no momento.

Ambos são exemplos de tarefas que podem facilmente ficar em baixa prioridade e são excelentes candidatos para o agente na nuvem do Copilot. O agente poderá trabalhar nelas de forma assíncrona, permitindo que a pessoa desenvolvedora se concentre em outras tarefas e depois revise o trabalho do Copilot para garantir que tudo esteja correto.

## Conheça o agente na nuvem do GitHub Copilot

O [GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) pode executar tarefas em segundo plano, da mesma forma que uma pessoa desenvolvedora faria. Assim como no trabalho com uma pessoa, isso pode ser feito de várias maneiras, incluindo a [atribuição de uma issue do GitHub ao Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions). Depois da atribuição, o Copilot cria um pull request em rascunho para acompanhar o progresso, configura um ambiente e começa a trabalhar na tarefa. Você pode examinar a sessão do Copilot enquanto ela estiver em andamento ou depois de concluída. Quando estiver pronto para revisar a solução proposta, o Copilot mencionará você no pull request.

## A importância de instruções com escopo adequado

Não há magia no GitHub Copilot: não é possível eliminar o trabalho de raciocínio. Até operações aparentemente simples tornam-se complexas ao examinar suas camadas. Por isso, [tenha cuidado ao definir o escopo das tarefas para o agente na nuvem do Copilot][cloud-agent-best-practices]. Trate-o como uma pessoa parceira de programação com IA: trabalhe em etapas, aprenda, experimente e adapte o processo. Os fundamentos do desenvolvimento de software não mudam com a IA generativa.

## Instruções personalizadas neste repositório

Exercícios anteriores apresentaram as instruções personalizadas e como elas orientam o Copilot. Se você já concluiu um exercício prático de instruções personalizadas, viu `.github/copilot-instructions.md` em ação; caso contrário, este é um bom momento para dar uma rápida olhada nele. Antes de atribuir trabalho ao agente na nuvem do Copilot, faça uma leitura apenas dos arquivos de instruções já incluídos neste repositório para identificar seus efeitos posteriormente.

Abra os seguintes arquivos na interface web do GitHub do repositório ou em um codespace, caso já tenha um em execução:

- `.github/copilot-instructions.md` - Revise a seção **Code standards**, especialmente as expectativas para convenções TypeScript e comentários de documentação TSDoc.
- `.github/instructions/unit-tests.instructions.md` - Observe o frontmatter `applyTo`, que limita essas instruções a arquivos `**/*.test.ts`.

Quando atribuir a issue `Code lacks documentation` ao agente na nuvem na próxima seção, observe o pull request resultante em busca de comentários de documentação TSDoc, convenções TypeScript e cabeçalhos de comentários. Esses elementos vêm desses arquivos de instruções. Voltaremos a eles ao revisar PRs em um exercício posterior.

## Configurar o ambiente de desenvolvimento do agente na nuvem do Copilot

Criar código, independentemente de quem esteja envolvido, geralmente exige um ambiente específico e scripts de configuração que garantem que tudo esteja em boas condições. Isso também vale ao atribuir tarefas ao Copilot, que executa tarefas de forma semelhante a um engenheiro de software.

O agente na nuvem usa o [GitHub Actions][github-actions] como ambiente de trabalho. É possível personalizá-lo criando um [workflow especial de configuração][setup-workflow], definido no arquivo `.github/workflows/copilot-setup-steps.yml`, que será executado antes de o agente começar. Isso permite que ele tenha acesso às ferramentas e dependências necessárias. Esse arquivo já foi pré-configurado para o laboratório, facilitando o fluxo e a oportunidade de aprendizado. Ele garante acesso ao Node.js, às dependências do projeto, aos binários de navegador para testes ponta a ponta e ao banco SQLite migrado e populado usado pelo aplicativo Astro único:

```yaml
name: "Copilot Setup Steps"

# Permite executar o workflow manualmente pela aba "Actions" do repositório
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # Define as menores permissões necessárias
    permissions:
      # Para clonar o repositório, por exemplo, esta permissão é necessária
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # Frontend / configuração do aplicativo — agora é Astro + Drizzle/libSQL
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # Migrar e popular o banco SQLite local para que os builds e testes tenham dados
      - name: Set up the database
        run: npm run db:setup
```

Ele se parece com qualquer outro arquivo de workflow, mas tem alguns pontos fundamentais:

- contém um único job chamado `copilot-setup-steps`. Esse job é executado no GitHub Actions antes de o Copilot começar a trabalhar no pull request;
- o gatilho `workflow_dispatch` permite executar o workflow manualmente pela aba **Actions** do repositório. Isso é útil para testar se o workflow executa corretamente, em vez de aguardar o Copilot acioná-lo.

## Adicionar documentação

Embora todos compreendam a importância da documentação, a maioria dos projetos tem informações desatualizadas ou não possui nenhuma. Esse é o tipo de dívida técnica que costuma ficar sem tratamento, reduzindo a produtividade e dificultando a manutenção do código ou a integração de novas pessoas desenvolvedoras à equipe. Felizmente, o Copilot é eficiente na criação de documentação, e esta é uma issue perfeita para atribuir ao agente na nuvem. Ele trabalhará em segundo plano para gerar a documentação necessária. Em um exercício futuro, você revisará o trabalho dele.

1. Acesse seu repositório no github.com em uma nova aba do navegador.
2. Selecione a aba **Issues**.
3. Selecione **New issue** para abrir o diálogo de nova issue.
4. Selecione **Blank issue**.
5. Defina o **Title** como `Code lacks documentation`.
6. Defina o **Description** como:

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. Selecione **Create**.
8. À direita, selecione **Assign to Copilot**.

  ![Atribuição do Copilot a uma issue](../../../_images/shared-assign-copilot.png)

9. Selecione **Assign**.

  ![Detalhes da atribuição ao Copilot](../../../_images/ex4-assign-copilot-details.png)

10. Selecione a aba **Pull Requests**.
11. Abra o novo pull request, cujo título será algo semelhante a `[WIP]: Code lacks documentation`. Se o PR ainda não aparecer na lista, aguarde alguns instantes e atualize a janela.
12. Depois de alguns minutos, você verá que o Copilot criou uma lista de tarefas.

> [!NOTE]
> A lista de tarefas do Copilot pode levar alguns minutos para aparecer no PR. O Copilot está criando o ambiente, executando o workflow destacado anteriormente, analisando o projeto e determinando a melhor abordagem para resolver o problema.

13. Revise a lista e as tarefas que serão realizadas.
14. Role a linha do tempo do pull request até ver uma atualização indicando que o Copilot começou a trabalhar.
15. Selecione o botão **View session**.

  ![Visualização da sessão do Copilot](../../../_images/ex4-view-session.png)

> [!CAUTION]
> Pode ser necessário atualizar a janela para ver o indicador atualizado.

16. Observe que é possível percorrer a sessão ao vivo e ver como o Copilot resolve o problema, incluindo a exploração do código, a análise do estado atual, as pausas para raciocinar e criar um plano e a criação de código.

Isso pode levar vários minutos. Um dos principais objetivos do agente na nuvem do Copilot é permitir que ele execute tarefas de forma assíncrona, liberando-nos para focar em outras atividades. Aproveitaremos esse recurso atribuindo outra tarefa ao agente na nuvem e voltando nossa atenção para a criação de código que adiciona recursos ao aplicativo.

## Adicionar uma seção de jogos relacionados à página de detalhes

Como destacado, uma das grandes vantagens do agente na nuvem do GitHub Copilot é dividir o trabalho: enquanto você se concentra em uma tarefa, ele pode se concentrar em outra. A adição de uma seção de jogos relacionados para a equipe de design pode não levar muito tempo, mas esse tempo poderia ser usado em outras tarefas. Vamos atribuí-la ao agente na nuvem!

1. Retorne ao repositório no github.com.
2. Selecione a aba **Issues**.
3. Selecione **New issue**.
4. Selecione **Blank issue** para usar o modelo vazio.
5. Defina o **Title** como `Show related games on the game details page`.
6. Defina o **Description** como:

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

7. Selecione **Create**.
8. À direita, selecione **Assign to Copilot**.

  ![Atribuição do Copilot a uma issue](../../../_images/shared-assign-copilot.png)

9. Selecione **Assign**.

Logo depois, você verá um conjunto de olhos em forma de emoji na primeira interação da issue, indicando que o Copilot está trabalhando!

![O Copilot usa o emoji de olhos para indicar que está trabalhando na issue](../../../_images/ex4-issue-eyes-emoji.png)

O Copilot agora está trabalhando diligentemente em seu segundo pedido. O agente na nuvem trabalha de maneira semelhante a um engenheiro de software, portanto você não precisa acompanhá-lo continuamente; basta revisar o trabalho depois da conclusão. Vamos voltar sua atenção para criar e usar agentes personalizados.

## Resumo e próximos passos

Este exercício apresentou o [agente na nuvem do GitHub Copilot][copilot-agents]. Com ele, você pode atribuir issues ao Copilot para serem executadas de forma assíncrona. É possível usar o Copilot para resolver dívida técnica, criar novos recursos ou ajudar a migrar código de um framework para outro.

Você explorou estes conceitos:

- como personalizar o ambiente para gerar código;
- como garantir que as operações sejam realizadas com segurança;
- a importância de issues com escopo claro;
- como atribuir issues ao Copilot.

Com o agente na nuvem trabalhando em segundo plano, podemos agora nos concentrar na criação e no uso de agentes personalizados. [O agente na nuvem do Copilot também pode usar servidores MCP][cloud-agent-mcp] e já disponibiliza as instruções personalizadas exploradas em módulos anteriores.

## Recursos

- [Sobre o agente na nuvem do Copilot][copilot-agents]
- [Atribuir issues do GitHub ao Copilot][assign-issue]
- [Práticas recomendadas do workflow de configuração do agente na nuvem do Copilot][cloud-agent-best-practices]

| [Próximo exercício: Agentes personalizados →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
