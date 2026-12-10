![[1. Engenharia de Software/attachments/2d465cb9-2153-4aa1-a824-f5ba357295bd/Attachments/d9812440-5bb7-4fa6-bbb9-fa00fe96a739.png]]
## Conceitos de Integração Contínua (CI) e Entrega Contínua (CD)
### O que é Integração Contínua (CI)?
A **Integração Contínua (Continuous Integration – CI)** é uma prática essencial no desenvolvimento moderno de software. Ela consiste em **compilar, testar e validar o código automaticamente sempre que um desenvolvedor faz um commit no repositório** — o que normalmente ocorre diversas vezes ao dia.

> "CI é uma prática de desenvolvimento de software na qual você compila e testa software toda vez que um desenvolvedor envia código para a aplicação."
### Como Funciona?
O processo é automático. Assim que um commit é realizado:
1. O pipeline de CI é disparado.
2. O sistema obtém o código enviado.
3. Realiza o build (compilação) da aplicação.
4. Instala dependências necessárias.
5. Executa testes automatizados (como testes de unidade e testes de integração).
💡 **Você pode configurar o que será executado no CI, conforme a linguagem, arquitetura e necessidades do projeto.**
### Testes são fundamentais

> “Se você não testou seu código, não faz muito sentido ter CI.”
A automatização só faz sentido se o código for validado. Por isso, a presença de **testes automatizados** é uma parte crítica do CI.
### Por que é importante?
Imagine um time com várias pessoas trabalhando no mesmo código ao mesmo tempo. Se cada um fizer testes localmente de forma manual, os riscos de falhas, conflitos e regressões aumentam. O CI centraliza e automatiza essa verificação, garantindo que:
- O código continua funcionando corretamente a cada alteração.
- O time inteiro tem feedback rápido sobre possíveis quebras.
- Os testes e validações sempre serão executados da mesma forma.
**CI é o primeiro passo para implementar uma cultura DevOps eficaz.**
---
### O que é Entrega Contínua (CD)?
A **Entrega Contínua (Continuous Delivery – CD)** vem depois da Integração Contínua e tem como objetivo **automatizar o processo de entrega do software após ele ser testado e validado**.

> Enquanto o CI cuida da validação do código, o CD cuida da entrega dele.
### Como Funciona?
Após passar pelo pipeline de CI, o código entra no **pipeline de CD**, que segue com:
- **Revisões e Aprovações** (Review)
- **Publicação em ambiente de staging**
- **Entrega em produção**
A ideia é que o código esteja sempre pronto para ser entregue, com um simples clique — ou até automaticamente, dependendo da estratégia adotada.
---
### Visual do Pipeline (CI/CD)
A imagem abaixo representa o fluxo completo de CI/CD:
1. **Code/Commit** – O processo começa com o envio de código ao repositório.
2. **CI Pipeline** – Responsável por compilar, testar e validar automaticamente:
	- Unit Test
	- Build
	- Integration Tests
3. **CD Pipeline** – Cuida da entrega:
	- Review
	- Staging
	- Production
---
### Conclusão
- **CI** garante que o código esteja sempre testado e integrado.
- **CD** garante que o código esteja sempre pronto (ou sendo) entregue.
- Ambos são pilares da **automação e qualidade** dentro da cultura DevOps.

> Implementar CI/CD significa reduzir falhas, aumentar produtividade e garantir entregas confiáveis.