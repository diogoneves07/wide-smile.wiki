## Propriedade asyncLoading

O modo de carregamento das animações.

### Type

_`boolean`_. Leitura e gravação.

### Descrição

Define se o carregamento das animações deve ocorrer de forma assíncrona.

<dl>
  <dt><code>true</code></dt>
  <dd>
    As animações são carregadas de forma assíncrona, em que normalmente as mais
    simples são carregadas primeiro.
  </dd>
  <dt><code>false</code></dt>
  <dd>
    As animações são carregadas de forma síncrona, ou seja, o carregamento é
    feito conforme a ordem de chegada.
  </dd>
</dl>

### Valor padrão

O valor padrão é: `false`.

### Exemplo de código

```javascript
wS().asyncLoading;
```
