![[1. Engenharia de Software/attachments/7ce7e5d4-df0c-4c95-be65-cfd2415f333e/Attachments/Untitled.png|Untitled.png]]
O versionamento de buckets no Amazon S3 é um recurso que permite manter múltiplas versões de um objeto em um bucket. Isso significa que, se você modificar ou excluir um objeto, o S3 não remove permanentemente a versão anterior do objeto; em vez disso, ele armazena cada versão separadamente, permitindo que você acesse e restaure versões anteriores conforme necessário.
### Benefícios do Versionamento de Buckets
1. **Proteção Contra Exclusões Acidentais**:
	- Com o versionamento ativado, mesmo se um objeto for excluído, você ainda poderá recuperar a versão excluída. O S3 não apaga o objeto completamente, mas o marca com uma "chave de exclusão" (delete marker).
2. **Recuperação de Dados**:
	- É possível restaurar uma versão anterior de um objeto a qualquer momento, útil em casos de atualizações incorretas ou corrupção de dados.
3. **Controle de Histórico**:
	- Mantém um histórico de todas as alterações feitas em um objeto, o que é útil para auditorias e controle de versões.
4. **Integração com Outros Recursos do S3**:
	- Pode ser combinado com regras de ciclo de vida do S3 para gerenciar a retenção e exclusão automática de versões mais antigas, otimizando o uso de espaço e custos.
### Como Funciona o Versionamento
1. **Ativação do Versionamento**:
	- O versionamento é ativado a nível de bucket. Uma vez ativado, cada objeto armazenado ou atualizado no bucket recebe um identificador de versão único.
2. **Objetos com Múltiplas Versões**:
	- Quando um objeto é carregado para um bucket com versionamento, ele recebe um ID de versão único. Se o objeto for atualizado, o S3 cria uma nova versão com um novo ID de versão, enquanto a versão antiga permanece armazenada.
3. **Exclusão de Objetos**:
	- Quando um objeto é excluído em um bucket com versionamento, o S3 adiciona um delete marker (marcador de exclusão), que é tratado como a versão mais recente do objeto. O objeto não é realmente removido; as versões anteriores ainda podem ser acessadas e restauradas, a menos que sejam especificamente removidas.
4. **Recuperação de Versões**:
	- Você pode acessar versões específicas de um objeto especificando o ID da versão. Isso permite restaurar dados para um estado anterior ou acessar um histórico de mudanças.
5. **Custo de Armazenamento**:
	- Como todas as versões dos objetos são armazenadas, o uso de armazenamento pode aumentar. É possível configurar regras de ciclo de vida para gerenciar a retenção de versões antigas, movendo-as para classes de armazenamento mais baratas (como S3 Glacier) ou excluindo-as após um certo período.
### Configuração e Gerenciamento
- **Ativação/Desativação**:
	- A ativação do versionamento é irreversível; uma vez ativado, ele não pode ser desativado, apenas suspenso. A suspensão do versionamento impede a criação de novas versões para novos uploads, mas não afeta as versões já existentes.
- **Regras de Ciclo de Vida**:
	- É possível configurar regras para automatizar a transição de versões de objetos para diferentes classes de armazenamento ou para excluir versões antigas, ajudando a gerenciar custos e espaço.
### Considerações
- **Cuidado com o Aumento de Custos**: Com o versionamento ativado, todos os uploads e modificações de objetos criam novas versões, o que pode aumentar os custos de armazenamento.
- **Gerenciamento de Políticas de Acesso**: Certifique-se de que as políticas de acesso considerem o uso de versionamento para controlar adequadamente quem pode acessar e modificar versões específicas dos objetos.
O versionamento de buckets é uma ferramenta poderosa no Amazon S3, especialmente útil para casos de uso que exigem proteção de dados e histórico de versões, como backups, controle de versões de documentos e recuperação de desastres.