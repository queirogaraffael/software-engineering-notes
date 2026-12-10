A comutação de circuito é uma tecnologia oriunda do sistema telefônico tradicional. Ela é utilizada por redes de longo alcance (WAN) oferecidas por operadoras de telefonia, com tecnologias como Frame Relay e ATM.
---
### **Principais Características**
Na comutação por circuito, é montado um circuito dedicado entre a origem e o destino antes da transmissão de dados.
Este circuito permanece fixo durante toda a comunicação, o que resulta em um funcionamento determinístico e com várias garantias.
As garantias oferecidas são:
- **Caminho Fixo:** É sempre usado o mesmo caminho entre a origem e o destino.
- **Ordem dos Pacotes:** Os pacotes são sempre entregues em ordem.
- **Garantia de Velocidade e Latência:** Há garantia de velocidade e de latência, pois se sabe exatamente quando o pacote de dados chegará ao destino.
- **Alocação de Recursos:** Os recursos da rede são previamente alocados para o circuito.
- **Garantia de Entrega:** Não há perda de pacotes e a entrega é garantida.
---
### **Implementação Atual e Circuitos Virtuais (VC)**
Atualmente, as operadoras de telefonia frequentemente criam redes de comutação de circuito sobre uma infraestrutura de comutação de pacotes. Isso é feito usando uma técnica chamada
**circuito virtual (VC, Virtual Circuit)**.
Existem dois tipos de circuitos virtuais:
- **PVC (Permanent Virtual Circuit):** É um circuito permanente, que continua montado mesmo quando não há dados sendo transmitidos.
- **SVC (Switched Virtual Circuit):** É um circuito temporário, montado apenas quando há dados a serem transmitidos, sendo um serviço mais barato.
---
### **Aplicação em Telefonia Celular**
A evolução das redes de telefonia celular mostra uma transição da comutação de circuito para a comutação de pacotes:
- **1G:** Comutação de circuito.
- **2G:** Comutação de circuito.
- **3G:** Comutação de circuito para voz e comutação de pacotes para dados.
- **4G:** Comutação de pacotes para voz e dados.
- **5G:** Comutação de pacotes para voz e dados.