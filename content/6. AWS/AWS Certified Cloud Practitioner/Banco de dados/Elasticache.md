![[1. Engenharia de Software/attachments/c14ec907-4b38-4e1d-9304-7dc9567c1766/Attachments/Untitled.png|Untitled.png]]
Amazon ElastiCache é um serviço de armazenamento em cache gerenciado oferecido pela AWS (Amazon Web Services). Ele facilita a implantação, operação e escalabilidade de caches na memória na nuvem, melhorando o desempenho de aplicações ao fornecer acesso rápido a dados frequentemente consultados. ElastiCache é compatível com os mecanismos de cache de código aberto Redis e Memcached.
### Características do Amazon ElastiCache
1. **Redis e Memcached**:
	- **Redis**: Uma estrutura de dados em memória que oferece suporte para listas, conjuntos ordenados, hashes e outros tipos de dados. Redis é conhecido por suas funcionalidades de persistência de dados, replicação, scripts Lua, TTLs (Time-to-Live) e muito mais.
	- **Memcached**: Um sistema de cache de objetos em memória distribuído que é simples de usar e é ideal para casos de uso de cache de dados que não exigem persistência.
2. **Desempenho**:
	- **Baixa Latência**: ElastiCache armazena dados na memória, permitindo tempos de resposta muito rápidos para consultas frequentes.
	- **Alto Throughput**: Ideal para casos de uso que exigem alta taxa de transferência, como redes sociais, jogos, plataformas de mídia e e-commerce.
3. **Escalabilidade**:
	- **Escalabilidade Horizontal**: É possível dimensionar clusters adicionando ou removendo nós de cache para atender às necessidades de carga.
	- **Shardings e Replicação**: Suporte para fragmentação (sharding) para particionar dados e replicação para aumentar a disponibilidade e a resiliência.
4. **Alta Disponibilidade e Recuperação de Desastres**:
	- **Redis Multi-AZ**: Para o Redis, ElastiCache suporta implantações Multi-AZ com failover automático para garantir alta disponibilidade.
	- **Snapshots e Backups**: Suporte para snapshots e backups, permitindo a recuperação de dados em caso de falhas.
5. **Segurança**:
	- **Criptografia**: Suporte para criptografia em trânsito e em repouso para proteger os dados.
	- **Controle de Acesso**: Integração com AWS Identity and Access Management (IAM) e Virtual Private Cloud (VPC) para controlar o acesso ao cache.
6. **Gerenciamento Simplificado**:
	- **Monitoramento e Alarmes**: Integração com Amazon CloudWatch para monitorar o desempenho e configurar alarmes.
	- **Manutenção Automática**: O ElastiCache gerencia automaticamente atualizações de software e manutenção do sistema.
### Casos de Uso
- **Cache de Sessão**: Armazenar informações de sessão de usuário para aplicativos web, melhorando a velocidade de acesso e a experiência do usuário.
- **Cache de Resultados de Consulta**: Cache de resultados de consultas frequentes a bancos de dados, reduzindo a carga nos bancos de dados primários e melhorando o desempenho.
- **Contagem de Votos e Análise em Tempo Real**: Utilização em sistemas de contagem de votos e aplicações que exigem análise em tempo real, onde a latência é crítica.
- **Rankings e Leaderboards**: Uso em jogos e plataformas sociais para armazenar e acessar rapidamente dados de ranking.
Amazon ElastiCache é uma solução ideal para melhorar o desempenho e a escalabilidade de aplicações, especialmente em cenários onde o tempo de resposta rápido é crucial. Ele é amplamente utilizado para reduzir a carga em bancos de dados relacionais e outros sistemas de armazenamento persistente.