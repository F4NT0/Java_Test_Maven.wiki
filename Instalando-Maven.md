[Voltar](Home)
|---|

## Instalando o Maven em seu computador Linux

**Apache Maven** é um software de gerenciamento de projetos Java(Software Project Management) baseado no conceito do Modelo de Objeto de Projetos(Project Object Model).

Maven lida com o build do projeto, reportando e documentando em um único lugar, com ele iremos criar testes para arquivos Java.

Criei um Script chamado *install_maven_linux.sh* com os seguinte comandos:

```shell
# Atualiza todos os pacotes linux
> sudo apt update
```

```shell
# instala o maven na versão que se encontra no package manager do linux(não a mais atual)
> sudo apt install maven
```

```shell
# verifica a versão do maven instalado
> mvn -version
```

Nesse ultimo comando deve aparecer as seguintes informações no seu terminal:

<img src="Images/maven-version.png">

## Requisitos para o maven

Para o maven precisa possuir **Java JDK** instalado, onde criei um Script *install_java_linux.sh* com os seguintes comandos:

```shell
# Adiciona o Repositório do oracle-java no linux
> sudo add-apt-repository ppa:linuxuprising/java
```

```shell
# Baixar o oracle java 14 installer
> sudo apt -y install oracle-java14-installer
```

```shell
# definir essa versão do Java como default
> sudo apt -y install oracle-java14-set-default
```

```shell
# Verificar a versão do Java no Terminal
> java --version
```

<img src="Images/java-version.png">