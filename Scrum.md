# Scrum

Es un sistema de desarrollo que se basa en el uso de _sprints_, que son preiodos de trabajo de no más de un més de duración.  A lo largo de la vida del proyecto y de cada uno de los ciclos que se van superando se hacen frecuentes revisones.

# Valores

* Compromiso: Dedicación al proyecto.
* Foco: Centrarse en cumplir los objetivos del Sprint, y por extensión los del product backlog del Sprint.
* Franqueza o actitud abierta: Ser transparente y estar dispuesto a aprender.
* Respeto:
   * El conocimento, las habilidades y la experiencia profesional de todas las personas involucradas en el proyecto de una forma u otra.
   * A los dueños del proyecto no gastando el dinero en cosas superfluas.
   * A los usuarios.
   * A la comunidad.
* Coraje para asumir errores y afrontar problemas.

# Roles

Todas las personas que intervienen o tienen relación directa o indirecta con el proyecto pueden dividirse en dos grupos:
* Comprometidos: Realiza algún trabajo en el proyecto.
* Implicados: Están interesados en el proyecto.

# Eventos

* Reunión de planificación: Determina que elementos se entregarán y cómo se logrará el trabajo.
* Daily: Breve reunión en la que cada miembro expone progreso desde la última stand-up, planificación del trabajo e impedimentos que dificulten el progreso.
* Revisión del Sprint: Se valora el trabajo completado durante el Sprint y en función de eso el propietario del producto acepta o rechaza el trabajo.
* Retrospectiva: Reunión final del equipo en el Sprint. Se determina que salio bien y mal y que se puede hacer para mejorar en el próximo Sprint.

# Artefactos

* Backlog del producto: Describe todos los requisitos para un sistema, proyecto o producto. Es considerado el documento más importante.
* Backlog de Sprint: Lista de elementos del backlog de producto que se deben completar en un Sprint. Refleja el trabajo que el equipo tiene previsto realizar durante el Sprint.
* Incremento potencial de envío: Suma de todos los elementos de la cartera de productos que se han completado.
* Gráfico burndown: Representación gráfica de la cantidad de trabajo restante estimado. Muestra la cantidad de trabajo restante en el eje vertical con el tiempo a lo largo del eje horizontal.

# Backlog

* División por pasos de flujo de trabajo: Para historias con algún tipo de flujo de trabajo.
* División por reglas de negocio: Para historias que conlleven reglas de negocio. Frecuente en los casos de test.
* División por happy/unhappy flow: describe un flujo en que todo va bien o hay desviaciones, excepciones o problemas.
* División por opciones/plataformas de entrada: Útil para casos de productos que han de rodar en diferentes plataformas.
* División por tipos de datos o parámetros: Divide una historia en función de sus parámetros de entrada o salida.

# Reuniones

* 1ª ceremonia: Sprint planing: Reunión que se realiza al comienzo de cada Sprint. Participa todo el equipo y tiene el objetivo de determinar cuales son los elementos en los que se va a trabajar durante el Sprint.
* 2ª ceremonia: reunión diaria de 15 minutos en la que cada miembro del equipo responde a tres preguntas:
    * ¿Qué hice ayer para contribuir al Sprint Goal?
    * ¿Qué voy a hacer hoy para contribuir al Sprint Goal?
    * ¿Tengo algún impedimento que me impida entregar?
* 3ª ceremonia: Sprint review: reunión realizada al final del Sprint. Participan el product owner y el equipo de desarrollo que presentan a los stakeholders el incremento terminado y se actualiza el product backlog.
* 4ª ceremonia: Sprint retrospective: Se realiza después del Sprint review. Su objetivo es hacer una reflexión sobre le último Sprint e identificar posibles mejoras para el siguiente.
* 5ª ceremonia: Sprint grooming o Refinement: Participa todo el equipo Scrum. El objetivo de esta reunión es la optimización del Backlog, y para ello se revisa la definición de cada elemento Backlog y su priorización.

