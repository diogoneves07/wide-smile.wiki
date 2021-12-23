## Método speed()

Controla a velocidade da execução da interação atual.

### Parâmetros

<dl>
  <dt><code>multiplyDur</code></dt>
  <dd>
    <p>
      A velocidade em que o processo deve ser realizado. A velocidade é
      calculada multiplicando o valor deste parâmetro pelo o valor da
      propriedade <code>dur</code>.
    </p>
    <dl>
      <dt>Type</dt>
      <dd>
        <em><code>number</code></em>
      </dd>
      <dt>Uso</dt>
      <dd>Obrigatório.</dd>
    </dl>
  </dd>
</dl>

> Caso o valor passado seja negativo então a velocidade será o valor da propriedade `dur` menos o resultado da multiplicação.

### Exemplo de código

```javascript
const performer = wS('span')('height', 200);

setTimeout(() => {
  performer.speed(2 /* 4s */);
}, 1000);
```
