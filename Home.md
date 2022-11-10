**Módulo 3 Actividad 2.1**

Daniel Ruán - A01731921

Este reporte desarrolla un programa en C que usa OpenMP y realiza el efecto espejo con 20 diferentes imágenes de 2000 pixeles por lado, en la cual se define la repartición de tareas entre los threads.

**Programa en C:**

El uso de Threads ayudó emplear el paralelismo de tareas en un fuerte modelo de hardware acoplado, lo cual permitió la interacción entre tareas en paralelo (simultáneo), en este caso se trató de la rotación y el cambio de color de las imágenes bmp.

La cantidad de threads se fue probando para obtener la mejor nitidez de las imágenes, si se definía un mayor número de threads se empezaba a distorsionar la ilustración, pero con 3 threads, se realizaba correctamente la paralelización. 

Este programa se introdujo en una función tipo void que no recibe parámetros llamada rotated_img para poder usarse en futuros proyectos.

```C
#include <stdio.h>
#include <stdlib.h>
#include <omp.h>
#define quantity 3 //NUM_THREADS

void rotated_img(){
  char frst[16];
  snprintf(frst, 16, "bmp%i.bmp", omp_get_thread_num()+3); //archivo de entrada
  char scnd[16];
  snprintf(scnd, 16, "img_rot%i.bmp", omp_get_thread_num()+3); //archivo de salida

  long ancho, alto;
  unsigned char r, g, b;
  unsigned char* ptr;

  FILE *fptr_h; fptr_h=fopen(frst,"rb");
  FILE *fptr_w; fptr_w=fopen(scnd,"wb");

  unsigned char xx[54];
  int cuenta = 0;
  for(int i=0; i<54; i++) {
    xx[i] = fgetc(fptr_h);
    fputc(xx[i], fptr_w);   //se crea nueva imagen (headers)
  }

  ancho = (long)xx[20]*65536+(long)xx[19]*256+(long)xx[18];
  alto = (long)xx[24]*65536+(long)xx[23]*256+(long)xx[22];

  ptr = (unsigned char*)malloc(alto*ancho*3* sizeof(unsigned char));

  while(!feof(fptr_h)){
    b = fgetc(fptr_h);
    g = fgetc(fptr_h);
    r = fgetc(fptr_h);

    unsigned char pixel = 0.21*r+0.72*g+0.07*b;

    ptr[cuenta] = pixel; //b
    ptr[cuenta+1] = pixel; //g
    ptr[cuenta+2] = pixel; //r

    cuenta +=3;

  }

  for(int i=0; i<alto-1; i++){
    for(int j=(ancho*3); j>2; j-=3){ //pixeles
      fputc(ptr[(ancho*i*3)+j+1+162], fptr_w);
      fputc(ptr[(ancho*i*3)+j+2+162], fptr_w);
      fputc(ptr[(ancho*i*3)+j+3+162], fptr_w);
    }
  }


  fclose(fptr_h);
  fclose(fptr_w);

}

int main(){
  #pragma omp parallel
  omp_set_num_threads(quantity);
    rotated_img(); //se llama la función
}
```

**Ejemplos de resultados de la ejecución del programa:**

![example](https://user-images.githubusercontent.com/93226207/200990200-de445aa4-8afb-4a6b-8a1b-bccdd3d02233.png)

![image](https://user-images.githubusercontent.com/93226207/200996754-6391f03b-e683-4aa0-b0ce-f5d686034ef9.png)![image](https://user-images.githubusercontent.com/93226207/200997129-a05896d6-cfe5-4a0e-85e9-dd2f9f841b9b.png)


La entrada y la salida de las demás imágenes (input = bmp#.bmp, output = img_rot#.bmp), se adjuntan individualmente junto con el código fuente en la sección <>Code de este repositorio.

Esta actividad me ayudó a terminar de comprender como está conformada una imagen a lo largo y ancho de sus componentes, los colores que lleva y como se puede manipular a nivel de tareas en C para obtener diferentes resultados usando paralelización.