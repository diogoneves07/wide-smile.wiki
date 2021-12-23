## Propriedade reset

Define se as alterações feitas pela animação devem ser removidas após a conclusão.

### Type

_`boolean`_. Leitura e gravação.

### Valor padrão

O valor padrão é: `false`.

### Exemplo de código - Usando a propriedade

```javascript
const performer = wS('span')('height', 300, {
  reset: true,
});
```
