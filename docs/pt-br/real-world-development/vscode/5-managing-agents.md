---
title: "Exercício 5 - Monitorar e gerenciar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Exercício anterior: Agentes personalizados][previous-lesson] |
|:--|

Quando você usa o GitHub Copilot no modo de agente, ele trabalha de forma autônoma: explora o código, propõe alterações, edita arquivos e executa comandos. Como esse trabalho acontece no seu computador em tempo real, o Copilot Chat no VS Code mostra todas as chamadas de ferramentas e edições de arquivos à medida que elas acontecem. Você pode revisar cada diff inline, aceitar ou rejeitar alterações individuais e orientar a conversa com prompts de acompanhamento.

Neste exercício, você vai:

- monitorar o trabalho do agente de acessibilidade em tempo real;
- revisar e aceitar as edições propostas;
- orientar o agente durante a sessão para adicionar um modo claro ao lado do modo de alto contraste.

## Cenário

O agente personalizado de acessibilidade usado no [Exercício 4][previous-lesson] está implementando o modo de alto contraste. Enquanto o trabalho está em andamento, a equipe de design solicitou algo adicional: um alternador de modo claro para usuários que consideram o tema padrão muito escuro. Em vez de iniciar uma conversa completamente nova, você orientará a sessão existente para ampliar o trabalho.

## Monitorar o progresso do Copilot

A visualização do Copilot Chat mostra cada etapa realizada pelo agente: arquivos examinados, comandos executados e edições propostas. Cada edição de arquivo aparece inline no chat, com um diff e controles **Keep** / **Undo**.

1. Retorne à visualização do Copilot Chat do Exercício 4.
2. Enquanto o agente trabalha, role o chat e acompanhe cada chamada de ferramenta. Você verá leituras de arquivos, edições e comandos de terminal solicitados.
3. Quando o agente propor uma edição, o diff aparecerá inline:
    - Selecione **Keep** para aceitar a alteração.
    - Selecione **Undo** para revertê-la e permitir que o agente tente novamente.
4. Você também pode abrir o indicador **Files changed** na parte superior do chat para ver todos os arquivos modificados nesta sessão.

> [!NOTE]
> Se uma chamada de ferramenta solicitar autorização, por exemplo, para executar um comando de terminal, o agente será pausado e exibirá um prompt **Allow**. Aprove apenas os comandos com os quais se sentir confortável.

5. Aguarde o agente concluir a implementação do modo de alto contraste. Você deverá ver uma mensagem final resumindo as alterações realizadas.

## Orientar o agente para adicionar o modo claro

Agora que o modo de alto contraste está configurado, você ampliará a mesma conversa para adicionar o alternador de modo claro. Como continuará na mesma sessão de chat, o agente manterá todo o contexto anterior, inclusive os componentes modificados, a abordagem de estilo usada e o padrão de armazenamento local configurado.

1. Na entrada do Copilot Chat, envie o seguinte prompt de acompanhamento:

    ```plaintext
    Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
    ```

2. O agente retomará de onde parou, examinará as alterações já feitas e proporá adições para o modo claro.
3. Revise cada nova edição à medida que ela aparecer, da mesma forma feita para o alto contraste. Use **Keep** ou **Undo** em cada diff.
4. Se o agente seguir uma direção indesejada, por exemplo, tentar refatorar a interface dos alternadores de uma forma inadequada, interrompa-o com o botão **Stop** ao lado da entrada do chat e envie uma mensagem esclarecedora.

> [!TIP]
> Orientar uma sessão em andamento é mais rápido do que começar do zero. Use prompts de acompanhamento para solicitar ajustes ("simplifique o CSS — use variáveis CSS em vez de duplicar seletores"), corrigir o rumo ("não adicione um terceiro alternador; integre o modo claro ao painel de configurações existente") ou ampliar o escopo ("adicione também atalhos de teclado para os dois alternadores").

## Revisar o conjunto de trabalho

Antes de confirmar o trabalho, faça uma rápida revisão de tudo o que o agente alterou.

1. Abra a visualização **Source Control** no VS Code.
2. Revise a lista completa de arquivos alterados. Você deverá ver atualizações em componentes Astro, estilos e testes relacionados.
3. Abra alguns arquivos alterados e examine os diffs. Confirme que os padrões de acessibilidade do agente personalizado foram aplicados: atributos ARIA, navegação por teclado, HTML semântico e persistência via armazenamento local.
4. Quando estiver satisfeito, prepare e confirme as alterações no painel Source Control. Você publicará o trabalho no [próximo exercício][next-lesson].

## Resumo e próximos passos

Você usou o modo de agente do Copilot Chat para monitorar e orientar uma sessão em andamento, revisando cada edição de arquivo, aceitando ou rejeitando alterações e enviando prompts de acompanhamento para ampliar o trabalho sem perder contexto.

Neste exercício, você explorou:

- monitorar o trabalho de um agente em tempo real;
- aceitar e rejeitar edições individuais de arquivos;
- orientar uma sessão em andamento com prompts de acompanhamento.

No [próximo exercício][next-lesson], você publicará o trabalho de acessibilidade como pull request e revisará as alterações produzidas pelo agente personalizado local ao longo deste laboratório.

## Recursos

- [Copilot Chat no VS Code][copilot-chat-vscode]
- [Usar o modo de agente][agent-mode]

---

| [← Exercício anterior: Agentes personalizados][previous-lesson] | [Próximo exercício: Iterar sobre o trabalho do Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
