[Voltar](Home)
|---|

---

## Glossário

1. [Garantia da Qualidade de Software](Introdução#garantia)
2. [Técnicas de Verificação e Validação](Introdução#verival)
3. [Termos muito utilizados](Introdução#termos)
4. [Artefatos de Software como uma Função](Introdução#artefatos)
5. [Casos de Teste](Introdução#casos)
6. [Conceitos complementares de casos de teste](Introdução#conceitos)
7. [Criando casos de testes](Introdução#criando)
8. [Passos de Testes](Introdução#passos)
9. [Objetivos e Limites](Introdução#objetivos)
10. [Teste no Ciclo de desenvolvimento](Introdução#ciclo)
11. [Níveis de maturidade de testes de software](Introdução#maturidade)


---

<a name="garantia"></a>

---

### Garantia da Qualidade de Software

* A área de Garantia de Qualidade de Software envolve diferentes técnicas e ferramentas para a **Verificação** e **Validação** de Software.

* **Validação**: procura verficar se as funcionalidades oferecidas são aquelas que o usuário precisa/gostaria. essa validação é feita direto com o cliente que pediu o projeto.

* **Verificação**: verifica se o sistema se comporta conforme o especificado,ou seja, não possui bugs e se foi implementado corretamente segundo o que foi especificado.

---

<a name="verival"></a>

---

### Técnicas de Verificação e Validação

Existem dois tipos de técnicas:

1. Estáticas
   1. Não requer que o sistema seja executado,por exemplo, **Revisões**.
2. Dinâmicas
   1. Requer trabalhar com uma representação executável do sistema, por exemplo, **testes**.

* **Revisões**
  * Identificam a correspondência entre um artefato(programa,projeto,diagrama) e sua especificação.
  * Não demonstram se o artefato é operacional ou as características não-funcionais atendem os requisitos desejados.
  * **Especificação** é apresentado em Documentos de Visão/Escopo
  * **Artefato** é apresentado como um Diagrama de Caso de uso
  * É na revisão que é visto se o Artefato é aprovado ou não.
  * **Sessão de Revisão** é uma breve apresentação do produto de software em questão, onde possui _check lists_ do que foi feito e o que se deve fazer, possui discussões sobre cada comentário e essas sessões determinam a aprovação e reprovação de cada processo.

* **Testes**
  * Envolvem executar uma implementação do Software com _dados de teste_ e examinar suas saídas e seu comportamento operacional
  * O objetivo é revelar defeitos que possam acontecer no projeto e verificar as inconsistências entre o programa e o que foi especificado.

---

<a name="termos"></a>

---

### Termos muito utilizados

Termo|seu uso
|---|---|
**Bug**| é um erro que o código faz que não era esperado, podendo prejudicar o projeto de Software.
**Defeito**|é a manifestação externa do estado de erro quando se interfere na saída gerada.
**Erro**|é o estado interno que diverge do estado desejado.
**Falha**|é um problema no código que quando executado causa um erro

* Na execução de um teste, se leva a detecção de **defeitos**.
* Na depuração do sistema permite detectar o estado de **erro** e levar, possivelmente, a descoberta de uma falha.

---

<a name="artefatos"></a>

---

### Artefatos de Software como uma Função

Em uma perspectiva de Teste, podemos entender um programa como uma Função que mapeia entradas e saídas, como na seguinte estrutura:

<img src="Images/Diagrama_testes.png">

* **Elemento de Entrada** seriam os valores de cada Atributo necessário para um Método.
* **Artefato** seria o Método,onde é executado com os valores dos Atributos entrados.
* **Elemento de Saída** seria o Resultado do Método, onde ele deve entregar um valor esperado, se for um valor diferente significa que deu erro no teste.

---

<a name="casos"></a>

---

### Casos de Teste

Casos de teste são pares ordenados, onde possui os **Valores de Entrada** e os **Resultados Esperados**, onde:

* **Valores de Entrada** são os atributos de entrada no nosso teste que pode ser dividido em duas partes:
  * _Variáveis de entrada_ que controlam a aplicação, sendo os valores que vão ser usados nos testes
  * _Variáveis de Ambiente_ que influencia o Resultado, podendo ser o sistema operacional,kernell, programa,etc...
* **Resultados Esperados** seria o valor ou informação esperada do Teste, onde se o resultado não for o que foi anotado ele vai apresentar um Erro.

---

<a name="conceitos"></a>

---

### Conceitos complementares de casos de teste

Nome|para que serve
|---|---|
**Suíte de Teste**|Conjunto de casos de testes
**Execução de Testes**|Corresponde a atividade de executar casos de teste e observar seus resultados
**Critério de Adequação**|são as necessidade para que os testes entreguem o necessário para o projeto, é uma forma de estimar quando podemos parar de gerar casos de teste

---

<a name="criando"></a>

---

### Criando casos de testes

1. Criar a Tabela (_dados de entrada_,_resultados esperados_).
2. Descrição textual dos passos e resultados.
3. Script de uma ferramenta de automação(ex: capture-playback).
4. Classes ou métodos de testes.

<img src="Images/tabela-casos-teste.png">

---

<a name="passos"></a>

---

### Passos de Testes

* **Testar**: Avaliar o Software pela observação de sua execução.
* **Falha de teste**: Execução de um teste que revela um _defeito_ de software.
* **Depurar**: Processo de encontrar um _erro_ e por consequência uma _falha_ a partir da informação de um _defeito_.

---

<a name="objetivos"></a>

---

### Objetivos e Limites

* Teste exaustivo é impossivel, por isso é preciso priorizar testes potencialmente reveladores de defeitos.
* Quando se priorizam casos de teste é preciso saber que os defeitos não estão uniformemente distribuidos
* Testes são capazes de mostrar a presença de defeitos, mas não sua ausência.

**Paradoxo do Pesticida**

Assim como os diferentes tipos de perticida, os diferentes tipos de estratégia de teste sempre deixam algum tipo de defeito para trás. Combinando vários tipos de testes esse risco diminui.

Combinar estratégias é um boa idéia, mas não se pode esquecer que testar uma "app" é diferente de testar um foguete, por isso importa o contexto.

**Falácia da Ausência de Erros**

Se um software não apresenta um erro e mesmo assim é ruim de usar, isto corresponde que a verificação foi ok mas faltou a validação.

---

<a name="ciclo"></a>

---

### Teste no Ciclo de desenvolvimento

**Categoria de Teste**

* São classificados os testes com base em:
  * Na informação de entrada usado para definir os casos de testes
  * Nas características do produto que se deseja avaliar(informação da saída)

Categoria|Descrição|Opsições
|---|---|---|
Funcional|especificação do sistema|Funcional X Estrutural
Estrutural|código do projeto|Funcional X Estrutural
Estático|Não executa código|Estático X Dinâmico
Dinâmico|Executa Código|Estático X Dinâmico
Estatístico|Enfoque na confiabilidade| --
Aspectos não funcionais|Performance,Stress,Segurança,etc..| --

* Para cada categoria,existem diversas técnicas.

**Níveis de Testes**

* Cada atividade, ou etapas, que podemos escolher para compor o processo de teste, onde cada parte do sistema possui um tipo de teste diferente

<img src="Images/niveis-de-testes.png">

* **Teste unitários**: Cada componente do projeto é testado em separado.
* **Teste de integração**: Testa as interfaces entre os componentes.
* **Teste de sistema**: Extremo do teste de integração, onde analisa as funcionalidades do sistema totalmente.
* **Teste de Aceitação**: além de ter o programa funcionando, devemos verificar com o cliente se o que foi entregue está de acordo com o pedido. 

---

<a name="maturidade"></a>

---

### Níveis de maturidade de testes de software

1. Nível 0 = não existe diferença entre teste e depuração.
2. Nível 1 = o objetivo do teste é demonstrar correção.
3. Nível 2 = o objetivo do teste é demonstrar que o software não funciona.
4. Nível 3 = o objetivo do teste não é provar algo específico, mas reduzir o risco de utilização do software.
5. Nível 4: teste é uma disciplina mental que ajuda todos os profissionais a desenvolver software de melhor qualidade.

---