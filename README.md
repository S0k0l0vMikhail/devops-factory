1. генерации ssh ключа на сервере 
генерация ключа на киенте: ssh-keygen -t ed25519 -C "new_key_for_project" -f ~/.ssh/id_ed25519_devops_factory
копирования открытого ключа на сервер ssh-copy-id -i ~/.ssh/id_ed25519_devops_factory.pub user@server.com

2. настройки автора и его емайл в git
git config --global user.name "Ivan Petrov"
git config --global user.email "ivan@example.com"

3. основных консольных команд необходимых для публикации кода в github
mkdir devops-factory
cd devops-factory
git init 
nano README.md
git add .
git commit -m "commit message"

git remote add origin https://github.com/ваш_username/имя_репозитория.git
git branch -M main
git push -u origin main

STEP-033 commit signature
git config --global gpg.format ssh

git config --global user.signingkey ~/.ssh/id_ed25519_*.pub // можно использовать тот же ключ или другой

git config --global commit.gpgsign true
