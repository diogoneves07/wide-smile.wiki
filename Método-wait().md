## Método wait() 

Faz com que as animações posteriores a este, esperem a animação anterior alcançar um determinado tempo em execução antes de executarem.

> Disponível  a partir da versão `0.1.4`.

### Parâmetros

<dl>
  <dt><code>executionTime</code></dt>
  <dd>
    <p>O tempo a ser esperado.</p>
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

> Atualmente este método suporta apenas segundos ex: '4s'.

### Descrição

Este método informa a biblioteca que as animações criadas de forma imediata após a chamada dele, devem espera que a animação anterior alcance um determinado tempo em execução antes de executarem.

> Para saber o tempo em que uma animação ficará em execução basta multiplicar a duração da animação pela quantidade de interações.

#### Exemplo de código

```javascript
const performer = wS('span')(
  'backgroundColor',
  'red',
  {
    loop: 2,
    dur: 2
  }
).wait('3.5s')('width', 200);
```

