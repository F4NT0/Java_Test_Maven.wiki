[Voltar](Home)
|---|

## O que é Teste Unitário

* Teste Unitário é o teste desenvolvido pelos próprios desenvolvedores durante a etapa de construção do código
* Teste Unitário é focado no teste das unidades de códigos individuais, no caso de Programação orientada a objetos estas unidades correspondem a classes.
* O Nível de Teste Unitário é baseado na construção de classes _driver_.
* Para cada classes que se deseja testar deve ser implementado uma ou mais classes _driver_. Cada método destas classes implementam um caso de teste.
* A execução do Teste Unitário implica na execução dos métodos de teste que compõem as classes driver e na geração automática dos relatórios correspondentes. 


## Próximo teste depois do Teste Unitário

* Depois de todos os Métodos testados e entregando o esperado, é desenvolvido o **Teste de Integração**, onde é verificado se está funcionando a interação entre as classes.
* Também é desenvolvido por desenvolvedores durante a construção do código.
* Pode ser usado a mesma ferramenta de automação.

## Como se testa?

* para testar uma classe é necessário escrever um trecho de código que exercita o código a ser testado, ou seja, envia os dados necessários para rodar um método e ele entrega um resultado.
* Antigamente se criavam um método **main** em java para testar os métodos e objetos, era uma estratégia muito utilizada quando os primeiros desenvolvedores.
* Nessa forma de Teste Unitário, possui um caminho específico para desenvolver os casos de teste:

<img src="Images/processo-teste-unitario.png">

* Se ocorrer de algum caso falhar, corrige-se a implementação da classe alvo(onde fica o código) e executa-se novamente o conjunto de drivers de teste

## Vantagens

* Exige que se reflita sobre as funcionalidades da classe e sua implementação **antes** do desenvolvimento.
* Permite a identificação rápida dos defeitos mais simples
* Permite garantir que a classe cumpre um conjunto de requisitos mínimos(garantidos pelos testes)
* Facilita a detecção de defeitos no caso de manutenção ou refatoração

## Desvantagens

* Necessidade de construção do _cenário_ de cada método construído.
* Dificuldade em se trabalhar com grandes conjuntos de dados de teste
* Dificuldade para coletar os resultados
* Dificuldade para automatizar a execução dos testes

**Como resolver as Desvantagens**

* Utiliza-se ferramentas de automação de testes
* Facilitam a execução dos Drivers e a coleta de resultados

## JUnit

* JUnit permite a criação de testes unitários de forma estruturada,eficiente e automatizada
* o JUnit automatiza os testes de uma determinada classe criando uma classe _driver_
  * Nome do Driver tem a seguinte estrutura: [nome da classe] + "Test"
  * Os métodos do driver são void
  * Cada método procura testar um único aspecto
  * uma boa prática é que o nome do método descreva o que está sendo testado
  * Métodos de teste são anotados com a anotação **@Test**
  * As verificações dentro dos métodos de teste são feitas usando **asserções**.

## Asserções no JUnit

* Asserções são declarações do que se pretende que seja verdadeiro em um determinado momento, ou seja, é um teste booleano utilizando uma função específica.

**Exemplo de Asserções**

Tipo|Informação
|---|---|
`assertEquals(valEsperado,valObtido)`|Verdadeiro se o valor esperado e o valor obtido forem o mesmo
`assertTrue(condição)`|Verdadeiro se a condição for avaliada como verdadeiro
`assertFalse(condição)`|Verdadeiro se a condição for avaliada como Falsa

* Asserções são declarações do que acreditamos ser correto. Quando construímos classes drivers, usamos asserções para verficar as condições que desejamos testar.
* O JUnit captura as exceções lançadas pelas asserções. Quando uma asserção falha ela lança uma exceção que é capturada pelo JUnit que detecta a falha
* As falhas detectadas são então compiladas em um Relatório

## Detectando Cenários

* Antes de cada Método de teste de um driver, devemos construir um cenário, onde utilizamos a anotação **@BeforeEach** onde dentro dele devemos por exemplo inicializar um objeto.

## Exemplo de um Projeto

* Temos a seguinte **Classe Alvo**:

```java
public class RomanNumeral{
    private static Map<Character, Integer> map;
    
    static {
        map = new HashMap<Character, Integer>();
        map.put('I',1);
        map.put('V',5);
        map.put('X',10);
        map.put('L',50);
        map.put('C',100);
        map.put('D',500);
    }
    
    public int convert(String s){
        int convertedNumber = 0;
        for(int i = 0 ; i < s.length() ; i++){
            int currentNumber = map.get(s.charAt(i));
            int next = i+1 < s.length() ? map.get(s.charAt(i+1)) : 0;
            
            if(currentNumber >= next){
                convertedNumber += currentNumber;
            }else{
                convertedNumber -= currentNumber;
            }
            return convertedNumber;
        }   
    }
}
```

* Com essa Classe alvo temos os seguintes **Casos de Teste**

Valores de Entrada|Resultado esperado
|---|---|
I|1
VII|7
IV|4
XLIV|44

* Com isso foi desenvolvido o seguinte **Driver de Teste**

```java
import org.junit.jupiter.api.Assertions;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.BeforeEach;

public class RomanNumTestWithBeforeEach{
    private RomanNumeral roman;

    @BeforeEach
    public void initialize(){
        this.roman = new RomanNumeral();
    }

    @Test
    public void singleNumber(){
        int result = roman.convert("I");
        Assertions.assertEquals(1,result);
    }

    @Test
    public void numberWithManyDigits(){
        int result = roman.convert("VII");
        Assertions.assertEquals(7,result);
    }

    @Test
    public void numberWithSubtractiveNotation(){
        int result = roman.convert("IV");
        Assertions.assertEquals(4,result);
    }

    @Test
    public void numberWithAndWithoutSubnotation(){
        int result = roman.convert("XLIV");
        Assertions.assertEquals(44,result);
    }
}
```

## Projeto X Execução

* Projeto:
  * Identificar os casos de teste usando diferentes técnicas e estratégias potencialmente reveladoras de defeitos
  * Implementar os drivers de teste explorando os recursos das tecnologias existentes
* Execução:
  * Executar os casos de teste
  * Gerar os Relatórios
  * Analizar os Relatórios

## Boas Práticas

1. Projete os casos de teste independente uns dos outros
2. Não teste apenas o certo de acontecer. Garanta que seu código responde adequadamente em todos os cénarios
3. Crie um driver para cada classe
4. Inclua o nome do método em cada teste
5. Depure os testes quando for o caso. Não se esqueça de que os testes também são código