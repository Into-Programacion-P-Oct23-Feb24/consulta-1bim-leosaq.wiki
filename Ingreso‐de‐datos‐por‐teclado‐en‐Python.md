# Entrada o lectura de datos en Python
Leer datos por teclado en Python se hace usando la función input(). Esta función generará una interrupción en el programa, esperando por una entrada. Dicha entrada, se entiende completada una vez el usuario presiona "enter" para confirmar los datos ingresados.
## Ejemplo de lectura de datos en Python, usando print()
Esta forma para ingresar datos es mas conveniente ya que el usuario puede reconocer lo que debe ingresar

nombre = input("Por favor ingrese su nombre: ")
// Se asigna la variable y se muestra el mensaje en pantalla

print("Bienvenido al sistema , {nombre}")
// Se presenta el mensaje final en pantalla

## Lectura números en Python, usando input(), int() y float()
La función input() siempre que lee algún dato, lo retorna como un string, incluso aunque sea un número válido, es por ello que se debe convertirlo a número (float, o int) según lo que se requiera en el programa.Un ejemplo sería:

numero1 = input("Por favor ingrese el primer valor: ")
numero2 = input("Por favor ingrese el segundo valor: ")
//Ambos numeros ingresados son String 

numero1 = int(numero1)
//numero1 **será entero, por ende se usa int()**

numero2 = float(numero2)
//numero2 **será un real o decimal, por ende se usa float()**

print(numero1, "+", numero2, "=", numero1 + numero2)
//Se muestra el resultado de la suma

## Una forma mejor simplificada de expresar el int - float
### Ejemplo con int
edad = int(input("Ingrese su edad: "))

print(f"Su edad son {edad} años")
### Ejemplo con float
peso = float(input("Ingrese su peso en kg: "))

print(f"Su peso es {peso} kg")

Bibliografía:
https://www.programarya.com/Cursos/Python/entrada-y-lectura-de-datos#:~:text=Leer%20datos%20por%20teclado%20en,para%20confirmar%20los%20datos%20ingresados.

https://www.mclibre.org/consultar/python/lecciones/python-entrada-teclado.html