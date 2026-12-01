---
title: "Exercício 3 - Testar seu recurso com o servidor MCP do Playwright"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Exercício anterior: Modo de agente][previous-lesson] · [Próximo exercício: Agentes personalizados →][next-lesson]

Você acabou de criar o recurso de filtragem com o modo de agente. Antes de abrir um pull request, confirme que ele realmente funciona no navegador. Em vez de navegar pelo aplicativo manualmente, você conectará o **servidor MCP do Playwright** e permitirá que o Copilot controle um navegador real para testar o recurso.

Neste exercício, você vai:

- aprender o que é o Model Context Protocol (MCP) e como servidores MCP ampliam o Copilot com novas ferramentas;
- adicionar o servidor MCP do Playwright ao espaço de trabalho;
- pedir ao Copilot que use o servidor para testar manualmente a filtragem em um navegador;
- publicar a branch e abrir um pull request para o trabalho de filtragem.

## O que é o Model Context Protocol (MCP)?

O modo de agente fica muito mais poderoso quando pode acessar recursos além do editor. O Model Context Protocol (MCP) é o padrão usado pelo Copilot para comunicar-se com ferramentas e serviços externos.

![Diagrama mostrando o funcionamento interno do modo de agente e sua interação com contexto, LLM e ferramentas, incluindo ferramentas de servidores MCP e extensões do VS Code](../../../_images/ex1-mcp-diagram.png)

O [Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) oferece aos agentes de IA uma maneira de se comunicar com ferramentas e serviços externos. Ao usar MCP, eles podem acessar informações atualizadas por meio de recursos e executar ações em seu nome por meio de ferramentas.

Essas ferramentas e recursos são acessados por meio de um servidor MCP, que funciona como ponte entre o agente de IA e os serviços externos. Cada servidor MCP representa um conjunto diferente de ferramentas e recursos que o agente pode usar.

Alguns servidores MCP populares são:

- **[Servidor MCP do GitHub](https://github.com/github/github-mcp-server)**: fornece APIs para gerenciar repositórios, issues e pull requests do GitHub.
- **[Servidor MCP do Playwright](https://github.com/microsoft/playwright-mcp)**: fornece automação de navegador usando o Playwright.

Há muitos outros servidores MCP disponíveis. O GitHub hospeda um [registro MCP](https://github.com/mcp) para melhorar a descoberta e as contribuições ao ecossistema.

> [!CAUTION]
> Em termos de segurança, trate servidores MCP como qualquer outra dependência do projeto. Antes de usar um deles, revise cuidadosamente o código-fonte, confirme o editor e considere as implicações de segurança.

## Revisar a configuração MCP

O arquivo `.vscode/mcp.json` configura os servidores MCP disponíveis neste espaço de trabalho do VS Code.

1. Abra `.vscode/mcp.json` no codespace.
2. Você deverá ver o servidor `github` já configurado:

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        }
      }
    }
    ```

Essa entrada `github` vem com o modelo do projeto e é por isso que o Copilot conseguiu ler a lista de pendências no exercício anterior. Ela usa o [servidor remoto MCP do GitHub][remote-github-mcp-server]; não há nada para instalar localmente. O VS Code se conecta por HTTP e solicita autenticação no GitHub na primeira utilização de uma ferramenta.

## Adicionar o servidor MCP do Playwright

Agora você adicionará um segundo servidor. O [servidor MCP do Playwright][playwright-mcp-server] fornece ao Copilot um navegador que pode controlar.

1. Em `.vscode/mcp.json`, adicione uma entrada `playwright` ao lado de `github`:

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        },
        "playwright": {
          "command": "npx",
          "args": ["@playwright/mcp@latest", "--headless"]
        }
      }
    }
    ```

2. Salve o arquivo.

Ao contrário do servidor remoto `github`, `playwright` é local: o VS Code o inicia executando `npx @playwright/mcp@latest`. O sinalizador `--headless` faz o Playwright executar o navegador sem uma janela visível, o que é necessário em um codespace sem área de trabalho.

> [!NOTE]
> O projeto da Tailspin Toys já usa Playwright para testes ponta a ponta, portanto o navegador necessário normalmente já está instalado. Se o Copilot informar que falta um navegador, peça que execute `npx playwright install chromium`.