# Medición y seguimiento

Reunión diaria de 15 minutos en las que cada miembro expone las tareas en las que esta trabajando, si ha encontrado algún impedimento y actualiza la pila del sprint.

* Entradas
    * Pila del sprint
    * Gráfico de avance
    * Tareas realizadas por cada componente del equipo
* Resultados
    * Pila del sprint
    * Gráfico de avance
    * Identificación de necesidades e impedimentos
* Formato de la reunión: Reunión en la que esta presente todo el equipo. Se emplea un formato de pila de tareas en una pizarra junto con el gráfico de avance del sprint. Cada miembro del equipo expone:
    * Tarea en la que trabajó ayer
    * Tareas en las que trabajará hoy
    * Necesidades especiales o impedimentos previstos.
    * El miembro adicionalmente actualiza en el sprint backlog el tiempo de trabajo pendiente en las tareas que se le han asignado.

## ¿Por qué medir? 

La información es la materia prima de la toma de decisiones, puede ser objetivamente cuantificada proporcionando criterios objetivos de gestión y seguimiento. Scrum Management considera tres fondos de escala con los que se puede medir el trabajo: 

* Desarrollo y gestión de la solución técnica 
* Gestión del proyecto 
* Gestión de la organización 

Medir es útil pero también es costoso, añade burocracia y el objetivo es trabajar con la mejor relación valor/simplicidad. Medir no es un fin en sí mismo, sino que debe aportar valor tanto al equipo de desarrollo como al cliente, por lo que los parámetros que debemos medir es porque se va a utilizar esa funcionalidad, cuál es el valor que aporta, cuál es podemos omitir, y qué decisiones se pueden tomar sin esa información. 

## Herramientas de medición 

Para medir el desarrollo del proyecto se utilizan diferentes herraminetas. Una de ellas es el gráfico de producto o burn-up. Este gráfico muestra el plan general de desarrollo del producto y la traza de su evolución en un solo vistazo. se compone de: 

* Estimación del esfuerzo prevista en la pila del producto 
* Velocidad del equipo 

Otra herramienta muy utilizada es el gráfico de avance o Burn-Down. Este gráfico sirve para monitorizar el avance del sprint. Éste gráfico es actualizado por el equipo durante las reuniones de seguimiento del sprint, para comprobar el ritmo de avance del proyecto y detectar desde el primer momento si se continúa con el avance previsto o se puede ver comprometida la fecha de entrega final. 

* Medición del esfuerzo que falta por realizar 
* Seguimiento diario del avance realizado 
* Estimación de la velocidad del equipo 
* Estimación de fecha final esperada con el avance que se va a teniendo 

El avance ideal de un sprint se representaría por la diagonal que reduce el esfuerzo pendiente de forma continua y gradual hasta terminar el trabajo el último día del sprint.En la realidad está recta puede variar y acaba convirtiéndose en una curva, pero lo importante es que el trabajo termine el último día del sprint. Si no finaliza ese día según los cálculos, quiere decir que tendremos un retardo en la entrega del Sprint, por lo tanto será un gráfico sobreestimado. Si por el contrario termina muy pronto, será un gráfico subestimado. 

