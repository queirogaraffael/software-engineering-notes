### Ideia geral do padrão DAO:
- Para cada entidade, haverá um objeto responsável por fazer acesso a dados relacionado a esta entidade. Por exemplo:
	- Cliente: ClienteDao
	- Produto: ProdutoDao
	- Pedido: PedidoDao
- Cada DAO será definido por uma interface.
- A injeção de dependência pode ser feita por meio do padrão de projeto Factory
![[1. Engenharia de Software/attachments/2853c877-d4c0-49cf-971d-57aeee671109/Attachments/Untitled.png|Untitled.png]]
# Na prática:
![[1. Engenharia de Software/attachments/7fd20acd-0023-49b1-9d9d-a3d7871552ce/Attachments/Untitled.png|Untitled.png]]
### Interface MedicoDao
```java
public interface MedicoDao {
	void insert(Medico obj);
	void deleteById(String crm);
	Medico findById(String crm);
}
```
### Classe MedicoDaoJDBC
```java
public class MedicoDaoJDBC implements MedicoDao {
	private Connection conn;
	public MedicoDaoJDBC(Connection conn) {
		this.conn = conn;
	}
	@Override
	public Medico findById(String crm) {
		PreparedStatement st = null;
		ResultSet rs = null;
		try {
			st = conn.prepareStatement("SELECT * FROM medicos WHERE crm = ?");
			st.setString(1, crm);
			rs = st.executeQuery();
			if (rs.next()) {
				Medico obj = new Medico();
				obj.setCrm(rs.getString("crm"));
				obj.setNome(rs.getString("nome"));
				obj.setEspecialidade(rs.getString("especialidade"));
				obj.setTelefone(rs.getString("telefone"));
				return obj;
			}
			return null;
		} catch (SQLException e) {
			throw new DbException(e.getMessage());
		} finally {
			DB.closeStatement(st);
			DB.closeResultSet(rs);
		}
	}
	@Override
	public void insert(Medico obj) {
		PreparedStatement st = null;
		try {
			st = conn.prepareStatement(
					"INSERT INTO pacientes " + "(crm, nome, especialidade, telefone) " + "VALUES " + "(?, ?, ?, ?)");
			st.setString(1, obj.getCrm());
			st.setString(2, obj.getNome());
			st.setString(3, obj.getEspecialidade());
			st.setString(4, obj.getTelefone());
			int rowsAffected = st.executeUpdate();
			if (rowsAffected == 0) {
				throw new DbException("Erro inesperado! Nenhuma linha afetada!");
			}
		} catch (SQLException e) {
			throw new DbException(e.getMessage());
		} finally {
			DB.closeStatement(st);
		}
	}
	@Override
	public void deleteById(String crm) {
		PreparedStatement st = null;
		try {
			st = conn.prepareStatement("DELETE FROM medicos WHERE crm = ?");
			st.setString(1, crm);
			st.executeUpdate();
		} catch (SQLException e) {
			throw new DbIntegrityException(e.getMessage());
		} finally {
			DB.closeStatement(st);
		}
	}
}
```
### Classe DaoFactory
```java
public class DaoFactory {
	public static MedicoDao createMedicoDao() {
		return new MedicoDaoJDBC(DB.getConnection());
	}
	public static PacienteDao createPacienteDao() {
		return new PacienteDaoJDBC(DB.getConnection());
	}
}
```