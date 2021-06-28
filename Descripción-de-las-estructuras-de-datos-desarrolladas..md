## Algoritmo de huffman: El algoritmo consiste en la creación de un árbol binario que tiene cada uno de los símbolos por hoja, y construido de tal forma que siguiéndolo desde la raíz a cada una de sus hojas se obtiene el código Huffman asociado a él.
 ##   - Se crean varios árboles, uno por cada uno de los símbolos del alfabeto.
 ##   - Se toman los dos árboles de menor frecuencia, y se unen creando un nuevo árbol. 
 ##   - Se repite el paso 2 hasta que solo quede un árbol.

## Con este árbol se puede conocer el código asociado a un símbolo, así como obtener el símbolo asociado a un determinado código. 

## Paridad: Consiste en añadir un bit de más a la cadena que queremos enviar, y que nos indicará si el número de unos (bits puestos a 1) es par o es impar. Si es par incluiremos este bit con el valor = 0, y si no es así, lo incluiremos con valor = 1. Se utiliza para retomar información cuando una parte de esta ha sido dañada o simplemente no existe dejando parte de la estructura binaria del archivo incompleta. 