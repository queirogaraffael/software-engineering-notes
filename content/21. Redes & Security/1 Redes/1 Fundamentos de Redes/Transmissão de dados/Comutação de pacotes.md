### Comutação de Pacotes
A comutação de pacotes é o tipo mais comum de rede. Tradicionalmente, ela opera em um esquema de "melhor esforço".
**Principais Características:**
- Pode haver mais de um caminho entre a origem e o destino , e não se sabe de antemão qual será usado.
- O caminho pode variar para cada pacote de dados.
- Os pacotes podem ser recebidos fora de ordem.
- Não há garantia de velocidade.
- Não há garantia de latência, ou seja, não se sabe quando um pacote chegará ao seu destino. Pode haver atraso na entrega dos pacotes.
- Os recursos da rede não são alocados previamente; eles são alocados dinamicamente conforme a necessidade.
- Pode ocorrer a perda de pacotes de dados.
- Normalmente, não há garantia de entrega dos pacotes.
**Nota:** É importante ressaltar que sistemas de confirmação de entrega e a implementação de Qualidade de Serviço (QoS) podem ser utilizados para mitigar alguns desses pontos.