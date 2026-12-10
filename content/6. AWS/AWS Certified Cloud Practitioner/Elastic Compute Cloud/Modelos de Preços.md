![[1. Engenharia de Software/attachments/4f5508b8-ce5e-4ab8-8de9-31d9bb171ab5/Attachments/Untitled.png|Untitled.png]]
![[1. Engenharia de Software/attachments/3e6a875b-c0b0-4194-baf8-f60f2b96501d/Attachments/Untitled.png|Untitled.png]]
Na AWS, **instâncias do Amazon EC2** (Elastic Compute Cloud) são categorizadas com base em diferentes modelos de preços que atendem a diversas necessidades. Aqui estão os principais tipos de instâncias:
# **1. Instâncias Sob Demanda (On-Demand):**
• **O que é?** Você paga por hora ou por segundo de uso, sem necessidade de compromissos de longo prazo.
• **Vantagens:**
• Flexibilidade: Ideal para cargas de trabalho variáveis ou imprevisíveis.
• Sem compromisso: Não há custos iniciais ou contratos.
• **Use cases:** Testes, desenvolvimento, ou aplicações com picos de uso imprevisíveis.
# **2. Instâncias Reservadas:**
• **O que é?** Você paga antecipadamente (parcial ou total) para garantir capacidade de instância por 1 ou 3 anos.
• **Vantagens:**
• Redução de custos: Pode oferecer descontos de até 75% em relação ao preço sob demanda.
• Garantia de capacidade: Útil em regiões onde há alta demanda.
• **Tipos de compromisso:**
• **Standard Reserved Instances:** Maior desconto, mas menos flexíveis.
• **Convertible Reserved Instances:** Permitem trocar o tipo de instância durante o período.
• **Scheduled Reserved Instances:** Agendadas para horários específicos.
• **Use cases:** Aplicações de longo prazo ou previsíveis, como servidores web ou sistemas de banco de dados.
# **3. Instâncias Spot:**
• **O que é?** Você compra capacidade ociosa da AWS com descontos que podem chegar a 90%.
• **Vantagens:**
• Muito mais barato do que instâncias sob demanda.
• Escalabilidade para workloads massivos.
• **Limitações:**
• A AWS pode encerrar a instância com apenas dois minutos de aviso, caso precise da capacidade de volta.
• **Use cases:**
• Processamento em lote.
• Análise de Big Data.
• Rendering ou tarefas que podem ser interrompidas sem impacto significativo.
# **4. Instâncias Dedicadas:**
• **O que é?** Um servidor físico exclusivo para o seu uso, sem compartilhamento com outros clientes.
• **Vantagens:**
• Isolamento físico total.
• Útil para atender requisitos de conformidade ou licenciamento.
• **Use cases:** Empresas com obrigações de segurança ou que utilizam software que exige licenciamento por núcleo.
# **5. Hosts Dedicados:**
• **O que é?** Um servidor físico totalmente reservado para você, com controle granular sobre o posicionamento das instâncias.
• **Diferença de Instâncias Dedicadas:** Oferece mais controle e transparência sobre a infraestrutura física, útil para gerenciar licenças específicas (como VMware ou Oracle).
• **Use cases:** Conformidade rigorosa e controle total do hardware.
# **Escolha conforme a necessidade:**
• **Sob demanda:** Testes rápidos, picos inesperados.
• **Reservada:** Workloads previsíveis de longo prazo.
• **Spot:** Tarefas tolerantes a falhas e massivas.
• **Dedicadas:** Segurança e conformidade.
• **Hosts dedicados:** Controle total do hardware e licenciamento.
Se precisar de mais detalhes sobre cada tipo, posso te ajudar!