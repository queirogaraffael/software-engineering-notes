```java
public record AuthenticationDTO(String login, String password) {
}
```
```java
public record LoginResponseDTO(String token) {
}
```
```java
public record RegisterDTO(String login, String password, UserRole role) {
}
```