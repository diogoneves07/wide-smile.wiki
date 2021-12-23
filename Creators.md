## Creators

São funções que contêm propriedades e métodos e tem como principal objetivo criar **Performers**, definir padrões e criar outros **Creators**. Também são capazes de aplicar métodos em todos os **Performers** que forem criados por eles e por consequência mudam o comportamento das animações.

### Parâmetro formal

<dl>
  <dt><code>options</code></dt>
  <dd>
    <p>Um objeto de opções para as animações.</p>
    <dl>
      <dt>Type</dt>
      <dd>
        <em><code>object</code></em>
      </dd>
      <dt>Uso</dt>
      <dd>Obrigatório.</dd>
    </dl>
  </dd>
</dl>

#### Exemplo de código

```javascript
wS({
  targets: 'div',
  dur: 2,
});
```

### Parâmetros Atalho

Podemos passar múltiplos argumentos em que cada um será aplicado as determinadas propriedades conforme as regras abaixo:

- O primeiro argumento deve ser sempre um valor destinado à propriedade `targets`.

A partir do primeiro argumento podemos passar valores de forma não ordenada pela sua posição, mas sim pelo seu tipo:

- Os argumentos do tipo _`string`_ são aplicados da seguinte forma: caso o valor seja compatível a propriedade `dir` então ele será aplicado a ela, se não, será aplicado a propriedade `easing`.

- O primeiro argumento do tipo _`number`_ é aplicado a propriedade `dur` e o segundo a propriedade `loop`.

- O argumento do tipo _`function`_ é aplicado a propriedade `easing`.

> Caso use o atalho e passe um valor destinado a propriedade `loop`, em que a intenção será fazer com que a animação seja executada infinitamente não use _`true`_, use _`Infinity`_.

- O primeiro argumento do tipo _`boolean`_ é aplicado a propriedade `autoPlay`.

- Podemos também passar um objeto de opções, junto ao outros argumentos.

#### Exemplo de código 1

```javascript
wS(
  'div' /** = targets */,
  2 /** = dur */,
  'easeOutInSine' /** = easing */
);
```

#### Exemplo de código 2

```javascript
wS(
  'div' /** = targets */,
  2 /** = dur */,
  'easeOutInSine' /** = easing */,
  {
    drive: 'fluid-random-offset',
  }
);
```

> Pode ser confuso em um primeiro momento, mas ao começar a construir animações verá que faz sentido.

### retorno

um **Performer**.
