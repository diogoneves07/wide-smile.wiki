## Método cancel()

Cancela a execução da animação e remove as alterações feitas nos alvos.

### Exemplo de código

```javascript
const performer = wS('span')('height', 200);

setTimeout(() => {
  performer.cancel();
}, 500);
```
