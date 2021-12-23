## Método \_()

Comece executar a animação após a conclusão da anterior.

### Descrição

Ao realizar uma animação através deste método seu principal objetivo é fazer com que esta animação, só se inicie após a conclusão da animação anterior. No entanto, quando não houver nenhuma outra chamada anterior a chamada através deste método a animação criada é tratada como normal.

### Exemplo de código

```javascript
const performer = wS('span')._('width', 200);
```
