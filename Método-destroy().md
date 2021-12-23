## Método destroy()

Parra a animação e destrói todos os dados relacionados a ela.

### Parâmetros

<dl>
  <dt><code>removeChanges</code></dt>
  <dd>
    <p>
      Define se as alterações feitas nos alvos da animação devem ser removidas.
    </p>
    <dl>
      <dt>Type</dt>
      <dd>
        <em><code>boolean</code></em>
      </dd>
      <dt>Uso</dt>
      <dd>Opcional.</dd>
    </dl>
  </dd>
</dl>

> Apenas use este parâmetro caso queria que as alterações sejam removidas, para isso passe: _`true`_.

### Exemplo de código

```javascript
const performer = wS('span')('height', 200);

setTimeout(() => {
  performer.destroy(true);
}, 500);
```
