Hoy he desarrollado la implementación de algunos métodos que tiene ya incorporado Javascript, éstos son map, filter y reduce.

* MAP.

Devuelve un array con los resultados de la funcionalidad que se haya especificado y aplicada a cada uno de los elementos de la lista input

De modo que la implementación de lo que haría map por dentro sería algo así:

```js
    function map(fn, array) {
        let newArray = [];
        for (let i = 0; i < array.length; i++) {
            const element = array[i];
            let newElement = fn(element);
            newArray.push(newElement);        
        }
        return newArray;
    };
```

* FILTER

Crea un array con los elementos que cumplan la condición especificada

La implementación sería algo así:

```js
    function filter(predicate, array) {
        //devuelve un array que cumple el predicado
        let filterArray = [];
        for (let i = 0; i < array.length; i++) {
            const element = array[i];
            if(predicate(element)){
                filterArray.push(element);
            }
        }
        return filterArray;
    };
```

* REDUCE

Aplica una función a un acumulador y a cada elemento del array y devuelve el valor acumulado.

La implementación sería algo así:

```js
    function reduce(fn, baseValue, array) {
        //devuelve un valor del mismo tipo que baseValue
        //la funcion procesa el acumulador o baseValue y el elemento dentro del array y devuelve el acumulador
        let acc = baseValue;
        for (let i = 0; i < array.length; i++) {
            let newAcc = fn(acc, array[i]);
            acc = newAcc;
        }
        return acc;
    };
```