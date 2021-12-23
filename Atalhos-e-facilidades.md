## Atalhos e facilidades

Estes atalhos podem agilizar o processo de construção da animação.

### Usando índices

Após um primeiro uso de uma determinada propriedade podemos fazer referencia a ela através do seu índice:

#### Exemplo de código

```javascript
const performer = wS('span')(
  'backgroundColor',
  'red'
)
  ._(0 /* = backgroundColor */, 'green')
  ._(0 /* = backgroundColor */, 'blue');
```

Isso acontece porque a função **Performer** guarda em índices os nomes de propriedades que já foram utilizadas por animações criadas por ela, assim facilita, pois, não precisamos digitar o nome da propriedade toda vez que formos fazer uso dela.

### Valores compartilhados

Podemos compartilhar um valor entre duas propriedades que serão animadas através do caractere `_`:

#### Exemplo de código 1

```javascript
const performer = wS('span')._(
  'height_width',
  200
);
```

#### Exemplo de código 2

```javascript
const performer = wS('span')([
  { height_width: 200 },
  { 0_1: 50 },
  { 0_1: 300 },
]);
```

### Usar valor atual

Caso precisarmos usar o valor atual da propriedade no momento em que estamos declarando a animação, basta usar o caractere: `?`, como valor da propriedade.

#### Exemplo de código

```javascript
const performer = wS('span')
  ._('height', 200)
  ._(0, '?') // Valor atual da propriedade.
  ._(0, 400);
```
