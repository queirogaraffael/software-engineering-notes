## **Decisão**
Estruturar um pipeline de CI/CD utilizando uma única instância EC2 como ambiente de execução da aplicação, conectando jobs de teste remotamente ao IP dessa instância para simular, de forma controlada, um ambiente de integração end-to-end.
### **Contexto**
Durante meu estágio na Compass UOL, recebi o desafio de integrar os testes automatizados já construídos a uma esteira de CI/CD. O projeto tinha potencial de se tornar público como portfólio, o que tornava a entrega ainda mais relevante.
Os recursos disponíveis eram limitados: uma única instância EC2, sem acesso a ECS, sem infraestrutura como código (Terraform não estava no escopo) e sem ambiente de staging dedicado. A EC2 precisava ser provisionada manualmente.
Um fator crítico de contexto: eu não tinha conhecimento prévio sobre pipelines de CI/CD no início desse desafio. A primeira etapa do trabalho foi compreender o que deveria ser construído, estudar a lógica de pipelines e só então projetar uma solução viável dentro das restrições existentes. A decisão arquitetural descrita aqui foi tomada após esse processo de aprendizado, não antes dele.
### **Opções Consideradas**
**Opção 1 — Executar todos os testes localmente, sem ambiente remoto**  
Simples de implementar, mas não oferecia nenhuma validação real da aplicação em execução em um ambiente externo. Descartada por não agregar valor real ao pipeline.
**Opção 2 — Usar a EC2 tanto para hospedar a aplicação quanto para executar os testes na mesma máquina**  
Reduzia a complexidade de rede, mas misturava responsabilidades em uma única instância, dificultava o isolamento de falhas e não simulava minimamente a separação entre ambiente de aplicação e ambiente de testes. Descartada por comprometer a integridade dos resultados.
**Opção 3 — Usar a EC2 exclusivamente para hospedar a aplicação via Docker Compose, e conectar os jobs de teste remotamente ao IP da instância**  
Separava as responsabilidades: a EC2 atuava como runtime da aplicação, enquanto os jobs de Postman e k6 rodavam no pipeline e se conectavam à instância pelo IP. Isso preservava a separação de camadas e produzia testes end-to-end com uma aplicação genuinamente em execução em ambiente remoto.
### **Decision Made**
A Opção 3 foi escolhida. O pipeline foi estruturado nos seguintes jobs:
1. Execução dos testes unitários da aplicação
2. Análise estática com SonarQube
3. Build e push da imagem Docker para o Docker Hub
4. Conexão SSH à EC2 (já provisionada manualmente) e upload do `docker-compose.yml`
5. Inicialização dos containers na EC2
6. Job de testes funcionais com Postman, conectado ao IP da EC2
7. Job de testes de performance com k6, conectado ao IP da EC2
8. Job de teardown: remoção dos arquivos enviados à EC2
### **Trade-offs**
Ganhos:
- Separação clara de responsabilidades entre jobs
- Testes end-to-end executados contra uma aplicação real em ambiente remoto, o que se aproximava funcionalmente de um ambiente de staging
- Cobertura de qualidade em múltiplas dimensões: testes unitários, análise estática, testes funcionais e de performance
Sacrifícios:
- Ausência de IaC: o provisionamento manual da EC2 introduzia risco operacional e não era reproduzível de forma confiável
- O processo de "deploy" era destrutivo, pois parar todos os containers e reiniciar do zero não é uma prática adequada para produção real (mesmo que para uma EC2 voltada só para testes)
- Nenhuma estratégia de rollback
- Ambiente único sem isolamento entre execuções de pipeline concorrentes
- A API apresentava problemas que impediam a aprovação no job do SonarQube. Para validar o fluxo principal do pipeline (deploy na EC2 e execução dos testes funcionais e de performance), o job do Sonar precisava ser temporariamente removido. Isso evidencia uma limitação real do ambiente: a ausência de um mecanismo de quality gate flexível que permitisse continuar o pipeline mesmo com falhas não críticas de análise estática
### Resultado
A esteira foi entregue e funcional dentro das restrições disponíveis. Em retrospecto, a separação dos jobs e a decisão de usar a EC2 exclusivamente como runtime da aplicação foram escolhas arquiteturalmente válidas, mesmo considerando as limitações do ambiente. O maior aprendizado não foi apenas técnico, foi a capacidade de compreender um domínio completamente novo (CI/CD), estruturar uma solução lógica dentro de restrições reais e entregar algo que funcionava e tinha valor demonstrável.