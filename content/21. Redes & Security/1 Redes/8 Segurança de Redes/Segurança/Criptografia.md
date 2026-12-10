![[1. Engenharia de Software/attachments/ade72b5a-31b6-4587-91ce-929728cd6d65/Attachments/image.png|image.png]]
![[1. Engenharia de Software/attachments/fec2ed4f-ccca-4fc0-bca7-968a7a426e12/Attachments/image.png|image.png]]
Criptografia é a ciência de "embaralhar" dados por meio de um algoritmo, de forma que uma pessoa não autorizada não consiga decifrar o seu conteúdo. Existem duas abordagens principais para a criptografia: simétrica e assimétrica.
---
### **Criptografia Simétrica**
Na criptografia simétrica, a chave utilizada pelo transmissor para criptografar os dados é exatamente a mesma que o receptor utiliza para descriptografá-los.
**Desvantagens:**
- A troca de chaves entre o transmissor e o receptor é realizada por um caminho inseguro.
- Devido a essa vulnerabilidade, a criptografia simétrica é pouco utilizada na prática.
---
### **Criptografia Assimétrica**
Na criptografia assimétrica, as chaves para criptografar e descriptografar os dados são diferentes. O sistema funciona com um par de chaves: uma pública e uma privada.
- **Chave Pública**
	- É a chave utilizada para criptografar os dados.
	- Pode ser enviada por um canal não seguro. Para essa troca, normalmente se utiliza o protocolo Diffie-Hellman.
- **Chave Privada**
	- É a chave utilizada para descriptografar os dados.
	- Esta chave é secreta e não pode ser acessada por nenhum outro dispositivo.