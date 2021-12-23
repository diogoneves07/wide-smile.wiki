## Método ready()

Carrega cada animação criada anterior a chamada desse método e as executa da forma que foram estruturadas.

### Descrição

As animações só serão executadas quando todas forem carregadas.

### Exemplo de código

```javascript
const performer = wS('span')('height', 200)._(
  'width',
  200
)('backgroundColor', 'red');

performer.ready();
```
