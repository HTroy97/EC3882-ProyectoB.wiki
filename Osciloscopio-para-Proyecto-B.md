Para poder comprobar que el filtro implementado funciona correctamente se adaptó el código hecho para el primer proyecto de manera que sea capaz de decodificar el nuevo entramado y trabajar sólo para tres canales. El código para el nuevo [osciloscopio](https://github.com/HTroy97/EC3882-ProyectoB/blob/master/Osciloscopio_proyecto_b.pde) se encuentra comentado y es auto-explanatorio.
Diferencias respecto al proyecto A:
* 3 canales en lugar de 4, uno analógico y dos digitales.
* Se adapta el desentramado, ya que dependiendo del primer byte recibido se puede tratar del caso con filtro o el caso sin filtro.
* La función que escala los valores obtenidos trabaja ahora para el ADC a 8 bits (nivel máximo de 256) en lugar de 12 bits (4096 niveles).