# ¿Por qué Javascript admite con agrado la programación funcional? - Closures

Una de las razones por las que JavaScript es amigo de la programación funcional es la existencia de las **closures**.

**¿Por qué?**

Porque permiten ir usando de forma parcial los parámetros. Me voy a explicar, porque yo antes creía entender las closures pero no es hasta ahora que he comprendido el potencial de las mismas.

## ¿Qué son las closures?

Lo primero es lo primero: qué es una closure.

Son funciones que manejan variables independientes. A mí esto me suena a chino, así que explicándolo con mis palabras de dummie, son funciones que están dentro de otra función y que son capaces de interpretar los datos que ésta le pasa. Pueden incluso no tener ningún parámetro o variable definida dentro, pero sí hacer cosas con las variables que le vienen en su ámbito cercano (el del padre que la contiene).

Un ejemplo inútil:

```js
    function inutilPadre() {
        const a = "Esta es una variable inútil que va a leer la función closure";
        function miClosure() {
            console.log(a);
        }
    }
```

La función closure no tiene declarada ninguna variable, es libre como el viento, pero es capaz de leer la de su progenitor.

## Vale, y esto ¿qué tiene que ver con la programación funcional?

Bueno, imaginemos que la función anterior hiciera esto:

```js
    function inutilPadre() {
        const a = "Esta es una variable inútil que va a leer la función closure";
        return function miClosure() {
            console.log(a);
        }
    }
    const closureAsignada = inutilPadre();
    closureAsignada(); //Esta es una variable inútil que va a leer la función closure
```

Ahora vemos que la función padre retorna la función closure, por lo tanto, podríamos asignar la función padre a una variable y cuando ésta se ejecute, se ejecutaría no sólo la función _inutilPadre_, sino también la closure.

Mmmm pues ahora que veo esto... me suena como de algo... Anda, claro! **Las funciones currificadas**!

Las closures nos van a permitir definir funciones (padre) que aplican un parámetro y devuelven otra función (closure) con otro parámetro diferente y así sucesivamente. A ver si podemos ver un ejemplo no tan inútil:

```js
    function asignarClase(className) {
        return function(element) {
            document.getElementbyId(element).classList.add(className);
        }
    }
    const hideElement = asignarClase('hide');
    const showElement = asignarClase('show');
    hideElement('myId');
    showElement('myId');
```

Se me acaba de ocurrir este ejemplo y me están hasta entrando ganas de aplicarlo a mis proyectos, con eso te lo digo "to".

