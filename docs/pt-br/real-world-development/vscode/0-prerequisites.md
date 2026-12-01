---
title: "Exercício 0: Pré-requisitos"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Antes de iniciar os exercícios do VS Code, prepare tudo o que será necessário. Você criará sua própria cópia do repositório da Tailspin Toys, iniciará um [codespace][codespaces] para trabalhar e confirmará que o GitHub Copilot Chat está funcionando no editor.

## Configurar o repositório do laboratório

Para criar uma cópia do repositório, você fará uma instância a partir do [modelo][template-repository]. A nova instância conterá todos os arquivos necessários para o laboratório e será usada durante os exercícios.

1. Em uma nova janela do navegador, acesse o [modelo da Tailspin Toys][tailspin-template].
2. Crie sua própria cópia do repositório selecionando o botão **Use this template** na página do repositório do laboratório. Depois, selecione **Create a new repository**.

    ![Botão Use this template](../../../_images/ex0-use-template.png)

3. Se estiver participando do workshop como parte de um evento conduzido pelo GitHub ou pela Microsoft, siga as instruções dos monitores. Caso contrário, crie o novo repositório em uma organização na qual tenha acesso ao GitHub Copilot.

    ![Configurações do repositório criado a partir do modelo](../../../_images/ex0-repository-settings.png)

4. Anote o caminho do repositório criado (**nome-da-organizacao-ou-usuario/nome-do-repositorio**), pois você precisará dele posteriormente no laboratório.

> [!NOTE]
> **Sua lista de pendências está pronta**
>
> Quando você cria o repositório a partir do modelo, uma lista de pendências com issues do GitHub é criada automaticamente. Você trabalhará com essas issues ao longo do workshop; não precisará registrar nenhuma manualmente.

## Criar um codespace

Em seguida, use um codespace para concluir os exercícios do laboratório.

Os [GitHub Codespaces][codespaces] são ambientes de desenvolvimento baseados em nuvem que permitem escrever, executar e depurar código diretamente no navegador. Eles oferecem um IDE completo com suporte a várias linguagens de programação, extensões e ferramentas.

1. Acesse o repositório recém-criado.
2. Selecione o botão verde **Code**.

    ![Selecione o botão Code](../../../_images/ex0-code-button.png)

3. Selecione a aba **Codespaces** e o botão **+** para criar um codespace.

    ![Crie um codespace](../../../_images/ex0-create-codespace.png)

A criação do codespace levará alguns minutos, embora ainda seja muito mais rápido do que instalar manualmente todos os serviços. Aproveite esse tempo para explorar outros recursos do GitHub Copilot, para os quais voltaremos em seguida.

> [!CAUTION]
> Você retornará ao codespace em um exercício futuro. Por enquanto, deixe-o aberto em uma aba do navegador.

> [!NOTE]
> Este workshop foi criado para ser executado em um codespace ou em um [dev container][dev-containers] local. Ambos garantem que o ambiente tenha todos os pré-requisitos necessários para uma experiência tranquila. Se preferir executar localmente, abra o repositório clonado no VS Code e selecione **Reopen in Container** quando solicitado. O VS Code criará o mesmo dev container usado pelo codespace.

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers

## Usar o GitHub Copilot Chat e o modo de agente

Para acessar o modo de agente do GitHub Copilot Chat, você precisa instalar a extensão GitHub Copilot Chat no IDE. Ela já deve estar instalada se estiver usando um GitHub Codespace.

> [!TIP]
> Se não tiver a extensão GitHub Copilot Chat instalada, você pode [instalá-la no Marketplace do Visual Studio Code][copilot-chat-extension]. Ou abra a visualização Extensions no Visual Studio Code, procure por **GitHub Copilot Chat** e selecione **Install**.

Depois de instalar a extensão, talvez seja necessário autenticar sua conta do GitHub para habilitá-la.

1. Retorne ao codespace.
2. Se não vir o Copilot Chat à direita do editor, selecione o ícone **Copilot Chat** na parte superior do codespace.
3. Digite uma mensagem como "Hello world" na janela do Copilot Chat e pressione Enter. Isso ativará o Copilot Chat.
4. Se não estiver autenticado, siga as instruções para entrar com sua conta do GitHub.

    ![Exemplo de prompt de autenticação do Copilot Chat](../../../_images/ex1-copilot-authentication.png)

5. Depois da autenticação, a janela do Copilot Chat deverá aparecer.

## Resumo

Parabéns. Você criou uma cópia do repositório do laboratório e iniciou a criação do codespace que usará ao começar a escrever código.

## Próximo passo

Vamos começar a colocar o Copilot para trabalhar. Continue no [Exercício 1 - Instruções personalizadas][next-lesson], onde você ensinará as convenções do projeto ao Copilot.

## Recursos

- [Visão geral do GitHub Codespaces][codespaces]
- [Criar um repositório a partir de um modelo][template-repository]
- [Primeiros passos com Codespaces][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[copilot-chat-extension]: https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat
[next-lesson]: ../1-custom-instructions/
