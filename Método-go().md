## Método go()

Faz a animação retornar seu progresso atual para um determinado ponto e finaliza a iteração.

### Parâmetros

<dl>
  <dt><code>part</code></dt>
  <dd>
    <p>
      O ponto da animação. Este deve ser um valor entre <code>0</code> e
      <code>1</code>, onde <code>0</code> significa o início da interação e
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
  performer.go(0);
}, 500);
```
