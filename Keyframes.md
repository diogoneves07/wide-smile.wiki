## Keyframes

Quadros-chave / keyframes definem o avanço da animação.

### Descrição

Podemos fazer uso deles de forma simples como são normalmente usados:

#### Exemplo de código 1

```javascript
const performer = wS('span')([
  { backgroundColor: 'red' },
  { 0: 'green' },
  { 0: 'blue' },
]);
```

#### Exemplo de código 2

```javascript
const performer = wS('span')('backgroundColor', [
  'red',
  'green',
  'blue',
]);
```

### Espaçamento dos quadros

Para espaçar os quadros podemos fazer o uso da propriedade `offset` dentro dos objetos no _`array`_ keyframes, o valor pode ser um número de `0` a `1` ou um _`array`_ de números:

```javascript
const performer = wS('span')([
  { backgroundColor: 'red' },
  { 0: 'green', offset: 0.5 },
  { 0: 'green', 1: [0.8, 1] },
  { 0: 'blue' },
]);
```

Os quadros-chave sem a propriedade `offset` serão espaçados uniformemente entre os quadros adjacentes.

> Se não houver nenhuma propriedade `offset`, os _keyframes_ serão espaçados de acordo com sua posição.
