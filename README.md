# Terraform GitHub — практическая работа №13

Проект управляет учебным репозиторием GitHub, защитой ветки `main`,
доступом коллаборатора и webhook.

Скопируйте шаблон переменных.

```bash
cp terraform.tfvars.example terraform.tfvars
```

Замените заглушки в `terraform.tfvars` своими значениями. Создайте
краткосрочный GitHub personal access token (classic) с правами `public_repo`
и `read:org` и передайте его через переменную окружения.

```bash
read -r -s -p 'GitHub token: ' GITHUB_TOKEN
printf '\n'
export GITHUB_TOKEN
```

Для нового развёртывания имя `devops-terraform-lab` должно быть свободно.
Для управления существующими ресурсами используйте исходный state
или импортируйте объекты. Клонирование репозитория не восстанавливает state.

Инициализируйте проект и просмотрите план.

```bash
terraform init
terraform plan -out=lab.tfplan
terraform show lab.tfplan
```

После проверки состава изменений примените сохранённый план.

```bash
terraform apply lab.tfplan
```
