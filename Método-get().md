## Método get()

Obtém o valor atual de uma determinada propriedade usada na animação.

### Parâmetros 1

<dl>
  <dt><code>propertyName</code></dt>
  <dd>
    <p>A propriedade.</p>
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

### Retorno

Um objeto com as determinadas propriedades:

<dl>
  <dt><code>value</code></dt>
  <dd>
    <p>
      <em><code>any</code></em>. O valor que será aplicado a propriedade.
    </p>
  </dd>
  <dt><code>propertyName</code></dt>
  <dd>
    <p>
      <em><code>string</code></em
      >. O nome da propriedade.
    </p>
  </dd>
  <dt><code>target</code></dt>
  <dd>
    <p>
      <em><code>object</code></em
      >. O alvo a ser atingindo.
    </p>
  </dd>
</dl>

### Exemplo de código

```javascript
const performer = wS('span').get('height', 200);
```
