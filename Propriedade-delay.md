## Propriedade delay

Define um intervalo no início de cada ciclo da animação e somente após esse intervalo a animação começa a executar o ciclo.

### Type

_`number`_ | _`string`_. Leitura e gravação.

### Descrição

O valor numérico é entendido como segundos, ou seja, `2` é `2s`.

### Valor padrão

O valor padrão é: `0`.

### Exemplo de código - Usando a propriedade

```javascript
const performer = wS('span')('height', 300, {
  delay: 2,
});
```
