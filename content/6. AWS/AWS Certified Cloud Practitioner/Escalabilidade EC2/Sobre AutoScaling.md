![[1. Engenharia de Software/attachments/4d7e198e-dea1-4938-ac3d-105bad33210b/Attachments/Untitled.png|Untitled.png]]
O **Auto Scaling** da AWS é um serviço que permite ajustar automaticamente a capacidade de recursos computacionais para manter o desempenho e a eficiência de custo de suas aplicações na nuvem. Ele é essencial para gerenciar a infraestrutura de maneira flexível, escalando recursos para cima ou para baixo com base nas necessidades de carga de trabalho. O Auto Scaling pode ser aplicado a várias camadas da infraestrutura, incluindo instâncias Amazon EC2, contêineres ECS, e bancos de dados Amazon DynamoDB.
### Componentes do Auto Scaling
1. **Grupos de Auto Scaling**:
	- **Descrição**: Um grupo de Auto Scaling é um conjunto de instâncias EC2 que são gerenciadas como uma única unidade. Ele define a quantidade mínima, máxima e desejada de instâncias a serem executadas.
	- **MinSize, MaxSize e DesiredCapacity**:
		- **MinSize**: Número mínimo de instâncias que o grupo deve manter.
		- **MaxSize**: Número máximo de instâncias que o grupo pode ter.
		- **DesiredCapacity**: Número desejado de instâncias, que o Auto Scaling tenta manter.
2. **Políticas de Auto Scaling**:
	- **Descrição**: Políticas que definem quando e como o grupo de Auto Scaling deve ajustar o número de instâncias. Existem dois tipos principais de políticas:
		- **Baseadas em Métricas**: Ajustam a capacidade com base em métricas específicas, como uso de CPU, tráfego de rede ou métricas personalizadas.
		- **Baseadas em Tarefas**: Ajustam a capacidade com base em horários predefinidos ou eventos, como lançamento de uma nova campanha ou lançamento de produto.
3. **Escala Horizontal vs. Escala Vertical**:
	- **Escala Horizontal**: Adiciona ou remove instâncias EC2, o que é o foco principal do Auto Scaling.
	- **Escala Vertical**: Aumenta ou diminui o tamanho das instâncias (ex: de uma t3.medium para uma t3.large). Embora o Auto Scaling se concentre mais na escala horizontal, você pode ajustar manualmente o tipo de instância se necessário.
### Benefícios do Auto Scaling
1. **Elasticidade**:
	- Permite que suas aplicações se ajustem automaticamente a variações na carga de trabalho, aumentando os recursos durante picos de demanda e reduzindo-os quando a demanda diminui.
2. **Alta Disponibilidade**:
	- Ao configurar o Auto Scaling para operar em múltiplas Zonas de Disponibilidade (AZs), você pode garantir que sua aplicação continue funcionando mesmo se uma AZ falhar. O Auto Scaling pode substituir automaticamente instâncias com falha e distribuir a carga de trabalho entre as instâncias saudáveis restantes.
3. **Eficiência de Custo**:
	- O Auto Scaling ajuda a otimizar os custos ao garantir que você só pague pelos recursos que realmente precisa. Ele reduz o número de instâncias durante períodos de baixa demanda, evitando custos desnecessários.
4. **Facilidade de Configuração e Gerenciamento**:
	- A integração com outros serviços da AWS, como o Elastic Load Balancing (ELB) e o Amazon CloudWatch, facilita a configuração e o gerenciamento do Auto Scaling. As políticas de escala são definidas com base em métricas monitoradas pelo CloudWatch, permitindo ajustes automáticos em tempo real.
### Configuração e Gestão
1. **Definição de Métricas e Alarmes**:
	- Use o Amazon CloudWatch para definir métricas e alarmes que acionam políticas de Auto Scaling. Por exemplo, você pode criar uma política para adicionar instâncias quando a utilização média da CPU exceder 70% por um determinado período.
2. **Configurações de Escala e Regras**:
	- Configure políticas de Auto Scaling para ajustar a capacidade com base em eventos, como mudanças no tráfego de usuários ou no horário do dia.
3. **Monitoração e Ajuste**:
	- Monitore o desempenho do Auto Scaling e ajuste as políticas conforme necessário para otimizar o desempenho e os custos. Isso inclui ajustar limites de MinSize, MaxSize e DesiredCapacity com base em mudanças nos padrões de carga de trabalho.
O Auto Scaling é uma ferramenta poderosa para garantir que suas aplicações na AWS possam lidar com variações de carga de trabalho de maneira eficiente e econômica, mantendo alta disponibilidade e desempenho ideal.