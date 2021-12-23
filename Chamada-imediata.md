## Chamada imediata

Um **Performer** é uma função, ou seja, podemos chama-lo imediatamente após sua criação.

### Descrição

A chamada imediata tem como objetivo principal ligar a animação que está sendo criada por ela, a outra que tinha sido criada anteriormente a ela, com isso, as animações começaram a executar simultaneamente. No entanto, quando não há nenhuma outra chamada anterior a chamada imediata, a animação criada é tratada como normal.

### Exemplo de código

```javascript
const performer = wS('span')('width', 200);
```
