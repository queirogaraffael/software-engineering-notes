Sim! A distinção entre **VPC pública e privada** na AWS é feita na configuração das **subnets** dentro da VPC. O que define se uma subnet é pública ou privada é a configuração de **tabela de rotas** e a presença (ou ausência) de um **Internet Gateway (IGW)**.
### 🔹 Como definir subnets públicas e privadas?
1. **Subnet Pública**
	- Possui um **Internet Gateway (IGW)** associado à tabela de rotas.
	- A tabela de rotas deve ter uma entrada direcionando o tráfego externo (`0.0.0.0/0`) para o **IGW**.
	- As instâncias dentro dessa subnet podem receber **IPs públicos** e se comunicar diretamente com a internet.
2. **Subnet Privada**
	- **Não tem** rota direta para um **Internet Gateway**.
	- O tráfego para a internet pode passar por um **NAT Gateway** (caso seja necessário que as instâncias acessem serviços externos, sem ficarem expostas).
	- As instâncias **não recebem IP público** automaticamente.
### 🌍 Exemplo de Configuração:
- Uma **VPC** com duas subnets:
	- `subnet-publica-1` → Possui rota para IGW (pública)
	- `subnet-privada-1` → Possui rota apenas dentro da VPC e para um NAT Gateway (privada)
  
[[Como criar uma rede pública]]