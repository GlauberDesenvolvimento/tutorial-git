**Comandos utilizados no projeto**

---
- ssh-keygen *(Cria as chaves pública e privada para clonar repositório hospedado via ssh)*

- git clone git@url-repositorio:nome-projeto/repositorio.git *(clona o projeto via ssh)*

- git clone https://usuario@url-repositorio/url-git/repositorio.git *(clona o projeto via https)*

- git init nome-projeto *(Cria um novo projeto git no repositório local)*

- git config --global user.name "Nome Sobrenome" *(configura a variável global "nome do usuário" que faz as publicações do git no reposiório)*

- git config --global user.email "email@gmail.com" *(configura a variável global "email do usuário" que faz as publicações do git no repositório)*

- git remote add origin *(apenas após clonado o projeto, com o o bash na pasta, cria um repositório local chamado origin)*

- git checkout -b release/producao *(cria localmente a branch release/producao)*

- git checkout master *(muda localmente para a branch release/producao)*

- git status *(verifica o que foi alterado e o que foi acionado para realizar o commit)*

- git add . *(adiciona todos os arquivos alterados para serem comitados)*

- git add index.html *(adiciona somente o arquivo index.html para ser comitado)*

- git add js/ *(adiciona a pasta js/ para ser comitada)*

- git reset . *(remove tudo o que foi adicionado para ser comitado)*

- git reset index.html *(remove apenas o arquivo index.html que foi adicionado para ser comitado)*

- git commit -m "descrição do que foi feito" *(comita no repositório local origin os arquivos com uma mensagem descritiva)*

- git reset HEAD~1 *(desfaz o último commit)*

- git pull origin master *(puxa tudo que foi feito na master para o repositório local origin)*

- git push origin release/producao *(empurra tudo o que foi comitado em origin na branch release/producao e a cria no repositorio de hospedagem)*

- ./routines/CommitPushAndPull.sh branch "Mensagem do commit" *(executa a rotina de puxar, empurrar e comitar com os parâmetros branch e mensagem)*