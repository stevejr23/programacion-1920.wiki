# El tipo booleano
Una expresión booleana (o expresión lógica) es evaluada como verdadera (true) o falsa (false). Python provee el tipo de dato booleano que puede contener los valores True o False. Muchas funciones y operaciones retornan objetos booleanos.
La palabra reservada not puede ser utilizada para invertir un valor booleano.
>>> not True

>>False

¿Qué es falso?
Todo objeto en Python tiene un valor booleano. Los siguientes elementos se evalúan como False:

* None
* False
* 0 (sea un entero o un número de coma flotante).
* Colecciones vacías (cadenas, tuplas, listas y diccionarios – "", (,), [], {}).
* Instancias de clases que contengan el método especial __nonzero__().
* Instancias de clases que implementen __len__() para retornar False o cero.

Ejemplo de una clase que se evalúa como False:

>>> class A():

...     def __len__(self):

...         return 0

...

>>> class B():

...     def __nonzero__(self):

...         return 0

...

>>> a = A()

>>> bool(a)

False

>>> b = B()

>>> bool(b)

False

El resto de los objetos se evalúan como True.

## Operadores de comparación
Los operadores <, <=, >, >=, == y != comparan el valor de dos objetos y retornan True o False. La comparación depende del tipo de los objetos. Véase este enlace (en inglés) para saber cómo redefinir el operador de comparación de una clase.

>>> 10 == 10 
True

>>> 5 < 3
False

## Encadenando los operadores de comparación
Los operadores comparativos pueden encadenarse. Considera los siguientes ejemplos:

>>> x = 2

>>> 1 < x < 3
True

>>> 10 < x < 20
False

>>> 3 > x <= 2
True

>>> 2 == x < 4
True

La comparación es efectuada entre cada par de los términos a evaluar. Así, en el primer ejemplo, Python primero evalúa 1 < x y luego x < 3. Si ambos son verdaderos, entonces el resultado de la comparación también lo es. De esto se deduce que a < b < c es equivalente a (a < b) and (b < c), lo cual difiere del comportamiento de otros lenguajes en los que dicha expresión sería considerada como (a < b) < c.

## Evaluación de las operaciones lógicas
La evaluación de una expresión al utilizar los operadores and u or sigue las siguientes reglas:

* and y or evalúan una expresión de izquierda a derecha.
* La operación and, si todos los valores son True, retorna el último en ser evaluado. Si algún valor es falso, retorna el primero.
* or retorna el primer valor que sea True. Si todos son False, retorna el último.

Operador	            Descripción

not x	Retorna True si x es True; False en caso contrario.

x and y	Retorna x si x es False; y en caso contrario.

x or y	Retorna y si x es False; x en caso contrario.

## Operadores de pertenencia
* in se evalúa como True si se encuentra un objeto en una determinada colección (cadenas, listas, tuplas, etc.); False en caso contrario.
* not in es la negación de lo anterior.

>>> "buen" in "este es un buen ejemplo"
True

>>> "buen" not in "este es un buen ejemplo"
False
## Operadores de identidad
* is se evalúa como True si las referencias en ambos lados del operador apuntan al mismo objeto; False en caso contrario. (Véase Diferencia entre variables en Python y otros lenguajes).
* is not es la negación de lo anterior.

>>> a = "hola"

>>> b = a

>>> b is a
True

>>> a = [1, 2, 3]

>>> b = [1, 2, 3]

>>> a is b
False
## Operadores binarios
Los operadores binarios son empleados para comparar números enteros en su representación binaria. Así, la operación binaria and entre los enteros 5 y 4 se realiza en realidad entre los números binarios 101 y 100.
<table>
<tr>
<th>Operador binario</th>
<th>Descripción</th>
</tr>
<tr>
<td>
<code>>></code>
</td>
<td>
Desplazamiento (<em>shift</em>) izquierdo
</td>
</tr>
<tr>
<td>
<code><<</code>
</td>
<td>
Desplazamiento (<em>shift</em>) derecho
</td>
</tr>
<tr>
<td>
<code>&amp;</code>
</td>
<td>
<code>and</code> binario
</td>
</tr>
<tr>
<td>
<code>^</code>
</td>
<td>
xor (<code>or</code> exclusivo) binario
</td>
</tr>
<tr>
<td>
<code>|</code>
</td>
<td>
<code>or</code> binario
</td>
</tr>
<tr>
<td>
<code>~</code>
</td>
<td>
<code>not</code> binario
</td>
</tr>
</table>
Las operaciones de desplazamiento binario pueden dividir o multiplicar por potencias de 2 fácilmente (la conversión a número entero es implícita):

