## Propriedade round

Arredonda os valores das propriedades.

### Type

_`number`_. Leitura e gravação.

### Descrição

Ao valores das propriedades são arredondados de acordo com o valor definido para esta propriedade.

### Exemplo de código

```javascript
const performer = wS('span')('height', 300, {
  round: 1,
});
```

O código acima faria com que a animação da propriedade `CSS height` só permitisse valores inteiros.
