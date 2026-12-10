# Checklist:
- Usando o MySQL Workbench, crie uma base de dados com o nome que desejar
- Baixar o MySQL Java Connector
- Caso ainda não exista, criar uma User Library contendo o arquivo .jar do driver do MySQL
	- Window -> Preferences -> Java -> Build path -> User Libraries
	- Dê o nome da User Library de MySQLConnector
	- Add external JARs -> (localize o arquivo jar)
- Criar um novo Java Project
	- Acrescentar a User Library MySQLConnector ao projeto
- Na pasta raiz do projeto, criar um arquivo "db.properties" contendo os dados de conexão:
	- user=developer
	- password=1234567
	- dburl=jdbc:mysql://localhost:3306/(nome do banco de dados)
	- useSSL=false
- No pacote "db", criar uma exceção personalizada DbException
- No pacote "db", criar uma classe DB com métodos estáticos auxiliares
	- Obter e fechar uma conexão com o banco
  
![[1. Engenharia de Software/attachments/1426f55d-02c0-495d-bd79-d783a9206a8c/Attachments/Untitled.png|Untitled.png]]
# Classe DB
```java
public class DB {
	private static Connection conn = null;
	
	public static Connection getConnection() {
		if (conn == null) {
			try {
				Properties props = loadProperties();
				String url = props.getProperty("dburl");
				conn = DriverManager.getConnection(url, props);
			}
			catch (SQLException e) {
				throw new DbException(e.getMessage());
			}
		}
		return conn;
	}
	
	public static void closeConnection() {
		if (conn != null) {
			try {
				conn.close();
			} catch (SQLException e) {
				throw new DbException(e.getMessage());
			}
		}
	}
	
	private static Properties loadProperties() {
		try (FileInputStream fs = new FileInputStream("db.properties")) {
			Properties props = new Properties();
			props.load(fs);
			return props;
		}
		catch (IOException e) {
			throw new DbException(e.getMessage());
		}
	}
}
```
# Classe DbException
```java
public class DbException extends RuntimeException {
	private static final long serialVersionUID = 1L;
	public DbException(String msg) {
		super(msg);
	}
}
```
# Classe principal
```java
public class Program {
	public static void main(String[] args) {
		Connection conn = DB.getConnection();
		DB.closeConnection();
	}
}
```