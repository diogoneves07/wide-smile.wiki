## Método newSpecialProperty()

Cria ou sobrescreve uma propriedade especial.

Uma propriedade especial pode ser criada a partir da junção de outras propriedades. Podemos fazer uso dela também para executar uma lógica para calcular determinados valores.

### Parâmetros 1

<dl>
  <dt><code>propertyName</code></dt>
  <dd>
    <p>O nome da nova propriedade a ser criada.</p>
    <dl>
      <dt>Type</dt>
      <dd>
        <em><code>string</code></em>
      </dd>
      <dt>Uso</dt>
      <dd>Obrigatório</dd>
    </dl>
  </dd>
  <dt><code>callback</code></dt>
  <dd>
    <p>
      A função a ser executada sempre que a propriedade for utilizada por uma animação.
    </p>
    <dl>
      <dt>Type</dt>
      <dd>
        <em><code>function</code></em>
      </dd>
      <dt>Uso</dt>
      <dd>Obrigatório.</dd>
    </dl>
  </dd>
</dl>

### Exemplo de código

```javascript
// Criando a propriedade especial.
wS().newSpecialProperty('Size', (value) => {
  return {
    width: value,
    height: value,
  };
});
```

### Parâmetros 2

<dl>
  <dt><code>propertiesAndCallbacks</code></dt>
  <dd>
    <p>
      Um objeto com propriedades chave-valor onde a chave é o nome da nova propriedade e o valor e o <code>callback</code> a ser usado.
    </p>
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

### Exemplo de código

```javascript
// Criando a propriedade especial.
wS().newSpecialProperty({
  Size: (value) => {
    return {
      width: value,
      height: value,
    };
  },
  // Poderíamos continuar adicionando mais propriedades...
});
```

### Descrição

A função passada como `callback` da propriedade especial, ela recebe alguns argumentos e deve retornar um objeto de propriedades. Abaixo esta os parâmetros que a função recebe.

<dl>
  <dt><code>value</code></dt>
  <dd>
    <em><code>string</code></em
    >. O valor definido para propriedade especial.
  </dd>
  <dt><code>target</code></dt>
  <dd>
    <em><code>object</code></em
    >. O alvo a ser atingindo.
  </dd>
  <dt><code>index</code></dt>
  <dd>
    <em><code>number</code></em
    >. A posição do alvo na lista de alvos.
  </dd>
</dl>

### Exemplo de código

```javascript
// Criando a propriedade especial.
wS().newSpecialProperty('Size', (value) => {
  return {
    width: value,
    height: value,
  };
});
```

O simples código acima, faria com que podemos usar a nova propriedade como qualquer outra. Esta faria a animação das propriedades _`CSS width`_ e _`height`_ ao mesmo tempo.

### Exemplo de código - Usando a propriedade

```javascript
wS('div', 2)('Size', 200);
```

### Retorno

A função **Creator** que o invocou.
