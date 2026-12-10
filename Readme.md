# 🐙 Git e GitHub

O **Git** é uma ferramenta de versionamento para projetos de software. Ele permite tirar *snapshots* ("fotos") do projeto sempre que ocorre uma mudança. Essas snapshots são chamadas de **commits**.

---

## 📑 Sumário

- [🤔 Por que usar o Git?](#-por-que-usar-o-git)
- [📂 Status de um arquivo](#-status-de-um-arquivo)
- [⚙️ Configurações globais](#️-configurações-globais)
- [🆕 Criar um projeto](#-criar-um-projeto)
- [🔍 Verificar o status](#-verificar-o-status)
- [➕ Adicionar arquivos/mudanças ao projeto](#-adicionar-arquivosmudanças-ao-projeto)

---

## 🤔 Por que usar o Git?

O controle de versão é importante: sem ele, há risco de perda de trabalho. Imagine uma empresa de software que lançou uma nova versão do sistema e, na hora de subir para produção, essa nova versão apresentou um erro. Como resolver isso de forma rápida e eficiente sem controle de versão?

Uma alternativa seria fazer uma cópia do software e realizar as mudanças na cópia em vez de na produção. Porém, uma cópia pode ser muito pesada e trabalhosa — imagine ter que copiar um banco de dados enorme. Isso não é nada prático.

O Git permite tirar snapshots do estado atual do projeto que está em produção. Cada snapshot é salva por meio de um commit e, caso dê algum erro nas mudanças, a versão salva pode ser restaurada.

Além das snapshots, o Git oferece as **branches** para trabalhar de maneira flexível e colaborativa. Usando branches, vários desenvolvedores podem fazer mudanças com mais segurança e trabalhar no mesmo projeto de diferentes lugares do mundo.

---

## 📂 Status de um arquivo

Para entender melhor o Git, precisamos saber em quais estados um arquivo pode estar:

| Estado | Descrição |
|---|---|
| 🆕 **Untracked** | O arquivo foi criado no repositório, mas ainda não foi adicionado ao Git. |
| ✅ **Unmodified** | O arquivo já é rastreado pelo Git e não sofreu alterações desde o último commit. |
| ✏️ **Modified** | O arquivo foi editado/modificado, mas ainda não foi adicionado ao *stage*. |
| 📦 **Staged** | O arquivo foi marcado para ser incluído no próximo snapshot (commit). |

> 💾 **Committed:** significa que o arquivo modificado foi salvo localmente no repositório (diretório `.git`).

---

## ⚙️ Configurações globais

Após instalar o Git, é necessário realizar duas configurações globais para conseguirmos fazer commits:

```bash
git config --global user.name "Seu Nome"
git config --global user.email "seu-email@exemplo.com"
```

---

## 🆕 Criar um projeto

Agora, vamos criar um projeto para iniciar no GitHub.

> 💡 Estou usando o **CachyOS**, que já vem com o Git instalado. Caso você esteja usando Windows ou outro sistema operacional, [instale o Git para o seu sistema](https://git-scm.com/install).

Crie uma pasta para o projeto, entre nela e crie um arquivo `Readme.md`:

```bash
mkdir hello
cd hello
nvim Readme.md
```

Agora que temos um diretório com um arquivo criado, vamos criar um repositório Git nele. Para isso, execute o comando abaixo no emulador de terminal:

```bash
git init
```

O comando `git init` cria um diretório `.git` dentro do seu diretório atual. É nele que o Git guarda os commits e todo o histórico do projeto. Se tiver curiosidade, explore o conteúdo do diretório `.git`.

---

## 🔍 Verificar o status

Com o repositório Git configurado, vamos verificar o seu status:

```bash
git status
```

O comando `git status` informa que existe o arquivo `Readme.md` com o status **Untracked**, ou seja, o arquivo criado ainda não foi adicionado ao Git nem commitado.

---

## ➕ Adicionar arquivos/mudanças ao projeto

Após um arquivo ser criado e/ou modificado, é necessário verificar o status e adicionar o arquivo ao Git para salvar as mudanças. Isso faz com que o arquivo passe para o status **Staged**.

Sempre que um arquivo é modificado, o Git reconhece a alteração e informa que ela ainda não foi adicionada ao *stage*.

```bash
git add Readme.md   # adiciona um arquivo específico
git add .           # adiciona todos os arquivos modificados
git status          # verifica o status
```

As mudanças no arquivo `Readme.md` agora estão *staged*. Isso quer dizer que o Git já sabe sobre elas, mas elas ainda não foram gravadas permanentemente no repositório, pois ainda não fizemos o commit.

---

🔗 Saiba mais em [ranilira.com.br](https://ranilira.com.br)
