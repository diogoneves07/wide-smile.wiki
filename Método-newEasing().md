## Método newEasing()

Cria ou sobrescreve uma função easing customizada.

### Parâmetros

<dl>
  <dt><code>name</code></dt>
  <dd>
    <p>Um nome para uso da nova função easing.</p>
    <dl>
      <dt>Type</dt>
      <dd>
        <em><code>string</code></em>
      </dd>
      <dt>Uso</dt>
      <dd>Obrigatório</dd>
    </dl>
  </dd>
  <dt><code>callback</code></dt>
  <dd>
    <p>A função a ser executada para calcular os valores.</p>
    <dl>
      <dt>Type</dt>
      <dd>
        <em><code>function</code></em>
      </dd>
      <dt>Uso</dt>
      <dd>Obrigatório.</dd>
    </dl>
  </dd>
</dl>

### Descrição

A função passada como `callback` recebe alguns parâmetros:

<dl>
  <dt><code>time</code></dt>
  <dd>
    <em><code>number</code></em>. O tempo relacionado a animação(um valor de <code>0</code> a <code>1</code>).
  </dd>
  <dt><code>target</code></dt>
  <dd>
    <em><code>object</code></em
    >. O alvo a ser atingindo.
  </dd>
  <dt><code>index</code></dt>
  <dd>
    <em><code>number</code></em
    >. A posição do alvo no <em><code>array</code></em> de alvos.
  </dd>
  <dt><code>length</code></dt>
  <dd>
    <em><code>number</code></em
    >. O comprimento do <em><code>array</code></em> de alvos.
  </dd>
</dl>

### Exemplo de código

```javascript
// Criando a propriedade observada.

wS().newEasing('myEasing', (t, _el, i, total) => {
  return Math.sin(t * (i + 1)) ** total;
});

wS('span', 10, 'myEasing')('height', 250);
```
