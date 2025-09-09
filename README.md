## Configuração inicial

```
git config --global user.name "Seu Nome"
git config --global user.email "seuemail@exemplo.com"
git config --list

```

## Criar ou clonar repositorio

```
git init
git clone <url-do-repositorio>

```

## Status e Informações

```
git status
git log
git log --oneline --graph --decorate --all
git show <commit>

```

## Adicionar arquivos

```
git add <arquivo>
git add .
git commit -m "mensagem do commit"
git commit -am "add e commit em um só comando"

```

## Atualizando repositorio remoto

```
git remote -v
git remote add origin <url>
git push -u origin main
git pull origin main
git fetch origin


```

## Email utilizado na EBAC: guilhermemoreno200@gmail.com
