## Performers

São funções que contêm propriedades e métodos e tem como principal objetivo realizar as animações e controla-las.

### Parâmetros formais

#### Parâmetros 1

<dl>
  <dt><code>properties</code></dt>
  <dd>
    <p>Um objeto com as propriedades a serem animadas.</p>
    <dl>
      <dt>Type</dt>
      <dd>
        <em><code>object</code></em>
      </dd>
      <dt>Uso</dt>
      <dd>Obrigatório.</dd>
    </dl>
  </dd>
  <dt><code>options</code></dt>
  <dd>
    <p>Um objeto de opções para a animação.</p>
    <dl>
      <dt>Type</dt>
      <dd>
        <em><code>object</code></em>
      </dd>
      <dt>Uso</dt>
      <dd>Opcional.</dd>
    </dl>
  </dd>
</dl>

```javascript
const performer = wS('span');
performer(
  {
    width: 150,
    height: 150,
    borderRadius: '100%',
  },
  { dur: 2, loop: 4, dir: 'alternate' }
);
```

#### Parâmetros 2

<dl>
  <dt><code>property</code></dt>
  <dd>
    <p>A propriedade a ser animada.</p>
    <dl>
      <dt>Type</dt>
      <dd>
        <em><code>string</code></em>
      </dd>
      <dt>Uso</dt>
      <dd>Obrigatório.</dd>
    </dl>
  </dd>
  <dt><code>propertyValue</code></dt>
  <dd>
    <p>O valor a ser alcançado pela animação.</p>
    <dl>
      <dt>Type</dt>
      <dd>
        <em><code>string</code></em> | <em><code>Array</code></em> |
        <em><code>function</code></em>
      </dd>
      <dt>Uso</dt>
      <dd>Obrigatório.</dd>
    </dl>
  </dd>
  <dt><code>options</code></dt>
  <dd>
    <p>Um objeto de opções para a animação.</p>
    <dl>
      <dt>Type</dt>
      <dd>
        <em><code>object</code></em>
      </dd>
      <dt>Uso</dt>
      <dd>Opcional.</dd>
    </dl>
  </dd>
</dl>

```javascript
const performer = wS('span');
      performer(
        'width',
         200
        { dur: 2, loop: 4, dir: 'alternate' }
      );
```

### Parâmetros atalhos

Podemos passar múltiplos argumentos em que cada um será aplicado as determinadas propriedades conforme as regras abaixo:

- O argumento do tipo _`string`_ são aplicados da seguinte forma: O valor seja compatível para a propriedade `dir` então ele será aplicado a ela, se não, será aplicado a propriedade `easing`.

- O argumento do tipo _`function`_ é aplicado a propriedade `easing`.

- O argumento do tipo _`number`_ será aplicado a propriedade `dur`.

- O argumento do tipo _`boolean`_ será aplicado a propriedade `autoDestroy`.

#### Exemplo 1

```javascript
const performer = wS('span');
      performer(
        'width',
         200
         3 /* = dur */
      );
```

#### Exemplo 2

```javascript
const performer = wS('span');
performer(
  {
    width: 150,
    height: 150,
    borderRadius: '100%',
  },
  true /* = autoDestroy */
);
```