>>> 25 >> 2
6

>>> 25 << 2
100

Nótese que si un desplazamiento excede 2^31, la operación elimina los bits restantes y cambia el signo.

El operador not funciona da la siguiente manera:

>>> ~38
-39

>>> ~-38
37
## Orden de evaluación
La siguiente tabla muestra el orden de evaluación de los operadores desde los primeros en evaluarse hasta los últimos. Por ejemplo, la multiplicación está antes que la adición, porque en la expresión 7 * 2 + 5 primero se evalúa 7 * 2 y luego 14 + 5.
<table>
<tr>
<th>Operadores</th>
<th>Descripción</th>
</tr>
<tr>
<td>
<code>(), [], {}, ""</code>
</td>
<td>
Tuplas, listas, diccionarios y cadenas
</td>
</tr>
<tr>
<td>
<code>x.attr, x[], x[i:j], f()</code>
</td>
<td>
Atributos, índices, <em>slicing</em> y llamadas a funciones
</td>
</tr>
<tr>
<td>
<code>+x, -x, ~x</code>
</td>
<td>
Negación unaria e inversión/negación binaria
</td>
</tr>
<tr>
<td>
<code>**</code>
</td>
<td>
Potenciación
</td>
</tr>
<tr>
<td>
<code>*, /, %</code>
</td>
<td>
Multiplicación, división y resto
</td>
</tr>
<tr>
<td>
<code>+, -</code>
</td>
<td>
Adición y substración
</td>
</tr>
<tr>
<td>
<code><<, >></code>
</td>
<td>
Desplazamiento binario
</td>
</tr>
<tr>
<td>
<code>&amp;</code>
</td>
<td>
<code>and</code> binario
</td>
</tr>
<tr>
<td>
<code>^</code>
</td>
<td>
xor (<code>or</code> exclusivo) binario
</td>
</tr>
<tr>
<td>
<code>|</code>
</td>
<td>
<code>or</code> binario
</td>
</tr>
<tr>
<td>
<code><, <=, >=, >, ==, !=, is, is not, in, not in</code>
</td>
<td>
Operadores de comparación, pertenencia e identidad
</td>
</tr>
<tr>
<td>
<code>not</code>
</td>
<td>
Negación lógica
</td>
</tr>
<tr>
<td>
<code>and</code>
</td>
<td>
Conjunción lógica
</td>
</tr>
<tr>
<td>
<code>or</code>
</td>
<td>
Disyunción lógica
</td>
</tr>
<tr>
<td>
<code>lambda</code>
</td>
<td>
Expresión lambda
</td>
</tr>
</table>
<p>A continuación la tabla de prioridad para los operadores booleanos únicamente:</p>
<table>
<tr>
<th>Operador</th>
</tr>
<tr>
<td><code>==</code></td>
</tr>
<tr>
<td><code>!=</code></td>
</tr>
<tr>
<td><code>and</code></td>
</tr>
<tr>
<td><code>or</code></td>
</tr>
</table>
## Evaluaciones de cortocircuito
Para agilizar las operaciones lógicas, Python utiliza evaluaciones de cortocircuito. Esto quiere decir que únicamente se evalúan las expresiones que sean necesarias. Por ejemplo, la siguiente expresión es siempre falsa.

>>> False and b
False

Por ende, b nunca es evaluado. Incluso podría no haber sido definido y aun así Python no lanzaría ningún error.

## Valores de retorno
En las operaciones lógicas, el valor de retorno es el último que ha sido evaluado. Por ejemplo:

>>> print (True and "OK" or "KO")
OK

>>> print (False and "OK" or "KO")
KO

En la primera expresión, **True and "OK"** es verdadero. No hay necesidad de evaluar **or "KO"**, por lo que allí termina la operación lógica y el valor de retorno es el último que ha sido evaluado en **True and "OK"**.

En la segunda expresión, **False and "OK"** es falso. Por ende, **or "KO"** tiene que ser evaluado. Así, la última expresión evaluada es **"KO"**y constituye el valor de retorno.

## Prioridad
Considera la siguiente expresión:

>>> True and False or True
True

