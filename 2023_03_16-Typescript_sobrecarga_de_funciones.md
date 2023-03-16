# Sobrecarga de funciones (Overloading) en Typescript

Las sobrecargas de funciones (también conocidas como "funciones con múltiples aridades") permiten definir una función con diferentes tipos y cantidades de parámetros. En otras palabras, una sobrecarga de función es una versión alternativa de una función que **acepta diferentes parámetros y devuelve diferentes valores.**

Cada sobrecarga se define mediante una firma de función separada, que especifica los tipos y el número de parámetros que la función acepta, así como el tipo de valor que devuelve. Cuando se llama a una función sobrecargada, TypeScript intenta determinar la sobrecarga correcta a partir del número y tipos de argumentos proporcionados.

Las sobrecargas de funciones son útiles cuando se necesita una función que pueda manejar diferentes situaciones de entrada, como diferentes tipos de datos o diferentes cantidades de argumentos. Al utilizar sobrecargas de funciones, se puede proporcionar una interfaz más clara y fácil de entender para los usuarios de la función, ya que se pueden llamar con diferentes combinaciones de argumentos. Además, pueden ayudar a prevenir errores de tiempo de ejecución, ya que TypeScript proporciona información de tipo para cada sobrecarga de función y puede detectar errores de tipo antes de que el código se ejecute.

```typescript
function add(a:string, b:string):string; // Tipamos la función 'add' para que reciba 2 strings y retorne un string

function add(a:number, b:number): number;  // Tipamos la función 'add' para que reciba 2 number y retorne un number

function add(a: any, b:any): any { // Tipamos la funcion diciendo que puede recibir 2 any y retornar un any
    return a + b;
}

add("Hello ", "Steve"); // returns "Hello Steve" 
add(10, 20); // returns 30

```