---
title: "Exercício 4 - Monitorar e gerenciar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Nos últimos exercícios, você pediu ao Copilot agente na nuvem que assumisse três tarefas separadas voltadas a melhorar a experiência do usuário e adicionar funcionalidades. Embora o agente na nuvem tenha sido criado para operar de forma assíncrona e autônoma, monitorar essas tarefas continua sendo importante.

Há várias ferramentas disponíveis para gerenciar tarefas atribuídas ao agente na nuvem, incluindo a [página de agentes][agents-page] no GitHub.com. Nesse mission control, você pode visualizar todas as tarefas dos agentes com pull requests (PRs) abertos, examinar as operações realizadas e até orientar uma sessão em andamento.

Nesta lição, você vai:

- explorar a página de agentes para monitorar tarefas do agente na nuvem.
- orientar uma sessão em andamento para solicitar funcionalidades adicionais.

## Cenário

Depois de atribuir ao agente a criação de um modo de alto contraste, a equipe considerou que seria uma boa oportunidade adicionar também um modo claro. Como o trabalho já estava atualizando o estilo do site e incluindo a funcionalidade de alternância, parecia lógico incluir essa opção. Você quer orientar o trabalho do agente para que ele adicione tanto o modo claro quanto o modo de alto contraste.

## Revisar as tarefas do agente na nuvem do Copilot

Vamos verificar o status atual de todas as tarefas atribuídas ao agente na nuvem do Copilot.

1. Acesse a [página de agentes do Copilot](https://github.com/copilot/agents).
2. Observe a lista de tarefas no painel principal e no painel esquerdo. Você deverá ver as tarefas atribuídas ao Copilot, incluindo:
    - Atualização da documentação do código.
    - Geração de APIs para modificar jogos.
    - Adição de um modo de alto contraste ao site.
3. Selecione uma das tarefas em execução. Revise as tarefas realizadas pelo Copilot. Elas podem incluir:
    - obter o código do repositório.
    - criar o ambiente de trabalho do Copilot.
    - configurar servidores MCP.
    - executar várias etapas para concluir a tarefa atribuída.

> [!NOTE]
> As etapas exatas listadas variam conforme o estado do trabalho do Copilot e a abordagem utilizada.

4. Observe também o painel de pull request (PR) à direita. Ele permite acompanhar o PR e os arquivos alterados.

## Orientar o agente na nuvem

Agora que você viu as tarefas ativas, vamos pedir ao Copilot que inclua o alternador de modo claro enquanto trabalha no modo de alto contraste.

1. Selecione a sessão relacionada à adição do modo de alto contraste. O título exato varia conforme o nome usado pelo Copilot e o estado atual do trabalho.

    ![Sessão de acessibilidade no mission control](../../../_images/ex6-accessibility-session.png)

2. Acompanhe a sessão por alguns minutos, até indicar que concluiu a configuração e iniciou o trabalho. Você saberá que isso ocorreu ao começar a ver mensagens semelhantes às abaixo.
3. Na caixa de diálogo **Steer active session while Copilot is working**, adicione o seguinte prompt:

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![Captura de tela da tarefa do agente na nuvem na página de agentes, com a caixa de diálogo Steer active session while Copilot is working em destaque](../../../_images/ex6-steer-cloud-agent-task.png)

4. Pressione <kbd>Enter</kbd> para enviar o prompt.
5. Observe como o Copilot reconhece o prompt e o incorpora ao fluxo de trabalho.

## Deixar o Copilot concluir o trabalho

Como antes, o Copilot começará a trabalhar na tarefa atualizada. Ele incorporará o novo pedido ao fluxo depois de concluir a etapa específica em andamento no momento em que você enviou a mensagem.

Novamente, isso levará alguns minutos. Aproveite o tempo para fazer uma pausa e refletir sobre tudo o que aprendeu e explorou até agora.

## Resumo e próximos passos

Este exercício apresentou a página de agentes do Copilot, seu hub central para monitorar e orientar tarefas do agente na nuvem do GitHub Copilot. Nesse mission control, você pode acompanhar todas as tarefas ativas e concluídas, revisar o trabalho realizado e até redirecionar tarefas em andamento para ajustar o escopo ou fornecer orientações adicionais.

Você explorou estes conceitos:

- o mission control e a página de agentes para monitorar tarefas do agente na nuvem.
- o redirecionamento de uma sessão em andamento para solicitar funcionalidades adicionais.

Com o Copilot concluindo o trabalho nas funcionalidades de acessibilidade, podemos agora nos concentrar em [iterar sobre os pull requests criados pelo Copilot][next-lesson].

## Recursos

- [Página de agentes do Copilot][agents-page]
- [Sobre agentes personalizados][custom-agents]

---

| [← Exercício anterior: Agentes personalizados][previous-lesson] | [Próximo exercício: Iterar sobre o trabalho do Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
