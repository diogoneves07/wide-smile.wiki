## Método jump()

Faz a animação saltar o seu progresso para um determinado ponto e continuar a iteração a partir dele.

### Parâmetros

<dl>
<dt><code>part</code></dt>
<dd>O ponto da animação. Este deve ser um valor entre <code>0</code> e <code>1</code>, onde <code>0</code> significa o início da interação e <code>1</code> o final.</dd>
</dl>

### Exemplo de código

```javascript
const performer = wS('span')('height', 200);

setTimeout(() => {
  performer.jump(0);
}, 200);
```
