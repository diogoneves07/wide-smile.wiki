## Método end()

Avança todos os valores das propriedades da animação para o seu momento de conclusão.

### Exemplo de código

```javascript
const performer = wS('span')('height', 200);

setTimeout(() => {
  performer.end();
}, 500);
```
