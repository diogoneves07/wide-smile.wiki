## Propriedade dir

Define como a animação deve ser reproduzida.

### Type

_`string`_. Leitura e gravação.

### Descrição

A lista abaixo informa os valores possíveis.

<dl>
  <dt><code>normal</code></dt>
  <dd>
    Todas as iterações da animação são reproduzidas na direção da forma como foram especificadas.
  </dd>
  <dt><code>reverse</code></dt>
  <dd>
    Todas as iterações da animação são reproduzidas na direção inversa da forma como foram especificadas.
  </dd>
  <dt><code>alternate</code></dt>
  <dd>
    As iterações ímpares são reproduzidas na direção <code>normal</code> e as pares são reproduzidas em uma direção <code>reverse</code>.
  </dd>
  <dt><code>alternate-reverse</code></dt>
  <dd>
    As iterações ímpares são reproduzidas na direção <code>reverse</code> e as pares são reproduzidas em uma direção <code>normal</code>.
  </dd>
</dl>

### Nota

No momento da declaração da animação, ao usar esta propriedade com um dos valores: `alternate` ou `alternate-reverse` e não definir um valor para a propriedade `loop`, a propriedade `loop` será definida automaticamente: `2`, ou seja, fará a animação ter duas interações.

### Valor padrão

O valor padrão é: `normal`

### Exemplo de código - Usando a propriedade

```javascript
const performer = wS(
  'span' /* = targets */,
  3,
  'easeOutInSine'
);
performer('width', 300);

performer('height', 300, {
  dir: 'alternate',
});
```
