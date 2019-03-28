# Unidades de medida en CSS

Hoy en el trabajo me he encontrado con un problema de accesibilidad. Hay un header que está fijado y que es un componente de polymer independiente del resto de la página. Para que el contenido principal de la página se posiciones justo después del header y no quede por debajo, necesito pasar el dato de la medida del header al componente que alberga el contenido principal.

Ahora mismo, se hace un cálculo del header, el cual va cambiando dependiendo de varios factores y se pasa ese dato.

El problema es que hay personas que tienen que hacer zoom a la fuente (no a la página) para poder ver mejor y, en esos casos es cuando vemos que existen problemas por usar px como medida, ya que aumenta la fuente, pero no el contenedor. Los píxeles son inamovibles.

Así que voy a tratar de hacer la tranformación del cálculo, que está en píxeles a rem para que se adapte.

He consultado este post en el que está explicado maravillosamente cómo funcionan las unidades de médida que existen en css

https://franciscoamk.com/unidades-de-medida-en-css/

Bravo!