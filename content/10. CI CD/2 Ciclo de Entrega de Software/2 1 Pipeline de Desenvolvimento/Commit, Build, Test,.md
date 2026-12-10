![[1. Engenharia de Software/attachments/bdb623ba-a6e7-4d13-b1c1-a96b6f391fef/Attachments/image.png|image.png]]
Etapas fundamentais de um Pipeline de Desenvolvimento
---
### Commit
O **commit** é o ponto de partida do pipeline. O desenvolvedor envia (commita) uma alteração para o repositório de código.
### O que acontece:
- O código é versionado.
- Pode ativar automaticamente um pipeline (CI/CD).
- Gatilhos de integração são disparados (`webhooks`, `triggers`, etc).

> Boas práticas: escrever mensagens de commit claras e atômicas ajuda no rastreamento de mudanças e na colaboração entre times.
---
### Build
A etapa de **build** transforma o código em artefatos executáveis ou empacotados, dependendo da linguagem/plataforma.
### Exemplos:
- Compilar código-fonte (`javac`, `dotnet build`, `tsc`).
- Gerar binários, JARs, imagens Docker, etc.
- Resolver e baixar dependências.

> Falhas no build interrompem o pipeline, garantindo que só código "compilável" siga adiante.
---
### Test
Na fase de **testes**, o objetivo é **verificar automaticamente a qualidade e o funcionamento da aplicação**.
### Tipos de testes executados:
- **Testes de Unidade** – Validam partes isoladas do código.
- **Testes de Integração** – Verificam se diferentes partes funcionam bem juntas.
- **Testes de Aceitação ou End-to-End (E2E)** – Simulam comportamentos reais de usuários.

> Quanto mais cedo os testes são feitos, mais rápido os problemas são identificados — reduzindo riscos futuros.
---
### Deploy
A etapa final é o **deploy** (implantação), que consiste em disponibilizar a aplicação em um ambiente de execução (staging, produção, etc.).
### Exemplos de deploy:
- Upload para servidores ou serviços em nuvem (AWS, Heroku, GCP).
- Deploy de containers em clusters Kubernetes.
- Atualização de ambientes de staging/teste automaticamente.

> O deploy pode ser manual (Entrega Contínua) ou automático (Implantação Contínua), dependendo da maturidade do projeto.
---
### Resumo Visual
```mermaid
graph TD
A[Commit] --> B[Build]
B --> C[Test]
C --> D[Deploy]
```
---
### Conclusão
Essas quatro etapas formam a espinha dorsal de qualquer pipeline de desenvolvimento moderno:
|   |   |
|---|---|
|Etapa|Objetivo Principal|
|Commit|Versionar e enviar código ao repositório|
|Build|Compilar e preparar artefatos executáveis|
|Test|Garantir que o código funciona corretamente|
|Deploy|Entregar o software para uso real|

> Automatizar esse ciclo aumenta a eficiência, reduz erros e promove uma cultura de qualidade e entrega contínua.