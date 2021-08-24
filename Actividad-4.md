Excel que muestra las gráficas y el procesamiento de ambas computadoras
[https://docs.google.com/spreadsheets/d/1RvDHm52zXeh1WPlaXAr0untVhWmtQpTLA96bXUY_XCM/edit?usp=sharing](https://docs.google.com/spreadsheets/d/1RvDHm52zXeh1WPlaXAr0untVhWmtQpTLA96bXUY_XCM/edit?usp=sharing)

Presentación de computadoras y threads.
[https://docs.google.com/presentation/d/1Tbf673-J2AO7n1oMLxQKy8yDI_jEQz553aelXHBeivU/edit?usp=sharing](https://docs.google.com/presentation/d/1Tbf673-J2AO7n1oMLxQKy8yDI_jEQz553aelXHBeivU/edit?usp=sharing)

Librerías
```Python
#include<stdio.h>
#include "omp.h
```
Variables a utilizar en el programa
```Python
#define NUM_THREADS 10000
static long num_pasos = 100000000;
double paso;
```
Main del programa
```Python
void main()
{
```
Variables que permiten el correcto funcionamiento del sistema.
Incluye variables para realizar la integral definida por el método del trapecio.
```Python
    printf("NUM_THREADS = %i\n",NUM_THREADS);
    int i;
    int nthreads;
    double pi;
    double sum[NUM_THREADS];
    double t1,t2,tiempo;
    double paso=1.0/num_pasos;
    omp_set_num_threads(NUM_THREADS);
    const double startTime = omp_get_wtime();

```
Programa en paralelo que utilizará el OMP. Variables y función que toman en cuenta el número de threads y hacen la integral.
```Python
   {
        int i;
        int id;
        int nthrds;
        double x;       
        id = omp_get_thread_num();
        nthrds = omp_get_num_threads();
        if (id==0){
            nthreads = nthrds;
        }
        for (i = id, sum[id] = 0.0;  i < num_pasos; i = i+nthrds){
            x = (i+0.5)*paso;
            sum[id] += 4.0/(1.0+(x*x));
        }
    }
```
Fin del programa
```Python
}
```