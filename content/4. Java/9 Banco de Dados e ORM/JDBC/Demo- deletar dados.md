### Checklist:
- Criar DbIntegrityException
- Tratar a exceção de integridade referencial
### DbIntegrityException
```java
public class DbIntegrityException extends RuntimeException {
	private static final long serialVersionUID = 1L;
	public DbIntegrityException(String msg) {
		super(msg);
	}
}
```
### Exemplo
```java
Connection conn = null;
		PreparedStatement st = null;
		try {
			conn = DB.getConnection();
	
			st = conn.prepareStatement(
					"DELETE FROM department "
					+ "WHERE "
					+ "Id = ?");
			st.setInt(1, 5);
			
			int rowsAffected = st.executeUpdate();
			
			System.out.println("Done! Rows affected: " + rowsAffected);
		}
		catch (SQLException e) {
			throw new DbIntegrityException(e.getMessage());
		} 
		finally {
			DB.closeStatement(st);
			DB.closeConnection();
		}
```