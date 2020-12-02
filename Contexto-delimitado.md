## ¿Qué es el Contexto delimitado?

El contexto limitado es uno de los conceptos más importantes de DDD,podemos decir que es un límite conceptual donde un modelo de dominio es aplicable.
A medida que intenta modelar un dominio grande, tendrá grandes dificultades, ya que diferentes grupos de personas utilizarán términos y frases sutilmente diferentes. Eso significa que cualquier uso de ese vocabulario fuera de ese límite probablemente significará algo diferente.

Podemos decir entonces que un contexto limitado es principalmente una delimitación linguística, como[Vaughn Vernon]habla en su libro.
Es importante entender que cada contexto limitado tendrá su propio lenguaje ubicuo.

![](https://thedomaindrivendesign.io/wp-content/uploads/2019/03/BoundedContext.png)

A medida que su modelo evoluciona, sentirá la necesidad de crear una relación entre los contextos enlazados,para ello usaremos los mapas de contexto.