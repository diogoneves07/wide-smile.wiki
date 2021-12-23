## Método revert()

Reverte o progresso alcançado pela interação atual.

### Parâmetros

<dl>
  <dt><code>endIteration</code></dt>
  <dd>
    <p>
      Define se a interação atual deve ser encerrada quando alcançar o ponto
      máximo da reversão.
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

### Exemplo de código

```javascript
const performer = wS('span')('height', 200);

setTimeout(() => {
  performer.revert();
}, 1000);
```
