![[1. Engenharia de Software/attachments/782d0e13-b594-48bb-9643-81f2264869b1/Attachments/image.png|image.png]]
![[1. Engenharia de Software/attachments/ffe21513-8b35-459e-b2d2-3fab20448f76/Attachments/image.png|image.png]]
As redes de telefonia celular são a infraestrutura que permite a comunicação sem fio para nossos celulares (smartphones). O nome "celular" vem da forma como a área de cobertura é dividida: em pequenas áreas geográficas chamadas **células**. Cada célula possui um equipamento central que garante a conexão dos dispositivos móveis.
Para que tudo funcione, essa rede é construída a partir de três componentes básicos e interligados.
---
## 1. Estações Móveis (EM)
A Estação Móvel (EM), ou em inglês, _Mobile Station (MS)_, é simplesmente o seu dispositivo.

> Estação Móvel (EM) = Seu Celular / Smartphone
É o equipamento que você usa para fazer chamadas, enviar mensagens e acessar a internet. Ele se comunica através de ondas de rádio com o componente mais próximo da rede: a estação rádio base.
---
## 2. Estações Rádio Base (ERB)
A Estação Rádio Base (ERB), popularmente conhecida como **torre de celular**, é o ponto de contato entre o seu celular e a operadora. Ela é responsável por enviar e receber os sinais de rádio em sua célula de cobertura.
Uma ERB é composta por três partes visíveis:
- **Torre:** A estrutura metálica que eleva as antenas para ampliar a área de cobertura.
- **Antenas:** Os equipamentos que efetivamente transmitem e recebem os sinais de e para as estações móveis.
- **Equipamentos:** Caixas localizadas na base da torre que contêm os eletrônicos de processamento, rádio e a conexão com o restante da rede.
---
## 3. Centrais de Comutação e Controle (CCC)
A Central de Comutação e Controle é o **cérebro da rede celular**. Trata-se de um data center que gerencia um grande grupo de Estações Rádio Base.
Suas principais funções são:
- **Controlar e gerenciar as ERBs:** Monitora o funcionamento das torres.
- **Autenticar usuários:** Verifica se seu dispositivo tem permissão para usar a rede.
- **Comutar chamadas e dados:** Roteia sua ligação ou conexão de internet para o destino correto.
- **Gerenciar o** _**handoff**_**:** Realiza a transição suave da sua conexão de uma torre para outra enquanto você se movimenta.
- **Conectar à rede externa:** Funciona como um portão de entrada e saída, conectando a rede da operadora com a **Rede Telefônica mundial e a Internet**.
Em resumo, o seu **celular (EM)** conecta-se à **torre (ERB)** mais próxima. A torre, por sua vez, está ligada à **Central de Controle (CCC)**, que gerencia todo o processo e o conecta ao resto do mundo.