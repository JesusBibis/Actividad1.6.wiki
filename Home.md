Actividad 1.6

Introducción
Desarrollar 2 programas que resuelvan las siguientes ecuaciones diferenciales de forma numérica usando el método de Runge-Kutta de orden 4:

y′=te3t−2y

y′=1+(t−y)2

y′=1+y/t

y′=cos(2ty)+sen(3ty)

en el intervalo [0,π] (con 50, mil puntos en el intervalo de evaluación). Para todas las ecuaciones la condición inicial es y(0)=π/4. Se debe de entregar un archivo por cada una de las soluciones determinadas en el programa.

Uno de los programas a desarrollar deberá hacerlo de forma secuencial y el otro en forma paralela usando task level parallelism (TLP). Realizar la documentación en Github y mostrar los tiempos de ejecución de cada uno de los programas. 

Desarrollo

Secuencial
Para este proceso se manejo realizar los calculo mediante un análisis secuencial, con esto refiriéndonos a llevar un solo camino para resolver todo el proceso. Esto genero que se llegara aun resultado satisfactorio pero a su vez dándonos un tiempo final de "0.415000" segundos. Esto es un resultado correcto pero al momento de cambiar la forma de ejecutar se mostraron los efectos de manera inmediata

Paralelo
Al utilizar este método se busca que los proceso se realicen al mismo tiempo ocasionando que tengamos múltiples operaciones ocurriendo al mismo tiempo con la finalidad de obtener un resultado ideal a menos tiempo. Al realizar el programa se obtuvo un tiempo final de "0.178000" segundos. Comparándolo con el anterior se nota una gran diferencia y podemos ver como es que esta arquitectura nos da mejores resultados.

Conclusión 

Puedo afirmar que se a comprobado la efectividad de realizar múltiples procesos en paralelo y porque es importante implementar esta funcionalidad si queremos mejorar nuestro tiempos de desempeño
