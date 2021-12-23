## Propriedade easing

Define como a animação irá progredir em um ciclo de sua duração.

### Type

_`string`_ | _`function`_. Leitura e gravação.

### Descrição

Esta propriedade recebe o nome dado a uma função de easing ou uma função easing que recebe os seguintes parâmetros:

<dl>
  <dt><code>time</code></dt>
  <dd>
      O tempo relacionado a animação(um valor de <code>0</code> a <code>1</code>).
  </dd>
  <dt><code>target</code></dt>
  <dd>
    <em><code>object</code></em>. O alvo a ser atingindo.
  </dd>
  <dt><code>index</code></dt>
  <dd>
    <em><code>number</code></em>. A posição do alvo no
    <em><code>array</code></em> de alvos.
  </dd>
  <dt><code>length</code></dt>
  <dd>
    <em><code>number</code></em>. O comprimento do
    <em><code>array</code></em> de alvos.
  </dd>
</dl>

### Exemplo de código 1

```javascript
const performer = wS(
  'span',
  3,
  'easeOutInSine' /* = easing */
);
performer('width', 300);

performer('height', 300, {
  easing: 'linear',
});
```

### Exemplo de código 2

```javascript
wS('span', 2)('height', 250, {
  easing: (t, _el, i, total) => {
    return Math.sin(t * (i + 1)) ** total;
  },
});
```

### Valor padrão

O valor padrão é: `linear`.
