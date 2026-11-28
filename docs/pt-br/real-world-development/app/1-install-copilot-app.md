---
title: "Lição 1 - Instalar o aplicativo GitHub Copilot"
description: "Instale o aplicativo GitHub Copilot, conecte o repositório criado a partir do template, conheça o espaço de trabalho e experimente um chat rápido."
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

O **[aplicativo GitHub Copilot][about-copilot-app]** é um aplicativo para desktop voltado ao desenvolvimento orientado por agentes. Ele é baseado no GitHub Copilot CLI e se integra nativamente ao GitHub, portanto seus repositórios, branches e pipelines de CI funcionam sem configuração adicional. O aplicativo foi criado para fluxos de trabalho em que você orienta vários agentes em paralelo — cada um em seu próprio espaço de trabalho isolado — em vez de fazer todo o trabalho por conta própria, além de automatizar tarefas repetitivas. Com o Node.js instalado e sua cópia do projeto pronta, o próximo passo é instalar o aplicativo e conectar esse repositório.

Nesta lição, você vai:

- instalar o aplicativo GitHub Copilot e entrar na sua conta.
- adicionar seu projeto ao aplicativo pelo repositório do GitHub.
- conhecer o espaço de trabalho, incluindo o backlog criado pelo template.
- experimentar um chat rápido para saber mais sobre o próprio aplicativo.

## Cenário

Sua equipe está adotando agentes de IA para trabalhar em um backlog crescente. O aplicativo Copilot oferece um único lugar para orientar esse trabalho: selecionar issues, executar agentes, revisar mudanças e mesclar pull requests. Nesta lição, você instalará e conectará o aplicativo e aprenderá a iniciar uma conversa sobre o projeto.

> [!NOTE]
> É necessário ter um plano elegível do Copilot: Copilot Free, Copilot Student ou qualquer plano pago (Pro, Pro+, Business ou Enterprise). Se você usa o Copilot Business ou o Copilot Enterprise, o administrador precisa manter habilitada a política **GitHub Copilot app**.

## Instale e configure o aplicativo GitHub Copilot

Para usar o aplicativo GitHub Copilot, primeiro é preciso instalá-lo. Há versões para Windows, macOS e Linux. Vamos instalar o aplicativo, autenticar sua conta e adicionar o repositório Tailspin Toys.

1. Em um navegador, abra a [página inicial do aplicativo GitHub Copilot][download-app].
2. Baixe e instale o aplicativo para sua plataforma seguindo as instruções da página.
3. Abra o aplicativo depois da instalação.
4. Selecione **Sign in to GitHub** e siga as instruções para entrar com uma conta do GitHub.com ou do GHE.com. Se você usa o GitHub Enterprise Cloud com residência de dados, selecione **GitHub Enterprise Cloud** e informe o nome do host `*.ghe.com` quando solicitado.

   Se você usa o GitHub Enterprise Server, conclua primeiro a integração com sua conta na nuvem. Em seguida, abra **Settings**, selecione **Accounts**, selecione **Add account** e escolha **GitHub Enterprise Server**. Siga as instruções para autorizar o aplicativo no navegador, conforme descrito no [guia de entrada do Enterprise Server][ghes-sign-in].

5. Se o processo de integração oferecer a seleção de um repositório, selecione o repositório Tailspin Toys criado a partir do template. Você também pode pular essa etapa e adicionar o projeto depois.
6. Quando solicitado, escolha um tema e conclua a integração.
7. Procure seu repositório em **Sessions**, na barra lateral. Se ele já estiver listado, não é necessário adicioná-lo novamente.
8. Se o repositório ainda não estiver conectado, selecione **+** ao lado de **Sessions** para criar uma nova sessão e, em seguida, selecione **Add GitHub repository**. Use o nome do proprietário e o nome do repositório anotados na lição de pré-requisitos.
9. Confirme se o repositório aparece na barra lateral. No layout usado aqui, as pastas dos repositórios, como `tailspin-toys`, ficam agrupadas em **Sessions**, com as sessões de cada repositório logo abaixo.

## Conheça o espaço de trabalho

Com o projeto conectado, reserve um momento para conhecer o espaço de trabalho. O aplicativo organiza tudo em algumas áreas na barra lateral:

