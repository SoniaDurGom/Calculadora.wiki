Los archivos están distribuidos de tal forma que visualmente sean de fácil acceso y con nombres descriptivos.

# COMPONENTES

## - [Carpeta JS](https://github.com/SoniaDurGom/Calculadora/tree/main/JS)
Esta carpeta contiene el programa de la calculadora en dicho lenguaje, pudiendo realizar tanto suma, resta, multiplicación y división.
### Variables globales
* resultado --> Resultado de la operación
* num1 --> Valor del primer operador, entero.
* num2 --> Valor del segundo operador, entero.
* operador --> Valor de Operación a realizar, char.
#### Variables utilizadas para recibir como num1 y num2 números de más de un digito.
* numCadena --> El valor del número guardado como cadena. Así se pueden concatenar los números y mostrarse en la interfaz.
* aux --> Variable auxiliar, para guardar el valor de numCadena como entero. Almacena temporalmente los valores que finalmente se guardarán en num1 y num2. 
* count --> Contador utilizado para poder recibir como num2 un numero de varios dígitos.

### Funciones
#### Lógica. Sobre estos se realizan los test.
* obtenerNumero(numero) --> Recibe los números que se usarán en la operación y los guarda en la variable correspondiente. (num1 o num2)
* obtenerOperador(operador) --> Recibe el operador que se usará en la operación y lo guarda en la variable correspondiente. (operador)
* sumar() --> Devuelve la suma de los números recibidos.
* restar() --> Devuelve la resta de los números recibidos.
* multiplicar() --> Devuelve la multiplicación de los números recibidos.
* dividir() --> Devuelve la división de los números recibidos. 
* borrar() --> Establece todos los valores globales a null.
* calcular() --> Según el operador seleccionado se devolverá el resultado de la cuenta.

#### Comunicación con la interfaz.
* mostrar() --> Muestra el numero por pantalla.
* imprimirNumero(numero) --> Muestra el numero por pantalla
* imprimirOperador(operador) --> Muestra el numero por pantalla.
* clr() --> Borra la pantalla de la calculadora


## - [Carpeta testing](https://github.com/SoniaDurGom/Calculadora/tree/main/Testing)
En ella se incluye el archivo test.js para realizar comprobaciones y asegurarnos de que funciona el programa correctamente.
Comprobaciones realizadas:
* Obtención de los números y operadores introducidos adecuadamente.
* Funcionamiento del borrado.
* Cada una de las operaciones que realiza la calculadora, con números decimales, con números negativos, con numero negativo el primero o el segundo únicamente funcionen también como deberían..
## - [Carpeta HTML](https://github.com/SoniaDurGom/Calculadora/tree/main/HTML)
En ella se encuentra el archivo HTML de la aplicación para darle forma a nuestra calculadora.
## - [Carpeta CSS](https://github.com/SoniaDurGom/Calculadora/tree/main/CSS)
En ella se encuentra el archivo CSS, el cuál enlazado con el archivo HTML aplica el estilo deseado:
Construido de manera que la calculadora se pueda adaptar a diferentes formatos de pantalla.

En este hemos realizado mediante le uso de grid una retícula para que el panel de las teclas de la calculadora se mas fácil de modificar y modularizar, hemos incluido animaciones para el movimiento de brazos y piernas mediante el uso de la propiedad 'background-image' además de transiciones en los botones, etc..
## - [Carpeta  imágenes](https://github.com/SoniaDurGom/Calculadora/tree/main/IMG)
Contiene imágenes en formato svg (realizadas con Adobe Illustrator) para aplicar como fondo en el HTML y así poder aplicar la propiedad 'background-image'.


