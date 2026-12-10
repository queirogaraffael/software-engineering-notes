O **REST (Representational State Transfer)** é um estilo arquitetural para desenvolvimento de APIs, baseado em princípios que garantem **simplicidade**, **escalabilidade** e **independência entre cliente e servidor**.
Uma API que segue esses princípios é chamada de **RESTful**.
---
## Visão Geral
- **RESTful**: significa que a API segue os princípios definidos por Roy Fielding em sua tese de 2000.
- **Objetivo**: comunicação eficiente entre sistemas, geralmente via **HTTP**.
- **Recursos**: tudo é tratado como um recurso (usuários, pedidos, produtos), identificado por uma **URI** única.
---
## Princípios Fundamentais
### 1. **Cliente-Servidor**
- **Separação de responsabilidades**:
	- O **cliente** (frontend, app, etc.) cuida da interface e da experiência do usuário.
	- O **servidor** cuida da lógica de negócio e do acesso a dados.
- Benefícios: maior **escalabilidade** e possibilidade de evolução independente das partes.
---
### 2. **Stateless (Sem Estado)**
- Cada requisição HTTP deve conter **todas as informações necessárias** para ser processada.
- O servidor **não mantém sessão** do cliente entre requisições.
- Exemplo: informações de autenticação devem ir em cada requisição (ex.: **JWT** no header `Authorization`).
---
### 3. **Cacheável**
- As respostas do servidor devem informar se podem ou não ser cacheadas.
- Cabeçalhos como `Cache-Control` e `ETag` ajudam a evitar chamadas desnecessárias.
- Melhora **desempenho** e reduz **carga no servidor**.
---
### 4. **Interface Uniforme**
- Um dos pontos mais importantes: a interação entre cliente e servidor deve ser **consistente e previsível**.
- Boas práticas:
	- **URIs claras e baseadas em recursos**: `/users`, `/products/10`.
	- **Métodos HTTP corretos**: `GET`, `POST`, `PUT`, `PATCH`, `DELETE`.
	- **Representações padronizadas**: normalmente **JSON**.
---
### 5. **Sistema em Camadas**
- A arquitetura pode ser composta por várias camadas (servidores proxy, balanceadores de carga, gateways), sem que o cliente precise saber disso.
- Facilita **escalabilidade**, **segurança** e **manutenção**.
---
### 6. **Código sob Demanda (Opcional)**
- O servidor pode fornecer **código executável** (ex.: JavaScript) para o cliente, se necessário.
- Pouco usado em APIs REST tradicionais, mas é um princípio previsto.
---
## Resumo Rápido
|Princípio|Essencial?|Descrição curta|
|---|---|---|
|Cliente-Servidor|✔️|Separação entre interface e dados/regra de negócio|
|Stateless|✔️|Cada requisição é independente|
|Cacheável|✔️ (parcial)|Respostas podem ser cacheadas|
|Interface Uniforme|✔️|Padrão de URIs, métodos HTTP e representações|
|Sistema em Camadas|✔️|Suporte a múltiplas camadas sem o cliente perceber|
|Código sob Demanda|Opcional|Servidor pode enviar código para o cliente executar|
---
## 🏁 Observações Importantes
- **RESTful não é tudo ou nada.**
	- Uma API pode ser chamada de RESTful mesmo sem implementar todos os princípios.
	- O essencial é **recursos + URIs claras + métodos HTTP corretos + stateless**.
- Quanto mais princípios você adota, mais **próxima do REST completo** a API se torna.