## Propriedade loop

Define a quantidade de vezes que os ciclos da animação devem ser executados.

### Type

_`number`_ | _`true`_ | _`string`_. Leitura e gravação.

### Descrição

Podemos utilizar o valor _`true`_ para que o ciclo da animação seja executado infinitamente.

### Valor padrão

O valor padrão é: `1`.

### Exemplo de código - Usando a propriedade

```javascript
const performer = wS('span');

performer('width', 300);

performer('height', 300, {
  loop: true,
});
```
