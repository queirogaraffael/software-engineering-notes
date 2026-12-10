![[1. Engenharia de Software/attachments/64aaa3d9-16fb-4001-8adb-0f0c13678852/Attachments/Screenshot_from_2026-01-17_15-23-24.png]]
No contexto de redes e segurança (como Firewalls e NACLs), a distinção entre **Stateful** (Com Estado) e **Stateless** (Sem Estado) define como o tráfego de retorno é tratado e como as regras de segurança são aplicadas.
---
## Conceitos Fundamentais
### 1. Stateful (Com Estado)
Um sistema **Stateful** monitora o estado das conexões ativas. Ele possui "memória" sobre as requisições que saíram da rede.
- **Tráfego de Retorno:** Se você permitir o tráfego de saída (ex: uma requisição Web da sua rede local para a Internet), o firewall "lembra" dessa conexão e permite automaticamente o retorno dos dados.
- **Aplicação:** Comumente usado em **Security Groups (SG)** na nuvem (como AWS).
- **Regras:** Você só precisa configurar a regra de **ida**. A volta é implícita.
### 2. Stateless (Sem Estado)
Um sistema **Stateless** não guarda histórico. Ele avalia cada pacote de dados de forma isolada, sem saber se ele faz parte de uma conversa já iniciada.
- **Tráfego de Retorno:** O sistema não sabe que o pacote que está chegando é uma resposta a algo que saiu.
- **Aplicação:** Comumente usado em **Network Access Control Lists (NACL)**.
- **Regras:** É obrigatório criar **duas regras**: uma para permitir a saída (Inbound) e outra específica para permitir o retorno (Outbound).
---
## Comparativo Técnico
|   |   |   |
|---|---|---|
|**Característica**|**Stateful (Ex: Security Group)**|**Stateless (Ex: NACL)**|
|**Memória de Conexão**|Sim, rastreia o estado|Não, avalia pacote por pacote|
|**Configuração de Regras**|Unidirecional (apenas origem)|Bidirecional (ida e volta)|
|**Complexidade**|Mais simples de gerenciar|Mais complexo e detalhado|
|**Performance**|Leve overhead para manter a tabela de estados|Alta performance (filtragem rápida)|
---
## Anatomia do Tráfego (Exemplo Prático)
Com base no diagrama fornecido, veja como o tráfego se comporta ao acessar um servidor Web (`Porta 80`):
1. **Origem (Local):** `172.16.1.1` com uma porta alta aleatória (ex: `65510`).
2. **Destino (Internet):** `54.1.2.3` na porta `80`.
3. **No Firewall Stateless:**
	- **Regra 1:** Deve permitir `172.16.1.1` -> `Any` na porta `80`.
	- **Regra 2 (Retorno):** Deve permitir `54.1.2.3` -> `172.16.1.1` nas portas altas de retorno. Sem esta regra, a conexão falha.
---
## Dicas para o Notion

> Dica de Ouro: Em ambientes de nuvem como a AWS, os Security Groups são Stateful (facilitam o dia a dia), enquanto as NACLs são Stateless (oferecem uma camada extra de bloqueio bruto na sub-rede).