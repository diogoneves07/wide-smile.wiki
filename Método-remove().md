## Método remove()

Remove a propriedade da animação.

### Parâmetros

<dl>
  <dt><code>propertyName</code></dt>
  <dd>
    <p>A proprieade.</p>
    <dl>
      <dt>Type</dt>
      <dd>
        <em><code>string</code></em>
      </dd>
      <dt>Uso</dt>
      <dd>Obrigatório.</dd>
    </dl>
  </dd>
</dl>

### Exemplo de código

```javascript
const performer = wS('span')('height', 200)(
  'top',
  300
);

setTimeout(() => {
  performer.remove('height', 'top');
}, 500);
```
