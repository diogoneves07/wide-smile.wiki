### Método set()

Define um valor imediatamente para uma determinada propriedade.

### #Parâmetros 1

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
      <dd>Obrigatório</dd>
    </dl>
  </dd>

  <dt><code>propertyValue</code></dt>
  <dd>
    <p>O valor para a propriedade</p>
    <dl>
      <dt>Type</dt>
      <dd>
        <em><code>any</code></em>
      </dd>
      <dt>Uso</dt>
      <dd>Obrigatório.</dd>
    </dl>
  </dd>
</dl>

#### Parâmetros 2

<dl>
  <dt><code>properties</code></dt>
  <dd>
    <p>Um objeto de propriedades e valores.</p>
    <dl>
      <dt>Type</dt>
      <dd>
        <em><code>object</code></em>
      </dd>
      <dt>Uso</dt>
      <dd>Obrigatório.</dd>
    </dl>
  </dd>
</dl>

#### Exemplo de código

```javascript
const performer = wS('span').set('height', 200);
```
