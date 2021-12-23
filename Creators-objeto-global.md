## Creators objeto global

As funções **Creators** expõe um objeto que é compartilhado por todas, o objeto contém métodos e propriedades extremamente importantes.

### Acessando o objeto

Existe duas formas de ter acesso às propriedades e métodos do objeto em questão, através da propriedade _`global`_ ou pela chamada de uma função **Creator** sem a passagem de argumentos.

#### Exemplo de código - Propriedade global

```javascript
const creatorsGlobalObject = wS.global;
```

#### Exemplo de código - Chamada de função sem argumentos.

```javascript
const creatorsGlobalObject = wS();
```