Ya que **and** tiene prioridad, la primera evaluación es **True and False**, que siempre es falsa. La segunda evaluación se convierte entonces en **False or True**, que es verdadero.

No obstante tal vez ayude añadir paréntesis para hacer explícita la prioridad de evaluación y no cometer equivocaciones (además, mejora la legibilidad):

>>> (True and False) or True
True

[operaciones logicas ](https://recursospython.com/guias-y-manuales/booleanos-operaciones-logicas-y-binarias/)

# Operadores relacionales
Los valores booleanos son además el resultado de expresiones que utilizan operadores relacionales (comparaciones entre valores):
## Operador ==
El operador == evalúa que los valores sean iguales para varios tipos de datos.
>>> 5 == 3
False

>>> 5 == 5
True

>>> "Plone" == 5
False

>>> "Plone" == "Plone"
True

>>> type("Plone") == str
True

## Operador !=
El operador != evalúa si los valores son distintos.

>>> 5 != 3
True

>>> "Plone" != 5
True

>>> "Plone" != False
True

## Operador <
El operador < evalúa si el valor del lado izquierdo es menor que el valor del lado derecho.

>>> 5 < 3
False

## Operador >
El operador > evalúa si el valor del lado izquierdo es mayor que el valor del lado derecho.

>>> 5 > 3
True
## Operador <=
El operador <= evalúa si el valor del lado izquierdo es menor o igual que el valor del lado derecho.

>>> 5 <= 3
False
## Operador >=
El operador >= evalúa si el valor del lado izquierdo es mayor o igual que el valor del lado derecho.

>>> 5 >= 3
True

[operaciones relacionales](https://entrenamiento-python-basico.readthedocs.io/es/latest/leccion3/operadores_relacionales.html)
# Operadores Aritméticos:
Las cuatro operaciones aritméticas básicas son la suma (+), la resta (-), la multiplicación (*) y la división (/).

Al hacer operaciones en las que intervienen números enteros y decimales, el resultado es siempre decimal. En el caso de que el resultado no tenga parte decimal, Python escribe 0 como parte decimal para indicar que el resultado es un número decimal:
>>> 4.5 * 3=
13.5

>>> 4.5 * 2=
9.0

Al sumar, restar o multiplicar números enteros, el resultado es entero.

>>> 1 + 2=
3

>>> 3 - 4=
-1

>>> 5 * 6=
30

Al dividir números enteros, el resultado es siempre decimal, aunque sea un número entero. Cuando Python escribe un número decimal, lo escribe siempre con parte decimal, aunque sea nula.

>>> 9 / 2=
4.5

>>> 9 / 3=
3.0

Dividir por cero genera un error:

>>> 5 / 0

Traceback (most recent call last):

  File "<pyshell#22>", line 1, in <module>

    5 / 0

ZeroDivisionError: division by zero
>>>

Cuando en una fórmula aparecen varias operaciones, Python las efectúa aplicando las reglas usuales de prioridad de las operaciones (primero multiplicaciones y divisiones, después sumas y restas).

>>> 1 + 2 * 3=
7

>>> 10 - 4 * 2=
2

En caso de querer que las operaciones se realicen en otro orden, se deben utilizar paréntesis.

>>> (5 + 8) / (7 - 2)=
2.6

¡Atención!Al realizar operaciones con decimales, los resultados pueden presentar errores de redondeo:

>>> 100 / 3=
33.333333333333336

Este error se debe a que Python almacena los números decimales en binario y pasar de decimal a binario provoca errores de redondeo, como se explica en el apartado Representación de números decimales en binario. Es un error que sufren casi todos los lenguajes de programación. Si necesitamos precisión absoluta, debemos utilizar bibliotecas específicas.

Debido a los errores de redondeo, dos operaciones que debieran dar el mismo resultado pueden dar resultados diferentes:

>>> 4 * 3 / 5=
2.4

>>> 4 / 5 * 3=
2.4000000000000004

Se pueden escribir sumas y restas seguidas, pero no se recomienda hacerlo porque no es una notación habitual:

>>> 3 + - + 4=
-1

>>> 3 - + - + 4=
7

Lo que no se puede hacer es escribir multiplicaciones y divisiones seguidas:

>>> 3 * / 4= 
SyntaxError: invalid syntax
>>>
[Operaciones Aritméticas](http://www.mclibre.org/consultar/python/lecciones/python-operaciones-matematicas.html)