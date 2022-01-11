<img src='https://github.com/diogoneves07/wide-smile/blob/main/other/img/small-wide-smile.png' alt='WideSmile - logo' width='380px' />

# Documentação

A documentação é pequena, mas será o suficiente para dominar a biblioteca e criar animações incríveis. Abaixo esta a ordem de leitura recomendada:

- [Introdução](https://github.com/diogoneves07/wide-smile/wiki/Resumo-%7C-Introdu%C3%A7%C3%A3o/)

> Um resumo/introdução dos recursos e novidades mais atraentes da biblioteca. Excelente para quem não perder tempo lendo a API de uma biblioteca que talvez não vá utilizar.

- [Creators](https://github.com/diogoneves07/wide-smile/wiki/Creators)

- [Performers](https://github.com/diogoneves07/wide-smile/wiki/Performers)

- [Chamada imediata](https://github.com/diogoneves07/wide-smile/wiki/Chamada-imediata)

- [Método \_()](<https://github.com/diogoneves07/wide-smile/wiki/M%C3%A9todo-_()>)

- [Método $()](<https://github.com/diogoneves07/wide-smile/wiki/M%C3%A9todo-$()>)

- [Propriedades e valores animáveis](https://github.com/diogoneves07/wide-smile/wiki/Propriedades-e-valores-anim%C3%A1veis)

- [Atalhos e facilidades](https://github.com/diogoneves07/wide-smile/wiki/Atalhos-e-facilidades)

- [keyframes](https://github.com/diogoneves07/wide-smile/wiki/Keyframes)

- [after()](<https://github.com/diogoneves07/wide-smile/wiki/M%C3%A9todo-after()>)

- [wait()](<https://github.com/diogoneves07/wide-smile/wiki/M%C3%A9todo-wait()>)

- [cycle()](<https://github.com/diogoneves07/wide-smile/wiki/M%C3%A9todo-cycle()>)

- [Método to()](<https://github.com/diogoneves07/wide-smile/wiki/M%C3%A9todo-to()>)

- [Easings functions](https://github.com/diogoneves07/wide-smile/wiki/Easings-functions)

Opções para a animação:

- [dur](https://github.com/diogoneves07/wide-smile/wiki/Propriedade-dur)

- [loop](https://github.com/diogoneves07/wide-smile/wiki/Propriedade-loop)

- [easing](https://github.com/diogoneves07/wide-smile/wiki/Propriedade-easing)

- [dir](https://github.com/diogoneves07/wide-smile/wiki/Propriedade-dir)

- [delay](https://github.com/diogoneves07/wide-smile/wiki/Propriedade-delay)

- [endDelay](https://github.com/diogoneves07/wide-smile/wiki/Propriedade-endDelay)

- [autoPlay](https://github.com/diogoneves07/wide-smile/wiki/Propriedade-autoPlay)

- [drive](https://github.com/diogoneves07/wide-smile/wiki/Propriedade-drive)

- [progress](https://github.com/diogoneves07/wide-smile/wiki/Propriedade-progress)

- [round](https://github.com/diogoneves07/wide-smile/wiki/Propriedade-round)

- [targets](https://github.com/diogoneves07/wide-smile/wiki/Propriedade-targets)

- [reset](https://github.com/diogoneves07/wide-smile/wiki/Propriedade-reset)

- [autoDestroy](https://github.com/diogoneves07/wide-smile/wiki/Propriedade-autoDestroy)

Creators objeto global

- [Acessando o objeto](https://github.com/diogoneves07/wide-smile/wiki/Creators-objeto-global)

- [new()](<https://github.com/diogoneves07/wide-smile/wiki/M%C3%A9todo-new()>)

- [newEasing()](<https://github.com/diogoneves07/wide-smile/wiki/M%C3%A9todo-newEasing()>)

- [dfs](https://github.com/diogoneves07/wide-smile/wiki/Propriedade-dfs)

- [asyncLoading](https://github.com/diogoneves07/wide-smile/wiki/Propriedade-asyncLoading)

- [performers](https://github.com/diogoneves07/wide-smile/wiki/Propriedade-performers)

- [all](https://github.com/diogoneves07/wide-smile/wiki/Propriedade-all)

- [observeds](https://github.com/diogoneves07/wide-smile/wiki/Propriedade-observeds)

- [specials](https://github.com/diogoneves07/wide-smile/wiki/Propriedade-specials)

- [version](https://github.com/diogoneves07/wide-smile/wiki/Propriedade-version)

Propriedades customizadas / Hooks

> Por mais que temos uma quantidade incrível de propriedades que essa biblioteca é capaz de animar, as vezes podemos querer ter uma propriedade só nossa, que resolve um determinado caso. Com isso em mente, a nossa biblioteca expõe métodos poderosos que são capazes de criar propriedades que podem ser usadas como qualquer outra, abstraindo toda complexidade por trás dela:

- [newObservedProperty()](<https://github.com/diogoneves07/wide-smile/wiki/M%C3%A9todo-newObservedProperty()>)

- [deleteObservedProperty()](<https://github.com/diogoneves07/wide-smile/wiki/M%C3%A9todo-deleteObservedProperty()>)

- [newSpecialProperty()](<https://github.com/diogoneves07/wide-smile/wiki/M%C3%A9todo-newSpecialProperty()>)

- [deleteSpecialProperty()](<https://github.com/diogoneves07/wide-smile/wiki/M%C3%A9todo-deleteSpecialProperty()>)

Escalonamento / Stagger

> O escalonamento nos permiti animar uma propriedade ou espaçar um determinado valor entre os alvos da animação, com isso, cada alvo recebe o valor individual para a propriedade.

- [Sintaxe para escalonamento](https://github.com/diogoneves07/wide-smile/wiki/Escalonamento-%7C-Stagger)

Os métodos que serão apresentados a seguir podem ser usados de duas formas:

```javascript
performer.method();
```

Ou

```javascript
creator.method();
```

Entretanto, há diferenças em seus efeitos colaterais:

 Ao usar o método por uma função **Performer** estamos aplicando este método a todas as animações criadas por esta função.

 Ao usar o método por uma função **Creator**, estamos aplicando este método a todas as funções **Performer** que esta função **Creator** criou, e cada função **Performer** aplicará o método em todas as animações criadas por ela.

Manipuladores de eventos

- [on()](<https://github.com/diogoneves07/wide-smile/wiki/M%C3%A9todo-on()>)

- [off()](<https://github.com/diogoneves07/wide-smile/wiki/M%C3%A9todo-off()>)

Métodos de controle de animação

- [now()](<https://github.com/diogoneves07/wide-smile/wiki/M%C3%A9todo-now()>)

- [play()](<https://github.com/diogoneves07/wide-smile/wiki/M%C3%A9todo-play()>)

- [load()](<https://github.com/diogoneves07/wide-smile/wiki/M%C3%A9todo-load()>)

- [ready()](<https://github.com/diogoneves07/wide-smile/wiki/M%C3%A9todo-ready()>)

- [pause()](<https://github.com/diogoneves07/wide-smile/wiki/M%C3%A9todo-pause()>)

- [resume()](<https://github.com/diogoneves07/wide-smile/wiki/M%C3%A9todo-resume()>)

- [restart()](<https://github.com/diogoneves07/wide-smile/wiki/M%C3%A9todo-restart()>)

- [end()](<https://github.com/diogoneves07/wide-smile/wiki/M%C3%A9todo-end()>)

- [cancel()](<https://github.com/diogoneves07/wide-smile/wiki/M%C3%A9todo-cancel()>)

- [destroy()](<https://github.com/diogoneves07/wide-smile/wiki/M%C3%A9todo-destroy()>)

Métodos de controle de interação

> Estes métodos são excelentes para aplicar uma determinada mudança de direção ou comportamento em uma animação, sem comprometer as interações seguintes.

- [go()](<https://github.com/diogoneves07/wide-smile/wiki/M%C3%A9todo-go()>)

- [back()](<https://github.com/diogoneves07/wide-smile/wiki/M%C3%A9todo-back()>)

- [jump()](<https://github.com/diogoneves07/wide-smile/wiki/M%C3%A9todo-jump()>)

- [revert()](<https://github.com/diogoneves07/wide-smile/wiki/M%C3%A9todo-revert()>)

- [speed()](<https://github.com/diogoneves07/wide-smile/wiki/M%C3%A9todo-speed()>)

Métodos de controle de alvos

> Estes métodos aplicam alterações, obtém dados ou removem os alvos das animações.

- [set()](<https://github.com/diogoneves07/wide-smile/wiki/M%C3%A9todo-set()>)

- [get()](<https://github.com/diogoneves07/wide-smile/wiki/M%C3%A9todo-get()>)

- [remove()](<https://github.com/diogoneves07/wide-smile/wiki/M%C3%A9todo-remove()>)

- [removeTarget()](<https://github.com/diogoneves07/wide-smile/wiki/M%C3%A9todo-removeTarget()>)

Métodos para alteração de propriedade

> Estes métodos podem ser utilizados para alterar um valor que foi definido para uma determinada propriedade.

- [dirTo()](<https://github.com/diogoneves07/wide-smile/wiki/M%C3%A9todo-dirTo()>)
