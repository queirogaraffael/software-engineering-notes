### **Passo 1: Instalação do Node.js**
1. **Baixe o instalador** diretamente do site oficial: **[https://nodejs.org](https://nodejs.org/)**
2. Use a versão **LTS (Long-Term Support)**, que é a mais estável e recomendada para a maioria dos usuários.
3. Instale o programa com as opções padrão, sem alterar nada.
---
### **Passo 2: Verificação da Instalação**
Abra o seu terminal (ou prompt de comando) e digite os seguintes comandos para verificar se a instalação foi bem-sucedida.
- Para verificar a versão do Node.js:
    
	`node -v`
    
- Para verificar a versão do npm (gerenciador de pacotes do Node.js):
    
	`npm -v`
    
---
### **Passo 3: Inicializando um Projeto**
Dentro da pasta do seu projeto, digite o seguinte comando no terminal para criar o arquivo de configuração `package.json`.
`npm init -y`
---
### **Passo 4: Editando o** `**package.json**`
Abra o arquivo `package.json` gerado e adicione um novo script para executar seu projeto.
```json
{
  "name": "meu-projeto-node",
  "version": "1.0.0",
  "type": "commonjs",
  "scripts": {
    "start": "node script.js",
    "dev": "node --watch script.js"
  }
}
```
- O comando `npm run start` executa seu código **uma vez**.
- O comando `npm run dev` executa seu código e **reinicia automaticamente** sempre que você salva o arquivo, facilitando o desenvolvimento.
---
### **Passo 5: Executando os Comandos**
Para rodar os scripts definidos no seu `package.json`, use os seguintes comandos no terminal:
- Para iniciar o projeto:
    
	`npm run start`
    
- Para iniciar o projeto em modo de desenvolvimento (com reinício automático):
    
	`npm run dev`