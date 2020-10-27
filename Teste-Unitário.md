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