<p align="center">
  <a href="https://squarecloud.app/pt-br/bots/discord"><img alt="Bot de sorteio para Discord: Sorteios com prazo e ganhadores, no Discord" src="https://cdn.squarecloud.app/png/github/cover/bot-de-sorteio.png" width="100%"></a>
</p>

# Bot de sorteio para Discord em Python

> **In English:** a Discord giveaway bot in Python (discord.py), with slash commands, timed draws and random winners. The README is in Portuguese because the project comes from a YouTube tutorial in Portuguese.

Bot de sorteios feito com [discord.py](https://discordpy.readthedocs.io/en/stable/): você define o prêmio, a duração e o número de ganhadores, os membros entram por um botão, e o bot encerra o sorteio sozinho e anuncia quem ganhou no canal. O código foi escrito passo a passo em um vídeo do canal da **Square Cloud** e está pronto para hospedar.

**[Assista ao vídeo](https://youtu.be/naDV10shTFQ)** · [Hospede o bot](#como-hospedar-na-square-cloud) · [Rode no seu computador](#rodando-no-seu-computador)

<table>
<tr>
<td width="33%" valign="top"><picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.squarecloud.app/png/github/tile/gift-dark.png"><img alt="Um presente" src="https://cdn.squarecloud.app/png/github/tile/gift-light.png" width="100%"></picture><br><b>Defina o prêmio</b><br>Prêmio, duração e de 1 a 20 ganhadores.</td>
<td width="33%" valign="top"><picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.squarecloud.app/png/github/tile/waiting-dark.png"><img alt="Um relógio" src="https://cdn.squarecloud.app/png/github/tile/waiting-light.png" width="100%"></picture><br><b>Prazo automático</b><br>De 10 segundos a 15 dias, encerra sozinho.</td>
<td width="33%" valign="top"><picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.squarecloud.app/png/github/tile/team-dark.png"><img alt="Três participantes" src="https://cdn.squarecloud.app/png/github/tile/team-light.png" width="100%"></picture><br><b>Um botão para entrar</b><br>Clicar de novo sai do sorteio.</td>
</tr>
</table>

| Do que você precisa | |
| --- | --- |
| Memória | 256 MB de RAM |
| Plano | [Hobby](https://squarecloud.app/pt-br/pricing) ou superior |
| Linguagem | Python 3.10 ou mais recente, com discord.py 2.7 |
| Banco de dados | Nenhum: os sorteios ativos ficam na memória do bot |

## Comandos

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.squarecloud.app/png/github/band/sorteio-dark.png"><img alt="O prêmio, o prazo e os ganhadores" src="https://cdn.squarecloud.app/png/github/band/sorteio-light.png" width="100%"></picture></p>

| Comando | O que faz |
| --- | --- |
| `/sorteio` | Inicia um sorteio com `premio`, `duracao` (como `30s`, `10m`, `2h` ou `1d`, de 10 segundos a 15 dias) e `ganhadores` (de 1 a 20) |
| `/cancelar_sorteio` | Cancela o sorteio ativo do canal |

Só quem tem o cargo definido em `CARGO_MANAGER` pode usar os dois. Para participar, basta clicar no botão **Participar**; clicar de novo sai do sorteio.

> [!NOTE]
> Os sorteios ativos ficam só na memória: se o bot reiniciar, eles se perdem. Evite reiniciar a aplicação com um sorteio em andamento.

## Como hospedar na Square Cloud

### 1. Crie sua conta e escolha um plano

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.squarecloud.app/png/github/band/account-dark.png"><img alt="A sua conta, o plano e o pagamento" src="https://cdn.squarecloud.app/png/github/band/account-light.png" width="100%"></picture></p>

1. Cadastre-se na [página de cadastro da Square Cloud](https://squarecloud.app/pt-br/signup) com o seu e-mail.
2. Escolha um plano. A hospedagem precisa de um plano ativo, e o envio do projeto pede um. Este bot usa só **256 MB de RAM**: o **plano Hobby** é suficiente e ainda sobra espaço para outros bots. Compare todos na [página de planos](https://squarecloud.app/pt-br/pricing).

### 2. Crie o bot no Discord

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.squarecloud.app/png/github/band/bot-dark.png"><img alt="O bot no Discord, o token e o convite" src="https://cdn.squarecloud.app/png/github/band/bot-light.png" width="100%"></picture></p>

1. No [Discord Developer Portal](https://discord.com/developers/applications), clique em **New Application** e dê um nome ao bot.
2. Na aba **Bot**, clique em **Reset Token** e copie o token. Guarde-o em segredo: ele controla o seu bot.
3. Na mesma aba, em **Privileged Gateway Intents**, ative **Presence Intent**, **Server Members Intent** e **Message Content Intent**.
4. Convide o bot para o seu servidor: em **OAuth2 > URL Generator**, marque `bot` e `applications.commands`, dê as permissões **Send Messages** e **Embed Links** e abra o link gerado.

### 3. Prepare o projeto

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.squarecloud.app/png/github/band/download-dark.png"><img alt="Do repositório para um arquivo zip" src="https://cdn.squarecloud.app/png/github/band/download-light.png" width="100%"></picture></p>

1. No topo desta página, clique em **Code > Download ZIP** e extraia o arquivo.
2. Abra a pasta extraída, selecione **todos os arquivos dentro dela** e compacte-os em um novo `.zip`. Compacte os arquivos, não a pasta: o `squarecloud.app` precisa ficar na raiz do zip.

### 4. Envie para a Square Cloud

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.squarecloud.app/png/github/band/upload-dark.png"><img alt="O zip sobe e a aplicação fica online" src="https://cdn.squarecloud.app/png/github/band/upload-light.png" width="100%"></picture></p>

1. Abra a [página de nova aplicação](https://squarecloud.app/pt-br/dashboard/new) e solte nela o `.zip` que você criou.
2. Em **Variáveis de ambiente**, adicione:

   | Variável | Valor |
   | --- | --- |
   | `TOKEN` | O token do bot (passo 2) |
   | `CARGO_MANAGER` | O ID do cargo que pode criar e cancelar sorteios |

3. Clique em **Realizar o deploy**.

> **Como copiar um ID no Discord:** ative o **Modo de desenvolvedor** em **Configurações > Avançado**, clique com o botão direito no cargo, canal ou usuário e escolha **Copiar ID**.

### 5. Teste o bot

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.squarecloud.app/png/github/band/test-dark.png"><img alt="O bot responde no Discord e os logs mostram" src="https://cdn.squarecloud.app/png/github/band/test-light.png" width="100%"></picture></p>

Com o cargo definido em `CARGO_MANAGER`, use `/sorteio` em um canal do seu servidor e `/cancelar_sorteio` para cancelá-lo. Se o bot não responder, abra a aplicação no [dashboard da Square Cloud](https://squarecloud.app/pt-br/dashboard) e confira os logs. O [guia de bots do Discord](https://docs.squarecloud.app/pt-br/tutorials/bots/discord) tem mais detalhes, e [esta página](https://docs.squarecloud.app/pt-br/platform/troubleshooting/discord-bot-errors) explica os erros mais comuns.

## Rodando no seu computador

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.squarecloud.app/png/github/band/local-dark.png"><img alt="O terminal, as variáveis e o bot no Discord" src="https://cdn.squarecloud.app/png/github/band/local-light.png" width="100%"></picture></p>

1. Instale as dependências: `pip install -r requirements.txt`
2. Copie o arquivo `.env.example` para `.env` e preencha as variáveis. O `.env` fica fora do Git: nunca publique o seu token.
3. Rode o bot: `python main.py`

## Ajuda e contribuição

- Dúvidas sobre hospedagem: [suporte da Square Cloud](https://squarecloud.app/pt-br/support) ou a [comunidade no Discord](https://discord.gg/squarecloudofc).
- Um problema neste projeto: abra uma issue ou um pull request neste repositório.
- Uma falha de segurança: avise em particular, como explica a [política de divulgação de vulnerabilidades](https://squarecloud.app/pt-br/legal/disclosure).

Mais projetos prontos para hospedar: [Square Cloud Education](https://github.com/squarecloud-education).

<p align="center">
  <a href="https://squarecloud.app/pt-br/signup"><img alt="Square Cloud: hospedagem em nuvem all-in-one. Aplicações, bancos de dados, armazenamento, rede e IA em um só lugar" src="https://cdn.squarecloud.app/png/github/cover/footer-pt.png" width="100%"></a>
</p>
