# Operadores de miembros. Notación por punto o por corchete

Los operadores de miembros son los que nos permiten acceder a las propiedades y métodos de objetos. 

¿Qué formas hay de acceder a los valores de los objetos o arrays a través de sus propiedades o claves? 

## Accediendo a las propiedades de un objeto

Tenemos un objeto como el siguiente: 

    const myObject = {};

    myObject.name = "Aida";
    myObject.lastName = "Albarrán";

    //myObject
    //{name: "Aida", lastName: "Albarrán"}

[Código en gist](https://gist.github.com/Alienah/9b04ae6089971b1ce07bb82a41e830e5)


Si quisiéramos acceder a la propiedad "name", lo que primero se nos va a ocurrir es hacerlo así:

    myObject.name
    //Aida

Esta forma de acceder es por **notación por punto**.

Sin embargo, las propiedades de un objeto se pueden entender como claves, similares a las que pueden encontrar en un array, con lo que también podríamos acceder a esa propiedad así:

    myObject["name"]
    //Aida

Esta otra forma de acceder es por **notación por corchetes**

La clave que introducimos entre los corchetes tiene que ser un string, y aunque no pusiéramos un string dentro, haría un toString() internamente.

## Accediendo a las claves de un array.

Ahora bien... Imaginemos que tenemos un array en el que hemos especificado unas claves asociadas a unos valores (recordemos que podemos personalizar esas claves). La primera opción que se nos puede venir a la cabeza para hacerlo es a través de los corchetes, ya que estamos habituados a acceder a determinadas posiciones de los arrays a través de su claves con los corchetes (**notación por corchete**, de nuevo) 

    const myList = [];
    myList["name"] = "Nombre por defecto";
    myList["example"] = "Ejemplo por defecto";

    //myList
    //[name: "Nombre por defecto", example: "Ejemplo por defecto"]

[Código en gist](https://gist.github.com/Alienah/b882defea5b2451e6d1699e43c4736f2)

Sin embargo, lo que yo no imaginaba es que también se pudiera acceder a esas claves a través de la **notación por punto**, como en los objetos, pero luego pensándolo, tiene toda la lógica del mundo...

    myList.tipo = "Tipo por defecto";

    //myList
    //[
    // example: "Ejemplo por defecto"
    // name: "Nombre por defecto"
    // tipo: "Tipo por defecto"
    // ]

    //myList.name
    //Nombre por defecto

[Código en gist](https://gist.github.com/Alienah/8f2c9de51b60a927fb520171c2120bdb)

Links:

https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Property_Accessors