![Graficos Burn-Down y Burn-Up](https://github.com/TheGrandSinnovia/GESPRO_teoria_19/blob/master/docs/imagenes/Burn-down%20y%20Burn-up.png)

# Velocidad

La velocidad se define como la cantidad de trabajo realizada en una unidad de tiempo: 

Velocidad = Trabajo/Tiempo 

A la hora de hablar de tiempo tenemos que diferenciar entre el tiempo real y el tiempo ideal. 
* El tiempo real es el tiempo efectivo de trabajo. Es el equivalente a la jornada laboral 
* El tiempo ideal es el tiempo de trabajo necesario para realizar el sprint en condiciones ideales. Esto quiere decir sin ninguna interrupción, pausa, distracción o atención a otra tarea que no sea la del sprint. 

# Trabajo

En lo referente al trabajo, tenemos dos tipos de trabajo: 

* Trabajo ya realizado: 
    * Contabilizado mediante las líneas del código escritas o las horas trabajadas (reales o teóricas) 
* Trabajo pendiente de realizar: 
    * Estimación del esfuerzo y la duración prevista para completar el trabajo (tareas, historias de usuario o epics) 
    * Se utiliza para determinar el avance del proyecto, y de cada sprint. 

Es importante destacar que la gestión ágil no determina el avance del proyecto por el trabajo ya realizado, sino por el trabajo pendiente de realizar. Para realizar una estimación del trabajo que hay que realizar, hay que tener en cuenta que no es posible estimar con precisión ni el trabajo ni el tiempo que va a llevar el desarrollo de un requisito. Esta estimación se basa en la experiencia del profesional que realice la estimación en base a los que a conllevado en otro proyectos ya realizados con anterioridad. 

La complejidad de las técnicas de estimación crece exponencialmente a medida que se intenta incrementar la fiabilidad y la precisión de los resultados o aumenta el tamaño de la tarea estimada (cuanto más compleja sea una tarea, más compleja será realizar su estimación). Debido a estos motivos, la estrategia ágil no profundiza en estimaciones precisas, emplea la técnica del "juicio de expertos" y descompone las tareas de los Sprints en subtareas más pequeñas, si las estimaciones superan los rangos de las 16-20 horas de trabajo. 

# Estimación de trabajo

Para la estimación del trabajo se utilizan las siguientes dos técnicas:
* Cálculo del pívot
* Estimación de tareas


# Estimación del trabajo

Es importante destacar que la gestión ágil no determina el avance del proyecto por el trabajo ya realizado, sino por el trabajo pendiente de realizar. Para realizar una estimación del trabajo que hay que realizar, hay que tener en cuenta que no es posible estimar con precisión ni el trabajo ni el tiempo que va a llevar el desarrollo de un requisito. Esta estimación se basa en la experiencia del profesional que realice la estimación en base a los que a conllevado en otro proyectos ya realizados con anterioridad. 

* A menudo, realizar estimaciones precisas de la duración y la cantidad de trabajo que supone un determniado requisito es muy complejo.
* Cuanto **más grande** es la tarea a analizar y **más precisa** quiere hacerse la estimación, _**más difícil**_ es hacer una estimación correcta.
* Por ello, la metodología ágil no se centra en hacer estimaciones perfectas basadas en análisis costosos.
* Se confía en el **jucio y la estimación común del equipo de expertos** que van a desarrollar esa fase del proyecto.

## Proceso de estimación del trabajo

Se puede subdividir en las siguientes fases fundamentales:
1. El cliente lee la "Story"
2. El equipo estima la duración de esta.
3. Todos los miembros del equipo debaten si la duración estimada es la correcta.
4. Se vuelve a elaborar la estimación basada en el feedback que se ha obtenido del equipo.

## Planning Poker

Con el motivo de facilitar la estimación James Grening elaboró un juego de cartas. Esta baraja cuenta de 8 cartas (incialmente, aunque hay variantes). Una tarea es asignada una carta que actuará como pivote. A partir de este pivote se calculará cuántos múltiplos durarán el resto de tareas en comparación con la tarea pivote. Se dispone de una carta con el símbolo de infinito, lo que normamlemente quiere decir que una determinada tarea ha de decomponerse en subtareas. Cada participante propone su estimación de duración para una determinada tarea. Si las duraciones son muy dispares, cada miembro debate el motivo de su elección y se vuelve a estimar. Cabe mencionar que se dispone de una variante que emplea números de la sucesión de **Fibonacci**.

![planing-poker](https://github.com/TheGrandSinnovia/GESPRO_teoria_19/blob/master/docs/imagenes/planning-poker-cards.png)