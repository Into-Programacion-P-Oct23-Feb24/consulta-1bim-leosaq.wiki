# Condicionales en Python
Son sentencias condicionales que permiten que un programa ejecute código si se cumplen las condiciones. En lenguaje Python la toma de decisiones se basa en sentencias condicionales. Existen cuatro formas: 
##  if  
Decide si determinadas sentencias deben ejecutarse o no.Se comprueba la condición y el conjunto de código del bloque «If» se ejecuta si es verdadera. De lo contrario, el código del bloque «If» no se ejecuta y se ejecuta la sentencia que sigue.
### Ejemplo
1.  numero = int(input("Escriba un número positivo: "))
2.  if numero > 0:
3.      print("El numero ingresado es positivo")
4.  print(f"Ha escrito el número {numero}")

### Se presenta en pantalla
1. Escriba un número positivo: //5
2. El numero ingresado es positivo
3. Ha escrito el número 5

## if-else
La sentencia «If-else» se utiliza para ejecutar tanto la parte verdadera como la falsa de una condición. 
### Ejemplo
1. edad = int(input("¿Cuántos años tiene? "))

2. if edad < 18:

3.     print("Es usted menor de edad.")

4. else:

5.     print("Es usted mayor de edad.")

6. print("¡Hasta la próxima!")

### Se presenta en pantalla
1. ¿Cuántos años tiene? // 17
2. Es usted menor de edad
3. ¡Hasta la próxima!

## if anidada 
Cuando una sentencia If o If-else está presente dentro de otro bloque de sentencia If o If-Else, se trata de una sentencia IF anidada. Esta situación se produce cuando es necesario filtrar una variable varias veces y comprobar varias condiciones.
### Ejemplo
1. print("Este programa mezcla dos colores.")
2. print("  r. Rojo      a. Azul")
3. primera = input("  Elija un color (r o a): ") //a
4. if primera == "r":
5.     print("  a. Azul      v. Verde")
6.     segunda = input("  Elija otro color (a o v): ") //v
7.     if segunda == "a":
8.         print("La mezcla de Rojo y Azul produce Magenta.")
9.     else:
10.         print("La mezcla Rojo y Verde produce Amarillo.")
11. else:
12.     print("  v. Verde    r. Rojo")
13.     segunda = input("  Elija otro color (v o r): ")
14.     if segunda == "v":
15.         print("La mezcla de Azul y Verde produce Cian.")
16.     else:
17.         print("La mezcla Azul y Rojo produce Magenta.")
18. print("¡Gracias por usar el sistema!")
### Se presenta en Pantalla 
1. Este programa mezcla dos colores.
2. r. Rojo      a. Azul
3. Elija un color (r o a): //a
4.   v. Verde    r. Rojo
5. Elija otro color (v o r): //v
6. La mezcla de Azul y Verde produce Celeste.
7. ¡Gracias por usar el sistema!

## if-**elif**-else
 Solo son útiles para situaciones binarias.En primer lugar, se comprueba la condición de la sentencia If. Si es falsa, se evalúa la sentencia Elif. Si la condición también es falsa, se evalúa la sentencia Else. En Python, la sentencia «Elif» se utiliza para comprobar múltiples condiciones si una condición es falsa. Es similar a la sentencia «If-Else», pero la diferencia es que «Elif» evalúa múltiples condiciones a diferencia de «Else».
### Ejemplo
1. edad = int(input("¿Cuántos años tiene? "))
2. if edad >= 18:
3.     print("Es usted mayor de edad.")
4. elif edad < 0:
5.     print("No se puede tener una edad negativa")
6. else:
7.     print("Es usted menor de edad.")

### Bibliografia:
* https://www.mclibre.org/consultar/python/lecciones/python-if-else.html
* https://datascientest.com/es/python-if-else
# Ciclo while en Python
El bucle while evalúa una condición y luego ejecuta un bloque de código si la condición es verdadera. El bloque de código se ejecuta repetidamente hasta que la condición llega ser o es falsa.se utilizan principalmente cuando el número de iteraciones necesarias no viene determinado de antemano. 
Python evalúa la condición:
* Si el resultado es True se ejecuta el cuerpo del bucle. Una vez ejecutado el cuerpo del bucle, se repite el proceso (se evalúa de nuevo la condición y, si es cierta, se ejecuta de nuevo el cuerpo del bucle) una y otra vez mientras la condición sea cierta.
* Si el resultado es False, el cuerpo del bucle no se ejecuta y continúa la ejecución del resto del programa.
### Por ejemplo, el siguiente programa escribe los números del 1 al 3:
1. i = 1
2. while i <= 3:
3.     print(i)
4.     i += 1
5. print("Programa terminado")
### Presenta en pantalla
1. 1
2. 2
3. 3
4. Programa terminado
### Segundo ejemplo
1. i = 1
2. while i <= 50:
3.     print(i)
4.     i = 3 * i + 1
5. print("Programa terminado")
### Presenta en pantalla
1. 1
2. 4
3. 13
4. 40
5. Programa terminado
### Bibliografia:
* https://www.mclibre.org/consultar/python/lecciones/python-while.html