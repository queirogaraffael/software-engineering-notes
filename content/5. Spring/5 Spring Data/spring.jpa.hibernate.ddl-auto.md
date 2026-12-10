A propriedade `spring.jpa.hibernate.ddl-auto` no Spring Boot define como o Hibernate deve gerenciar o esquema de banco de dados durante a inicialização da aplicação. Ou seja, ela controla como o Hibernate lida com as tabelas do banco de dados, como criação, atualização e exclusão.
Aqui estão os valores possíveis para essa propriedade e o que eles significam:
1. `**none**`: O Hibernate não faz nenhuma alteração no esquema do banco de dados. Você deve gerenciar as mudanças do banco de dados manualmente (geralmente com scripts SQL ou uma ferramenta de migração como Liquibase ou Flyway).
2. `**update**`: O Hibernate tenta atualizar o esquema do banco de dados para corresponder ao modelo de entidades definido na aplicação, ou seja, ele vai adicionar novas tabelas, colunas ou até mesmo modificar o esquema existente, sem excluir dados existentes. Esse modo é útil para ambientes de desenvolvimento.
3. `**create**`: O Hibernate cria o esquema do banco de dados do zero. Ele irá criar as tabelas e colunas com base nas entidades definidas, mas **vai excluir todos os dados existentes** no banco de dados sempre que a aplicação for reiniciada. Esse modo é mais utilizado em fases iniciais de desenvolvimento ou quando você deseja iniciar com um banco de dados limpo.
4. `**create-drop**`: Semelhante ao `create`, mas com a diferença de que o Hibernate **destrói** o esquema de banco de dados ao finalizar a aplicação. Isso é útil em testes automáticos ou quando você precisa garantir que o banco seja limpo entre reinicializações.
5. `**validate**`: O Hibernate valida se o esquema do banco de dados já está conforme o modelo de entidades definido na aplicação, mas **não faz nenhuma modificação**. Caso haja alguma inconsistência entre o esquema do banco e as entidades, será lançado um erro.
### Resumo dos modos:
- `**none**`: Não faz nada.
- `**update**`: Atualiza o banco de dados para refletir o modelo de dados.
- `**create**`: Cria o banco de dados (limpando dados anteriores).
- `**create-drop**`: Cria o banco de dados e o deleta quando a aplicação terminar.
- `**validate**`: Valida o banco de dados, mas não faz alterações.
Em **produção**, o valor mais comum é `none` ou `validate`, para garantir que o esquema do banco de dados seja controlado externamente (geralmente com migrações manuais ou ferramentas de migração). Já no **desenvolvimento**, o valor `update` pode ser útil para testar mudanças no esquema sem precisar recriar o banco toda vez.
Exemplo de configuração no `application.properties`: