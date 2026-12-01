---
title: "Exercício 0: Pré-requisitos"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Antes de começar os exercícios do agente na nuvem do Copilot, prepare tudo o que será necessário. Você criará sua própria cópia do repositório da Tailspin Toys e iniciará um [codespace][codespaces] para editar os arquivos de instruções e revisar o trabalho produzido pelo agente na nuvem.

## Configurar o repositório do laboratório

Para criar uma cópia do repositório que conterá o código criado, você fará uma instância a partir do [modelo][template-repository]. A nova instância conterá todos os arquivos necessários para o laboratório e será usada durante os exercícios.

1. Em uma nova janela do navegador, acesse o [modelo da Tailspin Toys][tailspin-template].
2. Crie sua própria cópia do repositório selecionando o botão **Use this template** na página do repositório do laboratório. Em seguida, selecione **Create a new repository**.

    ![Botão Use this template](../../../_images/ex0-use-template.png)

3. Se estiver participando do workshop como parte de um evento conduzido pelo GitHub ou pela Microsoft, siga as instruções dos monitores. Caso contrário, crie o novo repositório em uma organização na qual tenha acesso ao GitHub Copilot.

    ![Configurações do repositório criado a partir do modelo](../../../_images/ex0-repository-settings.png)

4. Anote o caminho do repositório criado (**nome-da-organizacao-ou-usuario/nome-do-repositorio**), pois você precisará dele mais adiante no laboratório.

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

## Resumo

Parabéns, você criou uma cópia do repositório do laboratório. Você também iniciou a criação do codespace, que usará enquanto trabalha com o agente na nuvem do Copilot.

## Próximo passo

Vamos adicionar instruções personalizadas que o agente na nuvem seguirá. Continue no [Exercício 1 - Instruções personalizadas][next-lesson].

## Recursos

- [Visão geral do GitHub Codespaces][codespaces]
- [Criar um repositório a partir de um modelo][template-repository]
- [Primeiros passos com Codespaces][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[next-lesson]: ../1-custom-instructions/
