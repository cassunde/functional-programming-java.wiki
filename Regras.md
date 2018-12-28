# Regras encadeadas

Vamos ver como faríamos uma sequencia de regras encadeadas normalmente com java7 e vamos ver como podemos fazer usando java8 e suas novas funcionalidades.

## Com java7
Nessa abordagem vamos usar uma interface para controlar essas partes

```java
public interface Rule {

	boolean apply(Client client);
}
```