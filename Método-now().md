## Método now()

Envia as animações para a fila de carregamento com alta prioridade.

### Descrição

Normalmente a biblioteca prioriza a execução das animações que estão em processo de animação, com isso, quando uma animação já esta animando seus alvos as outras criadas posteriormente são carregadas em intervalos liberando assim a fila de execução.

Os benefícios são evitar uma rara recursão em caso de animações pesadas e a animação que está em execução é executada de forma mais fluida, entretanto, com essa técnica deixamos o carregamento de novas animações um pouco mais lento, mas ao usar este método informamos a biblioteca que desejamos que esta animação seja carregada de forma mais agressiva com alta prioridade.

### Exemplo de código

```javascript
const performer = wS('span')('height', 200).now();
```
