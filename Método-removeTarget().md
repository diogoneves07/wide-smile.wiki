## Método removeTarget()

Remove um alvo da animação.

### Parâmetros

<dl>
  <dt><code>targets</code></dt>
  <dd>
    <p>Os alvos.</p>
    <dl>
      <dt>Type</dt>
      <dd>
        <p>
          <i><code>Array</code></i>
          | <i><code>CSS selector</code></i> | <i><code>DOM Node</code></i>
          | <i><code>object</code></i><br/>
          | <i><code>(CSS selector | DOM Node | object)[]</code></i><br/>
          | <i><code>DOM Node</code></i>
          | <i><code>NodeList</code></i>
        </p>
      </dd>
    </dl>

  </dd>

  <dt>Uso</dt>
  <dd>Obrigatório</dd>
</dl>

### Exemplo de código

```javascript
const performer = wS('span')('height', 200)(
  'top',
  300
);

setTimeout(() => {
  performer.removeTarget('span');
}, 500);
```
