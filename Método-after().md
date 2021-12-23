## Método after()

Faz com que as animações posteriores a este, esperem a animação anterior alcançar um determinado número de interações antes de executarem.

### Parâmetros

<dl>
  <dt><code>amountIterations</code></dt>
  <dd>
    <p>A quantidade de interações.</p>
    <dl>
      <dt>Type</dt>
      <dd>
        <em><code>number</code></em>
      </dd>
      <dt>Uso</dt>
      <dd>Opcional</dd>
      <dt>Padrão</dt>
      <dd><code>1</code></dd>
    </dl>

  </dd>
</dl>

### Descrição

Este método informa a biblioteca que as animações criadas de forma imediata após a chamada dele, devem espera que a animação anterior alcance o número de interações especificado no argumento passado.

#### Exemplo de código

```javascript
const performer = wS('span')(
  'backgroundColor',
  'red',
  {
    loop: 5,
  }
).after(2)('width', 200);
```
