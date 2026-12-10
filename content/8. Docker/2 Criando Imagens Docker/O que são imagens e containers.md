# **Docker: Imagens e Containers**
## **O que são Imagens Docker?**
Uma **imagem Docker** é um pacote leve e independente que contém tudo o que é necessário para executar uma aplicação. Isso inclui:
- Um sistema operacional reduzido (_cut-down OS_).
- Bibliotecas e dependências necessárias.
- Arquivos da aplicação.
- Variáveis de ambiente.
As imagens servem como um modelo imutável para a criação de containers. Uma vez que uma imagem é criada, ela pode ser replicada e usada em qualquer ambiente sem modificações.
## **O que são Containers?**
Os **containers** são instâncias em execução de imagens Docker. Eles oferecem um ambiente isolado e portátil para a aplicação, semelhante a uma máquina virtual, mas de forma mais eficiente e leve.
Principais características dos containers:
- Funcionam de forma isolada, como se fossem uma VM, mas sem o overhead de um sistema operacional completo.
- Podem ser iniciados e parados rapidamente (_start/stop_).
- São essencialmente processos em execução baseados em imagens.
## **Ciclo de Vida de um Container**
1. **Criação da Aplicação** → O desenvolvedor escreve o código e prepara os arquivos da aplicação.
2. **Criação da Imagem** → Através de um **Dockerfile**, a aplicação e suas dependências são empacotadas em uma imagem.
3. **Execução do Container** → A partir da imagem, é criado um container que executa a aplicação.
Esse fluxo permite que a aplicação seja executada de forma consistente em diferentes máquinas, facilitando a portabilidade e escalabilidade.
---