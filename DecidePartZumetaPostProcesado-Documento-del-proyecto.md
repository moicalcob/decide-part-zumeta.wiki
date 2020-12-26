# Resumen ejecutivo
Nuestro módulo es el de postprocesado, forma parte del proyecto Decide Zumeta. La función del postprocesado es asignar los escaños pertenecientes a cada partido dependiendo del número de votos. Para esta asignación se han diseñado dos algoritmos, uno basado en la Ley D´hont y otro en la Ley Simple. Además, se ha añadido la opción de paridad, con el fin de que la asignación esté equilibrada entre hombres y mujeres.
 
El algoritmo basado en la Ley D´hont divide a través de distintos divisores los totales de los votos obtenidos por los distintos partidos, produciéndose secuencias de cocientes decrecientes para cada partido y asignándose los escaños a los promedios más altos.

El algoritmo basado en la Ley Simple divide entre un mismo divisor los votos de los diferentes partidos, haciendo un reparto proporcional. No es posible conseguir la proporcionalidad exacta, ya que no es viable asignar un número decimal de escaños. Este problema lo hemos solucionado asignando el resto de escaños a la mayor parte decimal restante de forma decreciente.

En resumen, al módulo de postprocesado le llegan dos datos: el número de votos por partido y el número total de escaños para la asignación, junto con el algoritmo a utilizar, nombrados anteriormente. 
