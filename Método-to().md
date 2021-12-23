## Método to()

Um açúcar sintático para determinar os valores inicias e finais das propriedades de animação.

### Descrição

O método _`to()`_ faz com que as propriedades e seus valores da declaração de animação anterior a ele seja tratado como os valores inicias e, as propriedades e valores que forem definidos nele seja os valores a serem alcançados durante a animação.

### Exemplo de código

```javascript
const performer = wS('span')({
  width: 50,
  height: 100,
}).to({
  width: 150,
  height: 200,
});
```

> É recomendado o uso deste método imediatamente após a declaração de animação a qual ele será aplicado.

### Atalhos de uso

Este método permiti o uso de atalhos que podem facilitar a declaração da animação:

- Ao passar um único argumento, este é estendido como o valor a ser aplicado a todas as propriedades:

```javascript
const performer = wS('span')({
  width: 50,
  height: 100,
}).to(200);
```

- Podemos passar um `array` com valores para cada propriedade conforme a ordem em que elas foram definidas.

### Exemplo de código

```javascript
const performer = wS('span')({
  width: 50,
  height: 100,
}).to([200 /* = width */, 150 /* = height */]);
```