## Iniciar e confiar no servidor

O VS Code inicia servidores MCP sob demanda. Na primeira vez que o Copilot precisar das ferramentas, o VS Code iniciará o servidor e solicitará sua confirmação.

1. Em `.vscode/mcp.json`, uma ação **Start** aparecerá acima da entrada `playwright`. Selecione-a para iniciar o servidor e confirmar a configuração.
2. Se o VS Code solicitar que você confirme a confiança no servidor, revise a configuração e permita o início.

Iniciar manualmente é opcional. Caso pule esta etapa, o VS Code iniciará o servidor e solicitará confiança na primeira utilização no próximo passo.

## Testar o recurso de filtragem

O [servidor MCP do Playwright][playwright-mcp-server] oferece ao Copilot um navegador real. Em vez de navegar pela aplicação manualmente, o agente pode abrir uma página, aplicar filtros e relatar o resultado.

Nos bastidores, o servidor usa a [árvore de acessibilidade][playwright-mcp-server] da página, não capturas de tela. O agente interpreta elementos estruturados e rotulados, como assistivas de tecnologia, o que torna o teste funcional também uma verificação leve de acessibilidade.

Com o servidor conectado e o aplicativo em execução, peça ao Copilot que exercite a filtragem:

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

O Copilot iniciará o navegador pelo servidor MCP do Playwright, seguirá cada etapa e informará o que encontrou. Compare o resumo com os critérios de aceitação da issue. Se houver algo incorreto, faça perguntas de acompanhamento ou peça que corrija o código antes de abrir o pull request.

> [!NOTE]
> O aplicativo precisa estar em execução em `http://localhost:4321`. Se tiver parado o servidor de desenvolvimento, reinicie-o antes de enviar o prompt. Na primeira utilização, o Copilot pode precisar baixar um navegador. Nesse caso, peça que execute `npx playwright install chromium`.

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## Publicar a branch e criar um pull request

Agora que confirmou que o recurso funciona, está pronto para abrir um pull request (PR) para que a equipe revise. Primeiro, publique a branch `filtering-vscode`.

1. Navegue até o painel **Source Control** no codespace e revise as alterações feitas pelo Copilot.
2. Prepare as alterações selecionando o ícone **+**.
3. Gere uma mensagem de commit com o botão **Sparkle**.

   ![Captura de tela do painel Source Control mostrando as alterações](../../../_images/ex3-source-control-changes.png)

4. Selecione **Publish** para enviar a branch ao repositório.

## Criar o pull request

Há várias maneiras de criar um pull request. Como você já está trabalhando com o GitHub Copilot, vamos pedir que ele crie o PR.

1. Abra o painel do Copilot Chat e selecione **New Chat**.
2. Confirme que **Agent** está selecionado no seletor de agentes para que o Copilot use as ferramentas do GitHub.
3. Peça ao Copilot que crie o PR:

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. Quando solicitado, selecione **Continue** para permitir as operações necessárias. Na primeira utilização de uma ferramenta do GitHub, pode haver autenticação. Siga as instruções.
5. Observe o Copilot pesquisar as issues, encontrar a correta e criar o PR.
6. Selecione o link gerado pelo Copilot para revisar o pull request, mas não faça o merge ainda.

## Resumo e próximos passos

Parabéns. Neste exercício, você:

- aprendeu o que é o Model Context Protocol (MCP) e como servidores MCP ampliam o Copilot;
- adicionou o servidor MCP do Playwright ao espaço de trabalho;
- usou o servidor para testar manualmente o recurso em um navegador;
- publicou a branch e abriu um pull request.

Você usou MCP para testar um recurso. Agora, [crie um agente personalizado][next-lesson] para simplificar tarefas específicas, como revisões de acessibilidade.

## Recursos

- [O que é MCP e por que todos falam dele?][mcp-blog-post]
- [Servidor MCP do Microsoft Playwright][playwright-mcp-server]
- [Servidor MCP do GitHub][github-mcp-server]
- [Registro MCP do GitHub][mcp-registry]
- [Servidores MCP no VS Code][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
