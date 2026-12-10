# API:
- Statement
- ResultSet
	- first() [move para posição 1, se houver]
	- beforeFirst() [move para posição 0]
	- next() [move para o próximo, retorna false se já estiver no último]
	- absolute(int) [move para a posição dada, lembrando que dados reais começam em 1]
### Atenção: o objeto ResultSet contém os dados armazenados na forma de tabela:
![[1. Engenharia de Software/attachments/4de79bf4-6782-4519-803a-b024b1a2039d/Attachments/Untitled.png|Untitled.png]]
```java
Connection conn = null;
		Statement st = null;
		ResultSet rs = null;
		try {
			conn = DB.getConnection();
	
			st = conn.createStatement();
			
			rs = st.executeQuery("select * from department");
			
			while (rs.next()) {
				System.out.println(rs.getInt("Id") + ", " + rs.getString("Name"));
			}
		}
		catch (SQLException e) {
			e.printStackTrace();
		}
		finally {
			DB.closeResultSet(rs);
			DB.closeStatement(st);
			DB.closeConnection();
		}
```
## Adiciona na classe Db
```java
public static void closeStatement(Statement st) {
		if (st != null) {
			try {
				st.close();
			} catch (SQLException e) {
				throw new DbException(e.getMessage());
			}
		}
	}
	public static void closeResultSet(ResultSet rs) {
		if (rs != null) {
			try {
				rs.close();
			} catch (SQLException e) {
				throw new DbException(e.getMessage());
			}
		}
	}
```