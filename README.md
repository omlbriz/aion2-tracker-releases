# AION 2 Tracker

Contador de loot do AION 2: Kina, mobs, Abyss Points e itens por sessão, com histórico e um overlay por cima do jogo.

## Baixar

Pegue o **AION2-Tracker-Setup.exe** na [última release](../../releases/latest) e rode. O app se atualiza sozinho: quando sair versão nova, aparece um botão "Atualizar agora".

## Requisitos

- Windows 10/11 64 bits
- [Npcap](https://npcap.com) (o instalador avisa se faltar; instale com as opções padrão)
- Jogo em modo janela ou sem borda para ver o overlay

## Como funciona

O tracker só **escuta** o tráfego que o servidor do jogo manda para o seu PC (como o Shugo.GG). Não envia nada ao jogo, não lê a memória e não mexe no cliente.

Os seus dados ficam em `%LOCALAPPDATA%\Aion2Tracker`.

## Deu problema?

Zipe a pasta `%LOCALAPPDATA%\Aion2Tracker` e mande junto com a descrição do que aconteceu. Se o app nem abrir, o erro está em `startup_error.txt` nessa pasta.
