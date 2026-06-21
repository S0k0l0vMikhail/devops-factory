1. генерации ssh ключа на сервере 
генерация ключа на киенте: ssh-keygen -t ed25519 -C "new_key_for_project" -f ~/.ssh/id_ed25519_devops_factory
копирования открытого ключа на сервер ssh-copy-id -i ~/.ssh/id_ed25519_devops_factory.pub user@server.com
