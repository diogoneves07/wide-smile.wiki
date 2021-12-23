## Propriedade progress

Obtém o valor atual em relação ao andamento da animação.

### Type

_`function`_. Leitura e gravação.

### Descrição

A função _`callback`_ definida como o valor desta propriedade será chamada a cada mudança no progresso da animação, ela também recebe um argumento:

<dl>
  <dt><code>progress</code></dt>
  <dd>
    <p>
      O andamento da animação(um valor de <code>0</code> a <code>100</code>.
    </p>
    <dl>
      <dt>Type</dt>
      <dd>
        <em><code>number</code></em>
      </dd>
    </dl>
  </dd>
</dl>

### Exemplo de código - Usando a propriedade

```javascript
const performer = wS('span')('height', 300, {
  progress: (p) => {
    console.log(p);
  },
});
```
