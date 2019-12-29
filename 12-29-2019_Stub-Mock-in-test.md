# Stub Mock

Los mock tipo stub, son funciones que devuelven algo o nos da una determinada respuesta o bien hace un throw.

```js
it('handle errors in client while saving', () => {
    client.save = () => { //stub
        throw 'Connection timed out';
    }
    expect(() => {service.calculate('1 +2')})
        .toThrow('Couldn't save the operation: ' + 'Connection timed out');
});
```

En el servicio:

```js
export default function createServiceClient(client) {
    return {
        calculate: (operation) => {
	    let numbers = operation.split('+');
	    let resultValue = Number(numbers[0]) + Number(numbers[1]);
	    let operationResult = {
	        value: resultValue,
		isSuccessful: true
            };
            try {
	        client.save(operationResult);  // Se intenta realizar la ejecución
            } catch(error) {
                throw "Couldn't save the operation: " + error;
            }
	    return operationResult;	
        }
    }
}
```