## Propriedade pauseDocHidden

Define se a animação deve ser pausada quando o documento não estiver visível.

### Type

_`boolean`_. Leitura e gravação.

### Valor padrão

O valor padrão é: `true`.

### Exemplo de código - Usando a propriedade

```javascript
const performer = wS('span')('height', 300, {
  pauseDocHidden: false,
});
```
