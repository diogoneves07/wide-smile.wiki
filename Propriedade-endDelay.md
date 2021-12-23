## Propriedade endDelay

Define um intervalo no final de cada ciclo da animação e somente após esse intervalo a animação começa a executar o próximo ciclo.

### Type

_`number`_ | _`string`_. Leitura e gravação.

### Descrição

O valor numérico é entendido como segundos, ou seja, `1` é `1s`.

### Valor padrão

O valor padrão é: `0`.

### Exemplo de código - Usando a propriedade

```javascript
const performer = wS('span')('height', 300, {
  endDelay: 2,
});
```
