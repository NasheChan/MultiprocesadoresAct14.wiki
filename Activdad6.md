Librerías y definición de PI
```Python
#include <stdio.h>
#include <math.h>
#include "omp.h"
#define PI 3.14159265358979323846
```

Pointer para los archivos y la declaraciones de las funciones del método del Euler
```Python
FILE *pointer5;FILE *pointer6;FILE *pointer7;FILE *pointer8;

void F1();
void F2();
void F3();
void F4();
```
Main que manda a llamar las funciones previamente descritas

```Python
void main()
{
    const double startTime = omp_get_wtime();
    (void)F1();
    (void)F2();
    (void)F3();
    (void)F4();
    const double endTime = omp_get_wtime();
}
```

Las funciones que por medio de los métodos numéricos van calculando las ecuaciones diferenciales

```Python
void F1(){
    long N = 50000;
    pointer5=fopen("RungeInt1Sec.txt","w");
    fprintf(pointer5, "Datos que encuentra el metodo de Euler(variable ind.\t variable dep.\t numero de thread)\n");
    double h,t,w;
    double k1= 0.0, k2= 0.0, k3=0.0, k4=0.0;
    double w0=PI/4, t0=0,a=0.0,b=PI;
    double ab=0.0;
    int i;
    w=w0;
    fprintf(pointer5, "%f\t %f\n", a, w);
    for(i=0;i<N;i++){
        h=(b-a)/N;
        t=a+(h*i);
        ab=t*t;
        k1=h*(t*exp(3*t)-(2*w));
        k2=h*(((t+(0.5*h))*exp(3*((t+(0.5*h))))-(2*(w+(0.5*k1)))));  
        k3=h*(((t+(0.5*h))*exp(3*((t+(0.5*h))))-(2*(w+(0.5*k2)))));  
        k4=h*(((t+h)*exp(3*((t+h)))-(2*(w+k3))));
        w=w+((0.1666666667)*(k1+(2*k2)+(2*k3)+k4));
        }

   fclose(pointer5);
}

void F2(){
    long N = 50000;
    pointer6=fopen("RungeInt2Sec.txt","w");
    fprintf(pointer6, "Datos que encuentra el metodo de Euler(variable ind.\t variable dep.\t numero de thread)\n");
    double h,t,w;
    double k1= 0.0, k2= 0.0, k3=0.0, k4=0.0;
    double w0=PI/4, t0=0,a=0.0,b=PI;
    double ab=0.0;
    int i;
    w=w0;
    fprintf(pointer6, "%f\t %f\n", a, w);
    for(i=0;i<N;i++){
        h=(b-a)/N;
        t=a+(h*i);
        ab=t*t;
        k1=h*(pow((t-w),2)+1.0);
        k2=h*(pow(((t+(0.5*h))-(w+(0.5*k1))),2)+1.0); 
        k3=h*(pow(((t+(0.5*h))-(w+(0.5*k2))),2)+1.0); 
        k4=h*(pow(((t+h)-(w+k3)),2)+1.0);
        w=w+((0.1666666667)*(k1+(2*k2)+(2*k3)+k4));
        }

   fclose(pointer6);
}

void F3(){
    long N = 50000;
    pointer7=fopen("RungeInt3Sec.txt","w");
    fprintf(pointer7, "Datos que encuentra el metodo de Euler(variable ind.\t variable dep.\t numero de thread)\n");
    double h,t,w;
    double k1= 0.0, k2= 0.0, k3=0.0, k4=0.0;
    double w0=PI/4, t0=0,a=0.0,b=PI;
    double ab=0.0;
    int i;
    w=w0;
    fprintf(pointer7, "%f\t %f\n", a, w);
    for(i=0;i<N;i++){
        h=(b-a)/N;
        t=a+(h*i);
        ab=t*t;
        k1=h*(1.0 + (w/t));
        k2=h*(1.0 + ((w+(0.5*k1))/(t+(0.5*h)))); 
        k3=h*(1.0 + ((w+(0.5*k2))/(t+(0.5*h))));
        k4=h*h*(1.0 + ((w+k3)/(t+h)));
        w=w+((0.1666666667)*(k1+(2*k2)+(2*k3)+k4));
        }

   fclose(pointer7);
}

void F4(){
    long N = 50000;
    pointer8=fopen("RungeInt4Sec.txt","w");
    fprintf(pointer8, "Datos que encuentra el metodo de Euler(variable ind.\t variable dep.\t numero de thread)\n");
    double h,t,w;
    double k1= 0.0, k2= 0.0, k3=0.0, k4=0.0;
    double w0=PI/4, t0=0,a=0.0,b=PI;
    double ab=0.0;
    int i;
    w=w0;
    fprintf(pointer8, "%f\t %f\n", a, w);
    for(i=0;i<N;i++){
        h=(b-a)/N;
        t=a+(h*i);
        ab=t*t;
        k1=h*(cos(2*t*w)+sin(3*t*w));
        k2=h*(cos(2*(t+(0.5*h))*(w+(0.5*k1)))+sin(3*(t+(0.5*h))*(w+(0.5*k1)))); 
        k3=h*(cos(2*(t+(0.5*h))*(w+(0.5*k2)))+sin(3*(t+(0.5*h))*(w+(0.5*k2))));
        k4=h*(cos(2*(t+h)*(w+k3))+sin(3*(t+h)*(w+k3))); 
        w=w+((0.1666666667)*(k1+(2*k2)+(2*k3)+k4));
        }

   fclose(pointer8);
}
```