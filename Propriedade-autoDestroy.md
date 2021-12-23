## Propriedade autoDestroy

Define se animação deve ser destruída após sua conclusão.

### Type

_`boolean`_. Leitura e gravação.

### Valor padrão

O valor padrão é: `false`.

### Exemplo de código - Usando a propriedade

```javascript
const performer = wS('span');

performer('height', 300, {
  autoDestroy: true,
});
```
