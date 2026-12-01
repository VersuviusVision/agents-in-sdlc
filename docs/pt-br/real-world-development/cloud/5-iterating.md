---
title: "Exercício 5: Iterar sobre o trabalho do GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Exercício anterior: Gerenciar agentes][previous-lesson] |
|:--|

## Revisar o trabalho

Ao longo deste laboratório, você trabalhou com o GitHub Copilot em várias tarefas voltadas a melhorar a experiência do usuário e adicionar funcionalidades. Você pediu ao Copilot que adicionasse documentação ao código, criasse um recurso de jogos relacionados para a equipe de design iterar e implementasse recursos de acessibilidade, incluindo alternadores de alto contraste e modo claro. Vamos explorar as alterações de código e, quando necessário, fornecer feedback ao Copilot para melhorar o trabalho.

### Cenário

Como foi destacado várias vezes, os fundamentos do design de software e do DevOps não mudam com a IA generativa. Sempre queremos revisar o código gerado e seguir nosso processo normal de DevOps. Com isso em mente, vamos revisar as sugestões do GitHub Copilot para criar a documentação, o recurso de jogos relacionados e os recursos de acessibilidade antes de ativar a revisão para o restante da equipe.

## Segurança e agente na nuvem do GitHub Copilot

Como o agente na nuvem executa suas tarefas de forma assíncrona e sem supervisão, determinadas restrições de segurança foram estabelecidas para garantir que tudo permaneça seguro. Elas incluem:

- o Copilot tem acesso somente de leitura ao repositório e acesso de gravação somente à branch que usará para o código;
- o agente na nuvem é executado dentro do GitHub Actions, onde cria um ambiente separado e temporário;
- todos os workflows do GitHub Actions exigem aprovação humana antes da execução;
- [o acesso a recursos externos é limitado por padrão](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall), inclusive para servidores MCP.

## Revisar a documentação gerada

Vamos começar explorando o primeiro pull request (PR) gerado pelo agente na nuvem do GitHub Copilot: a adição de documentação ao código. Você realizará esta tarefa usando a interface padrão de PR do GitHub.com.

> [!NOTE]
> Ao explorar o PR, talvez você veja um aviso indicando que o GitHub Copilot foi bloqueado por um firewall. Isso é esperado, pois o Copilot tem acesso limitado a recursos externos por padrão, inclusive a chamadas de servidores MCP externos. Se quiser, você pode [personalizar ou desativar o firewall do agente na nuvem do Copilot][agent-firewall].

1. Retorne ao repositório no github.com.
2. Selecione **Pull Requests** para abrir a lista de pull requests.
3. Abra o pull request com título semelhante a **Add missing documentation** ou outra redação mais específica.

> [!NOTE]
> Se o Copilot ainda estiver trabalhando na tarefa, o pull request terá a marca **[WIP]**. Nesse caso, aguarde o Copilot concluir o trabalho. Isso pode levar alguns minutos; sinta-se à vontade para fazer uma pausa ou refletir sobre o que aprendeu até agora.

4. Quando o pull request estiver pronto, selecione a aba **Files changed** e revise as alterações.

    ![Aba Files changed](../../../_images/shared-pr-files-changed.png)

5. Explore o código atualizado, que inclui novos comentários de documentação TSDoc e outra documentação. As alterações exatas podem variar.

    Ao examinar as alterações, procure comentários TSDoc, convenções TypeScript e cabeçalhos de comentários. Eles vêm dos arquivos de instruções personalizados que você revisou no início do Exercício 2.

6. Depois de revisar as atualizações e confirmar que tudo está correto, retorne à aba **Conversation** e role a página.
7. Você deverá ver um indicador informando que alguns workflows aguardam aprovação.
8. Se houver workflows aguardando aprovação, selecione **Approve and run workflows**.

   ![Aprovar e executar workflows](../../../_images/shared-approve-workflows.png)

9. Os workflows entrarão na fila na seção de verificações do pull request. Se tudo estiver correto, as verificações do projeto passarão para o aplicativo Astro único. Isso pode levar alguns minutos.

## Solicitar alterações ao GitHub Copilot

