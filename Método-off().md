## Método off()

Remove um ouvinte de evento.

### Parâmetros

<dl>
  <dt><code>eventName</code></dt>
  <dd><p>O nome do evento.</p></dd>
  <dt><code>callback</code></dt>
  <dd>
    <p>
      A função utilizada na inserção do ouvinte ou um valor
      número(<code>index</code>) a partir do <code>0</code> conforme a ordem de
      inserção de ouvintes.
    </p>
  </dd>
</dl>

### Exemplo de código

```javascript
const performer = wS('span')('height', 200).on(
  'end',
  () => {
    alert('The End');
  }
);

performer.off('end', 0);
```
