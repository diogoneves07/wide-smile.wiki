## Método cycle()

Faz com que as animações possam ser executadas novamente da maneira que foram ou estão sendo estruturadas.

### Parâmetros

<dl>
  <dt><code>loopOrDir</code></dt>
  <dd>
    <p>
      A quantidade de interações ou a direção em que as animações devem ser
      executadas.
    </p>
    <dl>
      <dt>Type</dt>
      <dd>
        <em><code>number</code></em> | <em><code>true</code></em> |
        <em><code>'normal'</code></em> | <em><code>'alternate'</code></em>
      </dd>
      <dt>Uso</dt>
      <dd>Opcional</dd>
      <dt>Padrão</dt>
      <dd><code>1</code></dd>
    </dl>
  </dd>
</dl>

> Por padrão o ciclo terá duas interações. Caso queira interações infinitas passe: `true`

<dl>
  <dt><code>dir</code></dt>
  <dd>
    <p>A direção em que as animações devem ser executadas.</p>
    <dl>
      <dt>Type</dt>
      <dd>
        <em><code>'normal'</code></em> | <em><code>'alternate'</code></em>
      </dd>
      <dt>Uso</dt>
      <dd>Opcional</dd>
      <dt>Padrão</dt>
      <dd><code>'normal'</code></dd>
    </dl>
  </dd>
</dl>

### Descrição

Com este método podemos repetir a execução das animações cridas pela função **Performer**, na ordem em que foram estruturadas, o que é muito poderoso, pois, podemos estrutura de forma semelhante a uma `timeline` (em que as animações são executadas em sequência) ou estruturar da forma que necessitarmos:

#### Exemplo de código 1 - Timeline

```javascript
const performer = wS('span')
  .cycle(4, 'alternate')
  ._('backgroundColor', 'red')
  ._(0, 'green')
  ._(0, 'blue');
```

O exemplo simples acima simularia uma `timeline`. Para adicionar mais um membro a ela bastaria repetir a chamada:

#### Exemplo de código 1 - Timeline

```javascript
const performer = wS('span')
  .cycle(4, 'alternate')
  ._('backgroundColor', 'red')
  ._(0, 'green')
  ._(0, 'blue');

setTimeout(() => {
  performer._(0, 'yellow');
}, 500);
```

Podemos fazer mais que uma `timeline`:

#### Exemplo de código 2

```javascript
const performer = wS('span')
  .cycle(4, 'alternate')
  ._('backgroundColor', 'red')('width', 200, {
    dur: 2,
  })
  ._(0, 'green')
  ._(0, 'blue');
```

Como vimos anteriormente podemos criar animações de formas diferentes em que cada uma tem um efeito, isso também é aplicado ao `cycle`. No exemplo acima a animação que alteraria a propriedade `CSS backgroundColor` para `'green'` só seria executada após a animação que anima a propriedade `CSS width`.