Trabalhar com o Copilot em um pull request não é um processo unilateral. Você também pode mencionar o Copilot em comentários, como faria com outras pessoas da equipe, no pull request ou em comentários inline no código. O Copilot verá esses comentários e iniciará outra sessão para tratá-los. Como os resultados não são determinísticos, não fornecemos um texto prescritivo do que pedir. Algumas sugestões de atualizações:

- adicione cabeçalhos de comentários no início de cada arquivo de código com uma breve descrição de sua finalidade;
- adicione comentários de documentação TSDoc a arquivos TypeScript e Astro;
- crie um README com uma descrição da estrutura do aplicativo Astro.

1. Adicione um comentário solicitando uma alteração na documentação gerada e mencione **@copilot**, como faria com qualquer usuário. Use uma das sugestões acima ou faça outra recomendação para melhorar a documentação no código.
2. Selecione **View Session** para acompanhar o trabalho do Copilot. Observe como ele inicia uma nova sessão para fazer as atualizações.
3. Selecione **Back to pull request** para retornar ao pull request.

    ![Voltar ao pull request](../../../_images/ex7-back-to-pr.png)

4. Depois que o Copilot concluir as alterações, você verá um novo commit no pull request.
5. Selecione a aba **Files changed** para revisar as alterações.

Continue iterando até ficar satisfeito. Quando estiver, converta o PR de rascunho para pronto para revisão e faça o merge na branch main.

![Converter o PR para pronto](../../../_images/ex7-ready-for-review.png)

## Revisar o recurso de jogos relacionados

Vamos retornar ao PR criado pelo Copilot para resolver a issue sobre a exibição de jogos relacionados na página de detalhes do jogo.

1. Retorne ao repositório no GitHub.com.
2. Selecione a aba **Pull Requests**.
3. Selecione o PR cujo título seja semelhante a **Show related games on the game details page** ou uma redação mais específica.
4. Selecione a aba **Files changed** para revisar o código gerado.
5. Depois de revisar as atualizações e confirmar que tudo está correto, retorne à aba **Conversation** e role a página.
6. Você deverá ver um indicador informando que alguns workflows aguardam aprovação.
7. Se houver workflows aguardando aprovação, selecione **Approve and run workflows**.

   ![Aprovar e executar workflows](../../../_images/shared-approve-workflows.png)

8. Os workflows entrarão na fila na seção de verificações do pull request. Se tudo estiver correto, as verificações do projeto passarão para o aplicativo Astro único. Isso pode levar alguns minutos.
9. **Opcional:** você pode mudar para essa branch no codespace e testar manualmente o recurso de jogos relacionados. Acesse seu codespace, abra o terminal e execute os comandos a seguir, substituindo `<branch-name>` pelo nome da branch criada pelo Copilot, por exemplo, **copilot/fix-8**:

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

O Copilot criou o recurso de jogos relacionados. Como antes, você pode trabalhar iterativamente com o agente na nuvem para solicitar atualizações. Por exemplo, pode pedir ao Copilot que ajuste o número de jogos relacionados exibidos ou confirme que os cabeçalhos de comentários e os comentários TSDoc foram adicionados. Lembre-se de que essa issue foi atribuída **antes** das atualizações nas instruções personalizadas. Como antes, faça novas solicitações adicionando um comentário na aba **Conversation**; o Copilot iniciará uma nova sessão.

## Revisar os recursos de acessibilidade

Por fim, vamos revisar os recursos de acessibilidade implementados pelo agente personalizado de acessibilidade. Este PR deve incluir tanto o modo de alto contraste atribuído no Exercício 3 quanto o modo claro solicitado no mission control no Exercício 4.

1. Retorne ao repositório no GitHub.com.
2. Selecione a aba **Pull Requests**.
3. Selecione o PR cujo título seja semelhante a **Add high contrast mode to website** ou uma redação mais específica.

> [!NOTE]
> Se o Copilot ainda estiver trabalhando na tarefa, o pull request terá a marca **[WIP]**. Nesse caso, aguarde o Copilot concluir o trabalho. Isso pode levar alguns minutos.

