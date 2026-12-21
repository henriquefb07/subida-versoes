# Subida · versões

Este repositório guarda só os **instaladores** do app Subida, publicados no GitHub Releases. Ele não tem código, chaves nem senhas.

O app procura aqui a versão mais nova e oferece a atualização sozinho (seções 2 e 7.4 do projeto). Por isso este repositório precisa ser **público**: o app baixa os arquivos sem chave.

## O que cada versão traz

| Arquivo | Para quê |
|---|---|
| `Subida-<versão>-android.apk` | Android (celular e tablet). Instala por cima da versão anterior, porque a assinatura é a mesma. |
| `Subida-<versão>-windows-setup.exe` | Windows. Instala só para o usuário, sem pedir administrador. |

**Primeira instalação.**
- **Android:** baixe o APK da versão mais recente em **Releases** e permita a instalação de fontes desconhecidas.
- **Windows:** rode o instalador. Na primeira abertura, o Windows mostra um aviso porque o app não é assinado por uma loja: clique em "Mais informações" e depois em "Executar assim mesmo".

**Atualizações seguintes:** o próprio app avisa e instala.

## Como as versões chegam aqui

Quem publica é o workflow `versoes.yml` do repositório do código, `henriquefb07/subida`, numa tag `v<versão>`. Ele usa o segredo `VERSOES_TOKEN`, um token com permissão de escrita só neste repositório.
