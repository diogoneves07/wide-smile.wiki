## Método play()

Envia a animação para fila de execução e a executa quando ela estiver pronta.

### Exemplo de código

```javascript
const performer = wS(
  'span'
  false /* = autoPlay */
)('height', 200);

setTimeout(() => {
  performer.play();
}, 500);
```

> Antes de usar este método certifique-se que propriedade `autoPlay` esta definida como _`false`_.
