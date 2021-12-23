## Método back()

Faz a animação retornar seu progresso atual para um determinado ponto e continuar a iteração a partir dele.

### Parâmetros

<dl>
  <dt><code>part</code></dt>
  <dd>
    <p>
      O ponto da animação. Este deve ser um valor entre <code>0</code> e
      <code>1</code>, em que <code>0</code> significa o início da interação e
      <code>1</code> o final.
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

### Exemplo de código

```javascript
const performer = wS('span')('height', 200);

setTimeout(() => {
  performer.back(0);
}, 1000);
```
