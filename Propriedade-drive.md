## Propriedade drive

Define os deslocamentos da animação.

### Type

_`Array`_ | _`string`_ | _`function`_. Leitura e gravação.

### Descrição

Com esta propriedade podemos controlar nossas animações com maestria e facilidade.

Na lista abaixo esta os valores disponíveis ao utilizar a propriedade com um valor do tipo _`string`_, todos estes valores são redefinidos a cada novo ciclo da animação.

<dl>
  <dt>
    <em><code>string</code></em>
  </dt>
  <dd>
    <p><code>normal</code></p>
  </dd>
  <dd>
    <p>
      Faz com a propriedade respeite o deslocamento definido na propriedade
      <code>dir</code>.
    </p>
  </dd>
  <dd>
    <p>
      Partindo sempre da chave inicial, é sorteado uma chave que foi definida
      nos quadros-chave da animação, a chave sorteada será o progresso máximo a
      ser alcançado pelo atual ciclo da animação.
    </p>
  </dd>
  <dd>
    <p><code>random-offset</code></p>
  </dd>
  <dd>
    <p>
      Partindo sempre da chave inicial, é sorteado um deslocamento de
      <code>0</code> a <code>100</code>, o valor sorteado será o progresso
      máximo a ser alcançado pelo atual ciclo da animação.
    </p>
  </dd>
  <dd>
    <p><code>fluid-random-keys</code></p>
  </dd>
  <dd>
    <p>
      Partindo sempre do progresso alcançado no ciclo anterior, é sorteado uma
      chave que foi definida nos quadros-chave da animação, a chave sorteada
      será o progresso máximo a ser alcançado pelo atual ciclo da animação.
    </p>
  </dd>
  <dd>
    <p><code>fluid-random-offset</code></p>
  </dd>
  <dd>
    <p>
      Partindo sempre do progresso alcançado no ciclo anterior, é sorteado um
      deslocamento de <code>0</code> o valor sorteado será o progresso máximo a
      ser alcançado pelo atual ciclo da animação.
    </p>
  </dd>
</dl>

### Exemplo de código 1

```javascript
const performer = wS('span')('height', 300, {
  drive: 'fluid-random-offset',
});
```

Outro tipo que podemos passar é um _`Array`_, especificando como queremos que a animação se desloque.

### Exemplo de código 2

```javascript
const performer = wS('span')('height', 300, {
  drive: [100, 15, 75, 0],
});
```

No exemplo acima, estaríamos definindo que nossa animação teria quatro interações, a na primeira se deslocaria entre `0` e `100`, ou seja, animando por um ciclo completo. Já na segunda interação ela partiria do valor alcançado na interação anterior: `100`, para o próximo valor no _`Array`_: `15`, realizando então uma animação de reversão. Esta lógica permanece durante os ciclos da animação.

### Exemplo de código 3

```javascript
const performer = wS('span')('height', 300, {
  drive: [
    [/* Inicio: */ 50, /* Fim: */ 100],
    15,
    [/* Inicio: */ 20, /* Fim: */ 100],
    0,
  ],
});
```

No exemplo acima, vemos que Também podemos definir o ponto de início e fim das interações.

Caso definirmos a quantidade de interações maior que a quantidade de valores no _`Array`_, ao chegar ao último valor a contagem recomeçar, ou seja, parti do primeiro valor do _`Array`_.

Podemos passar no último valor do _`Array`_, o valor do tipo _`string`_ (que já vimos acima), com isso passamos o controle de deslocamento da animação de volta para biblioteca.

### Exemplo de código 4

```javascript
const performer = wS('span')('height', 300, {
  drive: [100, 15, 75, 0, 'fluid-random-offset'],
});
```

Pode ser útil fazer com que cada alvo da animação tenha o valor a ser alcançado pelo ciclo atual, determinado individualmente, para isso podemos passar uma função simples:

### Parâmetros recebidos

<dl>
  <dt><code>target</code></dt>
  <dd>
    <p>O alvo da animação.</p>
    <dl>
      <dt>Type</dt>
      <dd>
        <em><code>object</code></em>
      </dd>
    </dl>
  </dd>
  <dt><code>index</code></dt>
  <dd>
    <p>A posição do alvo na lista.</p>
    <dl>
      <dt>Type</dt>
      <dd>
        <em><code>number</code></em>
      </dd>
    </dl>
  </dd>
  <dt><code>length</code></dt>
  <dd>
    <p>O comprimento da lista.</p>
    <dl>
      <dt>Type</dt>
      <dd>
        <em><code>number</code></em>
      </dd>
    </dl>
  </dd>
</dl>

### Exemplo de código 5

```javascript
const performer = wS('span')('height', 300, {
  drive: () => 'fluid-random-offset',
});
```

### Nota

No momento da declaração da animação, ao usar esta propriedade com um valor diferente de `normal` e não definir um valor para a propriedade `loop`, a propriedade `loop` será definida automaticamente da seguinte forma:

_`Array`_:

Com o comprimento do _`Array`_ passado.

_`string`_:

Será definida com o valor `Infinity`.

Caso passe um _`Array`_ e seu último valor seja uma _`string`_ o valor da propriedade _`loop`_ será definido como `Infinity`.

> No caso de definir o valor desta propriedade com um função a regra acima vale para o valor retornado da função.

### Valor padrão

O valor padrão é: `normal`.
