# Introdução

As vezes precisamos fazer algumas validações em nossas regras de negócios, como:
* sexo permitido
* idade permitida
* preço mínimo

Com o aumento da complexidade dessas validação nosso código pode acabar ficando uma verdadeira bagunça. para mitigar esse problema existem algumas abordagens vamos ver abaixo.  

# Regras encadeadas

Vamos ver como faríamos uma sequencia de regras encadeadas normalmente com java7 e vamos ver como podemos fazer usando java8 e suas novas funcionalidades.

## Com java7
Código está na pasta: 
> br.com.cassunde.rule.bad

Nessa abordagem vamos usar uma interface para controlar nossas regras.

```java
public interface Rule {

	boolean apply(Client client);
}
```

para conseguirmos usar de maneira encadeada vamos usar uma classe abstrata com a seguinte estrutura 
```java
public abstract class SetRules implements Rule{

        // próxima regra a ser aplicada no método applyNextRule
	private Rule nextRule;

	public SetRules(Rule nextRule) {

		this.nextRule = nextRule;
	}
	
	protected boolean applyNextRule(Client client) {
		
		if( nextRule != null ) {
			
			return nextRule.apply(client);
		}
		
		return true;
	}
}

```
Com essa classe abstrata criada acima, devemos criar nossas regras estendendo a mesma, como no exemplo abaixo:

```java
public class RuleAge extends SetRules {

        //Construtor não exige uma nova regra executando apenas a atual
	public RuleAge() {
		
		super(null);
	}
	
        //Construtor permite encadear uma nova regra a ser chamada quando a regra atual for verdadeira.
	public RuleAge(Rule next) {
		
		super(next);
	}

	@Override
	public boolean apply(Client client) {

		if( client.getAge() >= 18 ) {
			
			System.out.println("Rule Age is: "+ true);
			return applyNextRule(client);
		}
		
		System.out.println("Rule Age is: "+ false);
		return false;
	}
}
```
Como visto acima teremos várias classes que estendem a classe `SetRules` e implementam suas regras específicas, para chamar essa sequência de regras usar o seguinte código:

```java
public class Main {

	public static void main(String[] args) {
		
		Client client = new Client("Cassundé", 29, false, 1001.00);
		 
                // regra chamará todas as regras configuradas
                ruleRequired().apply(client);
	}

	//método configura todas as regras necessárias a ser aplicadas para validar essa regra de negócio
	private static Rule ruleRequired() {
		
		return new RuleAge(new RuleDebit(new RuleSalary()));
	}
}
```
Com o código acima finalizando o exemplo de como encadear regras usando java7, com separação de responsabilidades.

## Com Java8
Código está na pasta: 
> br.com.cassunde.rule.good

Agora vamos ver como poderíamos fazer isso usando as novas funcionalidades do java8.

No java8 foi implementada a interface `Predicate.java` essa interface possui apenas um método chamado `test(Object):boolean` seu uso e bem simples, por exemplo:
caso queiramos validar se um número e maior que outro, ficara assim:
* Devemos criar uma regra
```java
private Predicate<Integer> eMaiorQueMil = i -> i >= 1000;
```

* Aplicar a regra

Para aplicar as regras criadas no passo anterior basta executar o seguinte código

```java
eMaiorQueMil.test(900); // retorna false
eMaiorQueMil.test(1900); // retorna true
```

**Encadeando regras**

Com a possibilidade de existir métodos `default` em `interfaces` na interface `Predicate` existe o médodo `and(Predicate<T>)` para que possamos informar outra regra para ser chamada após a regra atual ser verdadeira.

veja no exemplo abaixo:  

```java
Predicate<Integer> validacaoGeral = eMaiorQueMil.and(eMenorQueDoisMil);
validacaoGeral.test(2000);

```
No exemplo acima o código java irá passar por:
* eMaiorQueMil
* eMenorQueDoisMil