4. Selecione a aba **Files changed** para revisar o código gerado.
5. Revise a implementação, prestando atenção especial a:
   - componentes da interface do alternador entre modos;
   - uso do armazenamento local para persistir as preferências;
   - alterações de CSS ou estilo nos modos de alto contraste e claro;
   - atributos de acessibilidade, como rótulos ARIA e navegação por teclado;
   - qualquer código JavaScript/TypeScript que gerencie a troca de modos.

6. Depois de revisar as atualizações e confirmar que tudo está correto, retorne à aba **Conversation** e role a página.
7. Você deverá ver um indicador informando que alguns workflows aguardam aprovação.
8. Se houver workflows aguardando aprovação, selecione **Approve and run workflows**.

   ![Aprovar e executar workflows](../../../_images/shared-approve-workflows.png)

9. Os workflows entrarão na fila na seção de verificações do pull request. Se tudo estiver correto, as verificações do projeto passarão para o aplicativo Astro único. Isso pode levar alguns minutos.
10. **Opcional:** você pode mudar para essa branch no codespace e testar manualmente os recursos de acessibilidade. Acesse seu codespace, abra o terminal e execute os comandos a seguir, substituindo `<branch-name>` pelo nome da branch criada pelo Copilot:

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    Em seguida, inicie o aplicativo e teste os alternadores de modo de alto contraste e modo claro no navegador para confirmar que funcionam como esperado e permanecem ativos após recarregar a página.

Observe como o agente personalizado de acessibilidade ajudou a orientar o Copilot para implementar esses recursos seguindo as práticas recomendadas de acessibilidade. Se encontrar algum problema ou oportunidade de melhoria, mencione **@copilot** em um comentário para solicitar atualizações, como fez nos PRs anteriores.

## Exercício opcional — continue delegando

O agente na nuvem funciona melhor quando você pode entregar itens reais da lista de pendências e voltar sua atenção para outra atividade. Para criar esse hábito, registre mais algumas issues no repositório e atribua-as ao Copilot. Algumas ideias:

- crie um formulário de interesse de apoiadores na página de detalhes do jogo;
- implemente paginação na lista de jogos;
- adicione validação de entrada e tratamento de erros aos auxiliares de acesso aos dados.

## Resumo

Você concluiu o percurso do agente na nuvem. Ao longo destes exercícios, você:

- **inspecionou os arquivos de instruções personalizados fornecidos por este repositório** para observar seus efeitos na saída do agente na nuvem;
- **atribuiu issues ao agente na nuvem do Copilot** e acompanhou a configuração do ambiente, o planejamento e a execução assíncrona;
- **criou e usou um agente personalizado** para acessibilidade, adicionando alternadores de alto contraste e modo claro;
- **usou a página de agentes do Copilot como mission control** para monitorar e orientar a sessão de acessibilidade em andamento;
- **revisou e iterou sobre os pull requests do agente na nuvem**, mencionando `@copilot` para solicitar alterações e aprovando workflows.

## Revisão e próximos passos

Você concluiu o percurso do agente na nuvem. Se quiser continuar explorando, os outros percursos complementam o que você praticou aqui:

- 🖥️ **[Percurso do VS Code](../../vscode/)** — explore o modo de agente do Copilot Chat e a integração MCP diretamente no IDE.
- 💻 **[Percurso da CLI](../../cli/)** — entregue duas alterações revisadas pelo terminal com os modos Plan e Autopilot, skills de agentes, um agente personalizado de QA, Playwright MCP, Agent Merge e uma ponte opcional por `/delegate` para o agente na nuvem.

Em seu próprio repositório, experimente estas ideias:

- atribua uma issue de refatoração ou cobertura de testes ao agente na nuvem;
- crie um agente personalizado para outra área;
- configure `copilot-setup-steps.yml` para uma pilha diferente.

## Recursos

- [GitHub Copilot][github-copilot]
- [Sobre agentes do Copilot][copilot-agents]
- [Atribuir issues do GitHub ao Copilot][assign-issue]
- [Práticas recomendadas do workflow de configuração do agente na nuvem do Copilot][cloud-agent-best-practices]
- [Configurar o firewall do agente na nuvem do Copilot][agent-firewall]

---

| [← Exercício anterior: Gerenciar agentes][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
