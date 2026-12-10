Existem três arquiteturas principais para o armazenamento de dados: DAS, NAS e SAN. Cada uma possui características e finalidades distintas.
---
### **DAS (Direct-Attached Storage)**
DAS significa "Armazenamento de Conexão Direta". Refere-se a qualquer unidade de armazenamento que é conectada diretamente a uma máquina. Exemplos comuns incluem discos rígidos (HDs), unidades de estado sólido (SSDs), unidades ópticas e pen drives.
---
### **NAS (Network-Attached Storage)**
NAS, ou "Armazenamento Conectado em Rede", é um servidor de armazenamento autônomo que é acessado através da rede.
- **Características:**
	- Existem modelos para diferentes finalidades, desde o uso doméstico e em pequenos escritórios (SOHO - Small Office, Home Office) até soluções para grandes empresas.
	- Internamente, possui várias baias para a instalação de unidades de armazenamento como HDs e SSDs.
---
### **SAN (Storage Area Network)**
Uma SAN, ou "Rede de Área de Armazenamento", é uma arquitetura que junta várias unidades de armazenamento externas para serem conectadas a uma máquina.
- **Características:**
	- A conexão é realizada por meio de uma porta especial, geralmente disponível em uma placa de expansão instalada na máquina.
	- Permite que a máquina acesse todas as unidades como se fossem um único disco rígido gigante instalado localmente.
	- Os padrões mais comuns para este tipo de conexão são InfiniBand, iSCSI e Fibre Channel (FC).
---
### **Comparativo: DAS vs. NAS**
|   |   |   |
|---|---|---|
|Característica|DAS (Direct-Attached Storage)|NAS (Network-Attached Storage)|
|**Acesso**|Mais rápido, pois o acesso é local.|Mais lento, pois o acesso é feito via rede.|
|**Funcionamento**|Requer uma máquina para funcionar.|É autônomo, não dependendo de outra máquina.|
|**Praticidade de Compartilhamento**|Menos prático para compartilhar arquivos na rede.|Mais prático para compartilhar arquivos na rede.|
|**Segurança de Compartilhamento**|Menos seguro para o compartilhamento de arquivos.|Mais seguro para o compartilhamento de arquivos.|