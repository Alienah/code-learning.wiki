# Operadores de miembros. Notación por punto o por corchete

Los operadores de miembros son los que nos permiten acceder a las propiedades y métodos de objetos. 

¿Qué formas hay de acceder a los valores de los objetos o arrays a través de sus propiedades o claves? 

## Accediendo a las propiedades de un objeto

Tenemos un objeto como el siguiente: 

```js
    const myObject = {};

    myObject.name = "Aida";
    myObject.lastName = "Albarrán";

    //myObject
    //{name: "Aida", lastName: "Albarrán"}
```

Si quisiéramos acceder a la propiedad "name", lo que primero se nos va a ocurrir es hacerlo así:

```js
    myObject.name
    //Aida
```

Esta forma de acceder es por **notación por punto**.

Sin embargo, las propiedades de un objeto se pueden entender como claves, similares a las que pueden encontrar en un array, con lo que también podríamos acceder a esa propiedad así:

```js
    myObject["name"]
    //Aida
```

Esta otra forma de acceder es por **notación por corchetes**

La clave que introducimos entre los corchetes tiene que ser un string, y aunque no pusiéramos un string dentro, haría un toString() internamente.

## Accediendo a las claves de un array.

Ahora bien... Imaginemos que tenemos un array en el que hemos especificado unas claves asociadas a unos valores (recordemos que podemos personalizar esas claves). La primera opción que se nos puede venir a la cabeza para hacerlo es a través de los corchetes, ya que estamos habituados a acceder a determinadas posiciones de los arrays a través de su claves con los corchetes (**notación por corchete**, de nuevo) 

```js
    const myList = [];
    myList["name"] = "Nombre por defecto";
    myList["example"] = "Ejemplo por defecto";

    //myList
    //[name: "Nombre por defecto", example: "Ejemplo por defecto"]
```

Sin embargo, cuando estamos asignando esas claves en realidad lo que estamos haciendo es asignar unas propiedades con unos valores, es decir, que no son elementos en un array, sino una lista de propiedades y lo que yo no imaginaba es que también se pudiera acceder a esas propiedades a través de la **notación por punto**, como en los objetos, pero luego pensándolo, tiene toda la lógica del mundo...

```js
    myList.tipo = "Tipo por defecto";

    //myList
    //[
    // example: "Ejemplo por defecto"
    // name: "Nombre por defecto"
    // tipo: "Tipo por defecto"
    // ]

    //myList.name
    //Nombre por defecto
```

Links:

https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Property_Accessors
