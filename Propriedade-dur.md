## Propriedade dur

Define o tempo que uma animação leva para completar um ciclo.

### Type

_`number`_ | _`string`_. Leitura e gravação.

### Descrição

O valor numérico é entendido como segundos, ou seja, `2` é `2s`.

### Valor padrão

O valor padrão é: `1`.

### Exemplo de código - Usando a propriedade

```javascript
const performer = wS('span', 3 /* =  dur */);
performer('width', 300);

performer('height', 300, {
  dur: 5,
});
```
