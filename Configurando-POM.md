[Voltar](Home)
|---|

## Configurando o pom.xml

Quando é criado um projeto Maven ele vem com algumas configurações básicas.

Para utilizar os programas que queremos, devemos colocar as informações na mão no pom.xml.

#### Programas que estou utilizando

**Java 14**

na tag _properties_ colocamos a seguinte informação:

```xml
<java.version>14</java.version>
```

**JUnit 5**

JUnit é um Framework que facilita o desenvolvimento e execução de testes unitários em código Java.

Fornece uma completa API para construir os testes e Aplicações gráficas em modo console para executar os testes criados.

* Os principais motivos de usar o JUnit são:
  * JUnit pode verificar se cada unidade de código funciona como era esperado.
  * Facilita a criação,execução automática de testes e a apresentação dos resultados.
  * É Orientado a Objetos.

Para instalarmos o JUnit no projeto, usamos as seguintes tags dentro da tag _dependencies_:

```xml
<dependency>
    <groupId>org.junit.jupiter</groupId>
    <artifactId>junit-jupiter-api</artifactId>
    <version>5.6.2</version>
    <scope>test</scope>
</dependency>
<dependency>
    <groupId>org.junit.jupiter</groupId>
    <artifactId>junit-jupiter-engine</artifactId>
    <version>5.6.2</version>
    <scope>test</scope>
</dependency>
```

**HSQLDB**

É um sistema de gerenciamento de banco de dados.

Mais informações pode ser visto [Aqui](https://mvnrepository.com/artifact/org.hsqldb/hsqldb)

Deve inserir as seguintes informações na tag _dependencies_:

```xml
<dependency>
    <groupId>org.hsqldb</groupId>
    <artifactId>hsqldb</artifactId>
    <version>2.5.0</version>
</dependency>
```

**Apache Plugins**

tem alguns plugins importantes necessários que devem ser colocados _pluginManagement_:

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-compiler-plugin</artifactId>
    <version>3.8.1</version>
    <configuration>
        <source>14</source>
        <target>14</target>
        <compilerArgs>
            <arg>--enable-preview</arg>
        </compilerArgs>
    </configuration>
</plugin>
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-surefire-plugin</artifactId>
    <version>3.0.0-M4</version>
    <configuration>
        <argLine>--enable-preview</argLine>
    </configuration>
</plugin>
```

**Exemplo**

<img src="Images/update-pom.gif">

#### Atualizando o pom.xml

Agora que colocamos todos os programas necessários no pom.xml, devemos atualizar o pom com o maven, mas antes devemos fazer algumas modificações.

Já que vamos usar o JUnit 5, devemos modificar o Testes dos arquivos, utilizando os seguintes imports:

```java
import org.junit.jupiter.api.Assertions;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.BeforeEach;
```

Assim sempre que precisamos usar um Método do Assertions do JUnit devemos usar como a seguinte forma:

```java
Assertions.assertTrue(true);
```

Agora que temos todos os testes modificados, podemos atualizar o pom.xml, porque quando for atualizado ele vai ativar os testes

Para atualizar o pom.xml usamos o seguinte comando:

```shell
> mvn clean install
```

assim ele vai instalar os programas necessários e testar os arquivos teste que ja tinham sido implementados.

**Exemplo**

<img src="Images/maven-clean-install.gif">