- **New**: como você pode imaginar, aqui você pode iniciar uma nova sessão de chat com o Copilot.
- **Pull requests**: seus pull requests, exibidos pela integração nativa com o GitHub. Nessa área, você pode procurar e filtrar pull requests, verificar o status de CI e revisá-los sem sair do aplicativo.
- **Issues**: suas issues, exibidas da mesma forma. Nessa área, você pode procurar e filtrar issues e iniciar uma sessão a partir de uma issue.
- **Automations**: tarefas de agente salvas, executadas em uma agenda ou sob demanda. Elas são úteis para gerenciar listas de tarefas, manutenção regular do projeto ou outras atividades repetitivas que você queira delegar. A recapitulação apresenta links para automações como próximos passos, não como outro exercício do workshop.
- **Customize**: adicione recursos ao aplicativo Copilot usando servidores MCP, plugins, skills e outros componentes. Você usará essa área para configurar o Playwright MCP.
- **Chats**: conversas leves para perguntas e brainstorming que não precisam de uma branch ou de um espaço de trabalho próprio. Essa seção aparece depois que você inicia o primeiro chat. Se não estiver visível, selecione **+** ao lado de **Sessions** para iniciar seu primeiro chat.
- **Sessions**: agrupa as pastas dos repositórios e as sessões de agente. Selecione o nome de um repositório, como `tailspin-toys`, para abrir a exibição dele ou selecione uma sessão abaixo do repositório para voltar à conversa. Cada sessão é executada em um espaço de trabalho isolado, permitindo executar várias ao mesmo tempo sem conflito entre as mudanças. Você iniciará sua primeira sessão ao adicionar avaliações por estrelas.

Ao longo do workshop, você explorará o espaço de trabalho.

> [!TIP]
> Na dúvida, pergunte ao Copilot. Se não souber como fazer algo ou se algo é possível, pergunte ao Copilot. Ele ajudará você.

### Localize o backlog criado pelo template

Provavelmente não existe projeto sem backlog, e a Tailspin Toys não é diferente. Vamos explorar o backlog criado quando você usou o template.

1. Em **Sessions**, na barra lateral, selecione a pasta do repositório Tailspin Toys, não uma sessão individual abaixo dela. Em seguida, selecione **Issues** na navegação superior do repositório.
2. Encontre estas issues pelo título, em vez de presumir seus números:

   - Allow users to filter games by category and publisher
   - Update our repository coding standards

3. Selecione uma issue para ler os detalhes. Cada issue também pode iniciar uma sessão de agente. Você começará pela issue de filtragem depois de concluir uma primeira mudança rápida.

> [!NOTE]
> As listas de itens em **Issues** e **Pull requests** são filtradas automaticamente para mostrar apenas os itens dos repositórios adicionados ao aplicativo Copilot. Quer ver itens de trabalho de outros repositórios? Adicione-os ao aplicativo.

## Experimente um chat rápido

Uma ótima maneira de se familiarizar com o aplicativo é usá-lo para aprender sobre o *próprio aplicativo* — e um **chat rápido** é a ferramenta ideal para isso. Com chats rápidos, você pode fazer perguntas ou pensar em ideias sem criar uma branch ou worktree; são perfeitos para uma pergunta rápida e descartável, sem precisar de uma sessão.

1. Na barra lateral, selecione **+** ao lado de **Chats** para abrir um novo chat. Se **Chats** ainda não estiver visível, selecione **+** ao lado de **Sessions** para iniciar seu primeiro chat; **Chats** aparecerá depois.
2. Pergunte ao aplicativo como as próprias sessões funcionam:

   ```plaintext
   How does the GitHub Copilot app use worktrees?
   ```

3. Leia a resposta na exibição da conversa. Você verá que cada sessão é executada em seu próprio worktree Git isolado — o que permite executar vários agentes em paralelo sem conflito entre as mudanças. Você pode continuar a conversa ou iniciar um novo chat a qualquer momento.

## Resumo e próximos passos

Parabéns! Você instalou o aplicativo GitHub Copilot, conectou seu projeto e explorou o espaço de trabalho. Você aprendeu a:

- instalar o aplicativo e entrar no GitHub.
- adicionar um projeto pelo repositório do GitHub.
- conhecer o espaço de trabalho e localizar o backlog criado em **Issues**.
- usar um chat rápido para fazer uma pergunta breve e descartável.

Em seguida, você [iniciará sua primeira sessão de agente][next-lesson] e a usará para exibir uma avaliação por estrelas nos cartões de jogos.

## Recursos

- [Sobre o aplicativo GitHub Copilot][about-copilot-app]
- [Introdução ao aplicativo GitHub Copilot][getting-started]
- [Trabalhar com sessões de agente no aplicativo GitHub Copilot][agent-sessions]

[next-lesson]: ../2-add-star-rating/
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[getting-started]: https://docs.github.com/copilot/how-tos/github-copilot-app/getting-started
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[download-app]: https://gh.io/app
[ghes-sign-in]: https://docs.github.com/enterprise-server@3.22/copilot/copilot-on-ghes/sign-in-on-copilot-app
