## Propriedades e valores animáveis

Nossa biblioteca é capaz de animar diversas propriedades, lidar com múltiplos valores, além de dispor de atalhos através de sintaxe especial.

### CSS Properties

Todas as propriedades CSS podem ser animadas.

#### Prefixos

Não prefixe as propriedades você mesmo, a biblioteca já faz isso automaticamente, por exemplo:(`transform` caso necessário se torna `webkit-transform`) em navegadores Webkit.

#### Unidades

Caso a unida de medida não seja especificada ela será adicionada automaticamente(Normalmente `px` ou `deg`).

#### CSS Transform

Esta propriedade deve ser animada através de suas funções individualmente.

> **Atenção:** Atualmente as funções de transformação só trabalham com as unidades `px` e `deg`.

| Propriedades válidas | Unidade padrão |
| -------------------- | -------------- |
| `translateX`         | `px`           |
| `translateY`         | `px`           |
| `translateZ`         | `px`           |
| `rotate`             | `deg`          |
| `rotateX`            | `deg`          |
| `rotateY`            | `deg`          |
| `rotateZ`            | `deg`          |
| `scale`              | —              |
| `scaleX`             | —              |
| `scaleY`             | —              |
| `scaleZ`             | —              |
| `skew`               | `deg`          |
| `skewX`              | `deg`          |
| `skewY`              | `deg`          |
| `perspective`        | `px`           |

#### Cores

Algumas propriedades lidam com valores relacionados a cores veja abaixo os suportados:

| Accepts     | Example                     |
| ----------- | --------------------------- |
| Hexadecimal | `'#FFF'` or `'#FFFFFF'`     |
| RGB         | `'rgb(255, 255, 255)'`      |
| RGBA        | `'rgba(255, 255, 255, .2)'` |
| HSL         | `'hsl(0, 100%, 100%)'`      |
| HSLA        | `'hsla(0, 100%, 100%, .2)'` |

### Attributes / Atributos

Qualquer Atributos DOM contendo um valor numérico pode ser animado.

### Propriedades diretas

Qualquer propriedade acessível através da notação de ponto contendo um valor numérico pode ser animada.

```
target.property
```

#### scrollTop e scrollLeft

Ao usar estas propriedades tendo como alvo elemento `HTML` podemos também definir seus valores através de porcentagem:

```javascript
const performer = wS('div', 2);
performer('scrollTop', '50%');
```
