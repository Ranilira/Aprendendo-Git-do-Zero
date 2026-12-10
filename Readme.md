# Github

O git é uma ferramenta para apoiar o versionamento para projetos de software, permitindo realizar snapshots ("fotos") cada vez que ocorre uma mudanças, essas snapshots
são chamadas de Git commit.

- Por que usar o Git?

Controle de versão é importante, sem o controle de versão, tem riscos de perca de trabalho, imagine: numa empresa de software onde foi realizado uma nova versão do software e na hora de salvar e subir para produção, essa versão nova deu algum erro, como resolvemos isso sem controle de versionamento de uma forma rápida e eficiente? 
Fazer uma cópia do software e realizar as mudanças na cópia em vez da produção, mas uma cópia pode ser muito pesada e trabalhosa, ter que realizar uma cópia de um banco de dados enorme, isso não é muito prático.

O git permite realizar as snapshots do estado atual do projeto que está em produção, essa snapshot é salva e pode ser commitada para ser salva e caso dê algum erro nas mudanças, a versão salva pode ser restaurada.
Além da snapshots, o GIt oferece as #branches# para trabalhar de uma maneira flexivel e colaborativa, usando branches, vários desenvolvedores podem fazer mudanças mais seguras e trablahar no mesmo projeto de lugares diferente do mundo.


##Status de um Arquivo

Para entender melhor o git, precisamos lembrar que o git possui 4 estados que os arquivos podem estar: 

- Untreacked que um arquivo foi criado em um repositório e não foi adicionado no git.
- Unmodified que um arquivo foi adicionado no repositório e não foi staged.
- Modified que um arquivo foi editado\modificado e não foi staged.
- Staged que um arquivo foi marcado para ser commitado no proximo snapshot (commit).
  - Commited significa que o arquivo modificado foi salvo localmente no repositório (diretório .git).


## Configurações globais

APós o git instalado, é necessário realizarmos duas configurações globais para realizarmos os commit.

- git config --global user.name "Your Name"
- git config --global user.email "Your e-mail"

## Criar um projeto

Agora, vamos criar um projeto para iniciar no github.
Estou usando o CachyOS que já vem com o git instalado, caso você esteja usando Windows ou algum outro Sistema Operacional, (instale o git para o seu Sistema.)[https://git-scm.com/install] 

- Criar uma pasta no CachyOS, git-course.
mkdir hello
cd hello
nvim Readme.md

Agora que temos um diretório com um arquivo criado, vamos criar um repositório git no diretório. necessário executar o comando git init no emulador de terminal

git init

O comando **git init** criar um diretório .git dentro do seu diretório atual, cada commit criado é salvo dentro do arquivo index desse diretório, caso tenha curiosidade explore o diretório do .git.

## Verificar o status

Agora que temos um repositório git configurado, vamos verificar o status do repositório
git status
O comando status reporta que tem o arquivo Readme.md para realizar o commit com o status #Modified#, isso quer dizer que o arquivo criado ainda não foi commitado.

## Adicionar o arquivo\mudanças no projeto

Após um arquivo ser criado e\ou modificado, é necessário sempre verificar o status e adicionar o arquivo no git para salvar as mudanças, isso faz com que o arquivo entre no status #Stagged#.
Sempre que um arquivo é modificado, o git reconhece que o arquivo foi modificado e informa que não foi notificado para o git.

git add REadme.md 
git add. 
git status 

As mudanças no arquivo REadme.md são staged. Isso quer dizer que o git agora sabe sobre as mudanças, mas ainda não foi permanentemente gravado no repositório ainda, pois não commitamos.


Testando o fetch

Saiba mais em [ranilira.com.br][https://ranilira.com.br]


