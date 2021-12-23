## Propriedade targets

Define os alvos da animação.

### Type

_`Array`_ |<br>

_`CSS selector`_ | _`DOM Node`_ | _`object`_<br>

_`(CSS selector | DOM Node | object)[]`_<br>

| _`DOM Node`_ | _`NodeList`_ |. Leitura e gravação.

### Descrição

Podemos utilizar qualquer seletor CSS, DOM element, ou objeto JavaScript, e até mescla estes em um _`array`_.

### Exemplo de código - Usando a propriedade

```javascript
const performer = wS('span' /* = targets */);

performer('width', 300);

performer('height', 300, {
  targets: ['span', 'div'],
});
```
