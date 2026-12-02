Algoritmo Ejercicio1

Definir v Como Entero;
Definir i, num, pos Como Entero;
Definir enc Como Logico;

Dimension v[10];
enc = Falso;
pos = 0;

Para i = 1 Hasta 10 Hacer
Escribir "Ingrese un numero:";
Leer v[i];
FinPara

Escribir "Ingrese numero a buscar:";
Leer num;

Para i = 1 Hasta 10 Hacer
Si v[i] = num Y enc = Falso Entonces
pos = i;
enc = Verdadero;
FinSi
FinPara

Si enc = Verdadero Entonces
Escribir "Numero encontrado en posicion:", pos;
Sino
Escribir "El numero no existe";
FinSi

FinAlgoritmo


Algoritmo Ejercicio2

Definir t, suma, prom Como Real;
Definir i Como Entero;
Definir dias Como Caracter;

Dimension t[7];
Dimension dias[7];

dias[1] = "Lunes";
dias[2] = "Martes";
dias[3] = "Miercoles";
dias[4] = "Jueves";
dias[5] = "Viernes";
dias[6] = "Sabado";
dias[7] = "Domingo";

suma = 0;

Para i = 1 Hasta 7 Hacer
Escribir "Ingrese temperatura del ", dias[i];
Leer t[i];
suma = suma + t[i];
FinPara

prom = suma / 7;

Escribir "Promedio semanal:", prom;

Para i = 1 Hasta 7 Hacer
Escribir dias[i], ":", t[i];

Si t[i] > prom Entonces
Escribir "Supero el promedio";
Sino
Escribir "No supero el promedio";
FinSi

FinPara

FinAlgoritmo



Algoritmo Ejercicio3

Definir a, b Como Entero;
Definir i Como Entero;

Dimension a[8];
Dimension b[8];

Para i = 1 Hasta 8 Hacer
Escribir "Ingrese un numero:";
Leer a[i];
FinPara

Para i = 1 Hasta 8 Hacer
b[9-i] = a[i];
FinPara

Escribir "Vector A:";

Para i = 1 Hasta 8 Hacer
Escribir a[i];
FinPara

Escribir "Vector B invertido:";

Para i = 1 Hasta 8 Hacer
Escribir b[i];
FinPara

FinAlgoritmo




Algoritmo Ejercicio4

Definir v, p, imp Como Entero;
Definir i, cp, ci Como Entero;

Dimension v[10];
Dimension p[10];
Dimension imp[10];

cp = 0;
ci = 0;

Para i = 1 Hasta 10 Hacer
Escribir "Ingrese un numero positivo:";
Leer v[i];

Si v[i] MOD 2 = 0 Entonces
cp = cp + 1;
p[cp] = v[i];
Sino
ci = ci + 1;
imp[ci] = v[i];
FinSi

FinPara

Escribir "Numeros pares:";

Para i = 1 Hasta cp Hacer
Escribir p[i];
FinPara

Escribir "Cantidad de pares:", cp;

Escribir "Numeros impares:";

Para i = 1 Hasta ci Hacer
Escribir imp[i];
FinPara

Escribir "Cantidad de impares:", ci;

FinAlgoritmo



Algoritmo Ejercicio5

Definir n Como Caracter;
Definir g, max, min Como Real;
Definir i Como Entero;
Definir nomax, nomin Como Caracter;

Dimension n[5];
Dimension g[5];

Para i = 1 Hasta 5 Hacer
Escribir "Ingrese nombre del alumno:";
Leer n[i];

Escribir "Ingrese promedio:";
Leer g[i];
FinPara

max = g[1];
min = g[1];
nomax = n[1];
nomin = n[1];

Para i = 2 Hasta 5 Hacer

Si g[i] > max Entonces
max = g[i];
nomax = n[i];
FinSi

Si g[i] < min Entonces
min = g[i];
nomin = n[i];
FinSi

FinPara

Escribir "Nota mas alta:", max;
Escribir "Alumno:", nomax;
Escribir "Nota mas baja:", min;
Escribir "Alumno:", nomin;

FinAlgoritmo



Algoritmo Ejercicio6

Definir m, suma, total Como Entero;
Definir i, j Como Entero;

Dimension m[3,3];

total = 0;

Para i = 1 Hasta 3 Hacer
Para j = 1 Hasta 3 Hacer
Escribir "Ingrese un numero:";
Leer m[i,j];
FinPara
FinPara

