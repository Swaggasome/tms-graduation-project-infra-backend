# tms-graduation-project-infra-setup

Bootstrap-репозиторий для первичной подготовки backend под Terraform state в Yandex Cloud.

Репозиторий создаёт:

- сервисный аккаунт для доступа к Object Storage;
- IAM-права `storage.editor` для сервисного аккаунта;
- static access key / secret key;
- S3-compatible bucket в Yandex Object Storage для хранения Terraform state.

Этот репозиторий рекомендуется запускать **локально один раз**, до запуска основного репозитория `tms-graduation-project-infra`.

---

## Зачем нужен bootstrap

Основной репозиторий `tms-graduation-project-infra` использует remote backend:

```hcl
terraform {
  backend "s3" {
    endpoints = {
      s3 = "https://storage.yandexcloud.net"
    }

    bucket = "terraform-state-bucket-for-tms-guardian-project"
    region = "ru-central1-a"
    key    = "lab/terraform.tfstate"

    skip_region_validation      = true
    skip_credentials_validation = true
    skip_requesting_account_id  = true
    skip_s3_checksum            = true
    use_path_style              = true
  }
}
