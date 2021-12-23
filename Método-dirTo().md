## Método dirTo()

Define um novo valor para a propriedade `dir`.

### Parâmetros

<dl>
  <dt><code>dir</code></dt>
  <dd>
    A nova direção da animação.<br />
    Uso
  </dd>
  <dd>Obrigatório</dd>
</dl>

> Este parâmetro recebe o mesmo tipo de valores da propriedade `dir`.

### Descrição

A alteração de direção é feita de forma fluida, ou seja, do progresso atual da animação para o novo progresso determinado pela nova direção.

### Exemplo de código

```javascript
const performer = wS('span')('height', 200);

setTimeout(() => {
  performer.dirTo('reverse');
}, 1000);
```
