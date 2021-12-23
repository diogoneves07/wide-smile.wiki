## Método deleteSpecialProperty()

Remove definitivamente uma ou mais propriedades especiais.

### Parâmetros

<dl>
  <dt><code>propertiesNames</code></dt>
  <dd>
    <p>O nome da propriedade a ser removida.</p>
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
wS().deleteSpecialProperty('size');
// or
wS().deleteSpecialProperty(
  'size',
  'propertyName' /*...*/
);
```

### Descrição

Este método pode receber múltiplos argumentos.

### Retorno

A função **Creator** que o invocou.
