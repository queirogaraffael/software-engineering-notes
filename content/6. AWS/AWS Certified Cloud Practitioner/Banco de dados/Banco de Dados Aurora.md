![[1. Engenharia de Software/attachments/fc851bd8-7b44-491e-ac6d-054183dd6acf/Attachments/Untitled.png|Untitled.png]]
![[1. Engenharia de Software/attachments/2a0efdb6-716c-4d35-a077-ff8d21e0b7f8/Attachments/Untitled.png|Untitled.png]]
![[1. Engenharia de Software/attachments/3b47a880-e787-4926-9fe9-61c529ae6f42/Attachments/Untitled.png|Untitled.png]]
![[1. Engenharia de Software/attachments/1e77ccd3-41d0-445e-9da8-f4a1579b8910/Attachments/Untitled.png|Untitled.png]]
Amazon Aurora é um serviço de banco de dados relacional da AWS (Amazon Web Services), projetado para oferecer alta performance, disponibilidade e escalabilidade. Aurora é compatível com os motores de banco de dados MySQL e PostgreSQL, permitindo que aplicações desenvolvidas para esses sistemas funcionem com pouca ou nenhuma modificação.
### Características do Amazon Aurora
1. **Alta Performance**:
	- **Desempenho Melhorado**: Aurora oferece desempenho até cinco vezes superior ao MySQL padrão e até três vezes superior ao PostgreSQL padrão. Isso é alcançado através de otimizações internas e uma arquitetura de armazenamento distribuída.
	- **Baixa Latência**: Com replicação síncrona e assíncrona, Aurora minimiza a latência de leitura e escrita.
2. **Alta Disponibilidade e Durabilidade**:
	- **Multi-AZ**: Aurora replica automaticamente os dados em três zonas de disponibilidade (AZs), proporcionando alta disponibilidade e resiliência a falhas. Em caso de falha, o Aurora pode se recuperar automaticamente sem perda de dados.
	- **Armazenamento Durável**: Os dados são armazenados em um sistema de armazenamento distribuído e auto-reparável, com armazenamento replicado em seis cópias.
3. **Escalabilidade**:
	- **Escalabilidade Horizontal**: É possível adicionar até 15 réplicas de leitura para atender a demandas crescentes de leitura.
	- **Escalabilidade Automática**: O Amazon Aurora Serverless permite escalar automaticamente a capacidade do banco de dados com base na carga de trabalho, o que é ideal para aplicações com demandas de tráfego variáveis.
4. **Segurança**:
	- **Criptografia**: Aurora oferece criptografia de dados em repouso e em trânsito, usando o AWS Key Management Service (KMS).
	- **Controle de Acesso**: Integração com o AWS IAM e a capacidade de usar VPCs (Virtual Private Clouds) para restringir o acesso à rede.
5. **Facilidade de Uso**:
	- **Compatibilidade com MySQL e PostgreSQL**: Suporte para as versões mais comuns de MySQL e PostgreSQL, permitindo a migração fácil de aplicativos e dados.
	- **Automação de Tarefas Administrativas**: Backup automático, recuperação de falhas, e aplicação de patches.
6. **Custo-Efetividade**:
	- **Pagamento por Uso**: Com o modelo de pagamento por uso, você paga apenas pelo que utiliza, o que pode ser mais econômico do que manter infraestrutura de banco de dados própria.
### Casos de Uso
- **Aplicações de Alta Performance**: Ideal para aplicativos de missão crítica que exigem alta disponibilidade e baixa latência.
- **Sistemas de Análise**: Aurora é adequado para cargas de trabalho de análise de dados devido à sua capacidade de escalar e suportar grandes volumes de leitura.
- **E-commerce e Finanças**: Aplicações com transações frequentes e a necessidade de consistência de dados beneficiam-se da arquitetura resiliente e de alta disponibilidade de Aurora.
Amazon Aurora é uma solução poderosa para organizações que precisam de um banco de dados relacional com a flexibilidade e os benefícios da nuvem, mantendo a compatibilidade com sistemas de gerenciamento de banco de dados populares.