Para i = 1 Hasta 3 Hacer
suma = 0;

Para j = 1 Hasta 3 Hacer
suma = suma + m[i,j];
FinPara

Escribir "Suma de fila ", i, ":", suma;
total = total + suma;
FinPara

Para j = 1 Hasta 3 Hacer
suma = 0;

Para i = 1 Hasta 3 Hacer
suma = suma + m[i,j];
FinPara

Escribir "Suma de columna ", j, ":", suma;
FinPara

Escribir "Suma total:", total;

FinAlgoritmo



Algoritmo Ejercicio7

Definir m, suma Como Entero;
Definir i, j, cont Como Entero;

Dimension m[4,4];

suma = 0;
cont = 0;

Para i = 1 Hasta 4 Hacer
Para j = 1 Hasta 4 Hacer
Escribir "Ingrese un numero:";
Leer m[i,j];
FinPara
FinPara

Para i = 1 Hasta 4 Hacer
Para j = 1 Hasta 4 Hacer

Si i = j Entonces
suma = suma + m[i,j];
Sino
Si m[i,j] > 0 Entonces
cont = cont + 1;
FinSi
FinSi

FinPara
FinPara

Escribir "Suma de diagonal principal:", suma;
Escribir "Numeros positivos fuera de la diagonal:", cont;

FinAlgoritmo



Algoritmo Ejercicio8

Definir v, suma, max Como Real;
Definir i, j, mes Como Entero;

Dimension v[4,3];

Para i = 1 Hasta 4 Hacer
Para j = 1 Hasta 3 Hacer
Escribir "Ingrese venta de sucursal ", i, " mes ", j;
Leer v[i,j];
FinPara
FinPara

Para i = 1 Hasta 4 Hacer
suma = 0;

Para j = 1 Hasta 3 Hacer
suma = suma + v[i,j];
FinPara

Escribir "Total sucursal ", i, ":", suma;
FinPara

max = 0;
mes = 1;

Para j = 1 Hasta 3 Hacer
suma = 0;

Para i = 1 Hasta 4 Hacer
suma = suma + v[i,j];
FinPara

Escribir "Total del mes ", j, ":", suma;

Si j = 1 O suma > max Entonces
max = suma;
mes = j;
FinSi

FinPara

Escribir "Mes con mayores ventas:", mes;
Escribir "Total vendido:", max;

FinAlgoritmo



Algoritmo Ejercicio9

Definir m, t Como Entero;
Definir i, j Como Entero;

Dimension m[3,2];
Dimension t[2,3];

Para i = 1 Hasta 3 Hacer
Para j = 1 Hasta 2 Hacer
Escribir "Ingrese un numero:";
Leer m[i,j];
FinPara
FinPara

Para i = 1 Hasta 3 Hacer
Para j = 1 Hasta 2 Hacer
t[j,i] = m[i,j];
FinPara
FinPara

Escribir "Matriz original:";

Para i = 1 Hasta 3 Hacer
Para j = 1 Hasta 2 Hacer
Escribir Sin Saltar m[i,j], " ";
FinPara
Escribir "";
FinPara

Escribir "Matriz transpuesta:";

Para i = 1 Hasta 2 Hacer
Para j = 1 Hasta 3 Hacer
Escribir Sin Saltar t[i,j], " ";
FinPara
Escribir "";
FinPara

FinAlgoritmo



Algoritmo Ejercicio10

Definir a, prom Como Real;
Definir i, j Como Entero;

Dimension a[5,3];
Dimension prom[5];

Para i = 1 Hasta 5 Hacer
Escribir "Alumno ", i;

Para j = 1 Hasta 3 Hacer
Escribir "Ingrese nota del trimestre ", j;
Leer a[i,j];
FinPara

FinPara

Para i = 1 Hasta 5 Hacer
prom[i] = 0;

Para j = 1 Hasta 3 Hacer
prom[i] = prom[i] + a[i,j];
FinPara

prom[i] = prom[i] / 3;
FinPara

Escribir "TABLA DE CALIFICACIONES";

Para i = 1 Hasta 5 Hacer

Escribir "Alumno ", i;
Escribir "Primer trimestre:", a[i,1];
Escribir "Segundo trimestre:", a[i,2];
Escribir "Tercer trimestre:", a[i,3];
Escribir "Promedio final:", prom[i];

Si prom[i] >= 6 Entonces
Escribir "Aprobado";
Sino
Escribir "Desaprobado";
FinSi

FinPara

FinAlgoritmo
