[HipHop for PHP](http://github.com/facebook/hiphop-php/) transforma un código PHP a código C++ muy optimizado. Esta aplicación fue desarrollada por Facebook y fue publicada como Open Source (código abierto) a principios de 2010. 

HipHop transforma un código PHP a código C++ muy optimizado y entonces lo compila como g++ para construir archivos binarios. Primero almacene código php simple, entonces HipHop ejecuta tu código fuente de una forma semánticamente equivalente y sacrifica aquellas funciones raramente usadas - como _eval()_ - a cambio de un rendimiento mejorado.

Facebook considera un ahorro del 50% en el uso de CPU cuando sirve cantidades similares de tráfico Web en comparación a Apache y PHP. La API de Facebook puede servir el doble de tráfico utilizando un 30% menos de CPU. 