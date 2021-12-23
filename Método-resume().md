## Método resume()

Retoma a execução da animação que havia sido pausada.

### Exemplo de código

```javascript
const performer = wS('span')('height', 200);

setTimeout(() => {
  performer.pause();
}, 200);

setTimeout(() => {
  performer.resume();
}, 500);
```
