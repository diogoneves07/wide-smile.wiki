## Método on()

Acrescenta ouvintes de evento.

### Eventos de animação

#### Parâmetros

<dl>
  <dt><code>eventName</code></dt>
  <dd>
    <p>
      O nome do evento de interesse ou a propriedade. A lista abaixo refere-se
      apenas aos eventos de animação:
    </p>
    <dl>
      <dt><code>play</code></dt>
      <dd>
        <p>Ocorre apenas uma vez quando a animação é enviada.</p>
      </dd>
      <dt><code>load</code></dt>
      <dd>
        <p>Ocorre apenas uma vez quando a animação é carregada.</p>
      </dd>
      <dt><code>start</code></dt>
      <dd>
        <p>Ocorre apenas uma vez na primeira intercalação da animação.</p>
      </dd>
      <dt><code>change</code></dt>
      <dd>
        <p>Ocorre cada intercalação da animação.</p>
      </dd>
      <dt><code>loopStart</code></dt>
      <dd>
        <p>Ocorre a cada início de interação.</p>
      </dd>
      <dt><code>loopEnd</code></dt>
      <dd>
        <p>Ocorre a cada interação concluída.</p>
      </dd>
      <dt><code>end</code></dt>
      <dd><p>Ocorre apenas uma vez quando a animação é concluída.</p></dd>
      <dt><code>cancel</code></dt>
      <dd><p>Ocorre quando a animação é cancelada.</p></dd>
      <dt><code>destroy</code></dt>
      <dd><p>Ocorre quando a animação é destruída.</p></dd>
      <dt><code>callback</code></dt>
      <dd>
        <p>
          A função a ser chamada quando o evento especificado ocorrer. Recebe
          dois argumentos:
        </p>
      </dd>
      <dt><code>eventName</code></dt>
      <dd><p>O nome do evento ocorrido.</p></dd>
      <dt><code>performer</code></dt>
      <dd>
        <p>A função <strong>Performer</strong>.</p>
      </dd>
    </dl>
  </dd>
</dl>

#### Exemplo de código 

```javascript
const performer = wS('span')('height', 200);

performer.on('end', () => {
  alert('The End');
});
```

### Propriedades animáveis.

Podemos também ouvir futuras aplicação de estilo para qualquer propriedade usada nas animações:
#### Parâmetros

<dl>
  <dt><code>propertyName</code></dt>
  <dd>
    <p>O nome da propriedade de interesse.</p>
  </dd>

  <dt><code>callback</code></dt>
  <dd>
    <p>
      A função a ser chamada quando o evento especificado ocorrer. Recebe dois
      argumentos:
    </p>
    <dl>
      <dt><code>eventName</code></dt>
      <dd><p>O nome do evento ocorrido.</p></dd>
      <dt><code>performer</code></dt>
      <dd>
        <p>A função <strong>Performer</strong>.</p>
      </dd>
    </dl>
  </dd>
</dl>

#### Descrição

O _`callback`_ recebe um parâmetro, um objeto com as determinadas propriedades:

<dl>
  <dt><code>value</code></dt>
  <dd>
    <p>
      <em><code>any</code></em>. O valor que será aplicado a propriedade.
    </p>
  </dd>
  <dt><code>propertyName</code></dt>
  <dd>
    <p>
      <em><code>string</code></em
      >. O nome da propriedade.
    </p>
  </dd>
  <dt><code>target</code></dt>
  <dd>
    <p>
      <em><code>object</code></em
      >. O alvo a ser atingindo.
    </p>
  </dd>
</dl>

#### Nota

Para evitar a aplicação da propriedade aos alvos das animações basta retornar _`false`_.

#### Exemplo de código 

```javascript
const performer = wS('span')('height', 200);

performer.on('height', (o) => {});
```

### Tempo em execução.

Podemos adicionar ouvintes para serem chamados quando a animação alcançar um determinado tempo em execução.
> Disponível a partir da versão 0.1.4.

#### Parâmetros

<dl>
  <dt><code>executionTime</code></dt>
  <dd>
    <p>O determinado tempo em execução de interesse.</p>
  </dd>

  <dt><code>callback</code></dt>
  <dd>
    <p>
      A função a ser chamada quando o evento especificado ocorrer. Recebe dois
      argumentos:
    </p>
    <dl>
      <dt><code>eventName</code></dt>
      <dd><p>O nome do evento ocorrido.</p></dd>
      <dt><code>performer</code></dt>
      <dd>
        <p>A função <strong>Performer</strong>.</p>
      </dd>
    </dl>
  </dd>
</dl>

#### Nota

Este evento ocorrerá apenas uma vez, com isso não é necessário remover o ouvinte.

#### Exemplo de código

```javascript
const performer = wS(
  'span',
  3,
  2 /*loop*/
)('height', 200);

performer.on('5.5s', (o) => {});
```
