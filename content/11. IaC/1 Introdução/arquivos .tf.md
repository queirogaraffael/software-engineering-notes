O Terraform **lê todos os arquivos** `**.tf**` **no diretório atual como se fossem um só grande arquivo**. Ele **combina tudo internamente**, independentemente do nome dos arquivos ou da ordem em que aparecem no sistema de arquivos.
Por exemplo, se você tiver isso no mesmo diretório:
- `main.tf` → define recursos (como `aws_instance`, `google_compute_instance`, etc.)
- `variables.tf` → define variáveis (`variable "region" { ... }`)
- `outputs.tf` → define saídas (`output "ip" { ... }`)
- `provider.tf` → define o provedor (`provider "aws" { ... }`)
O Terraform vai **juntar tudo e tratar como um único bloco de configuração**. É como se fosse tudo colado num arquivo só antes de interpretar.
Isso permite que você **organize melhor** seu código Terraform, separando responsabilidades (boas práticas de modularização).