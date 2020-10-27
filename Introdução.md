[Voltar](Home)
|---|

---

### Garantia da Qualidade de Software

* A área de Garantia de Qualidade de Software envolve diferentes técnicas e ferramentas para a **Verificação** e **Validação** de Software.

* **Validação**: procura verficar se as funcionalidades oferecidas são aquelas que o usuário precisa/gostaria. essa validação é feita direto com o cliente que pediu o projeto.

* **Verificação**: verifica se o sistema se comporta conforme o especificado,ou seja, não possui bugs e se foi implementado corretamente segundo o que foi especificado.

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

### Termos muito utilizados

Termo|seu uso
|---|---|
**Bug**| é um erro que o código faz que não era esperado, podendo prejudicar o projeto de Software.
**Defeito**|é a manifestação externa do estado de erro quando se interfere na saída gerada.
**Erro**|é o estado interno que diverge do estado desejado.
**Falha**|é um problema no código que quando executado causa um erro

* Na execução de um teste, se leva a detecção de **defeitos**.
* Na depuração do sistema permite detectar o estado de **erro** e levar, possivelmente, a descoberta de uma falha.

### 