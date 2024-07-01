Guía de pasos para la gestión de una ECOE.


## Paso 1. Logarse.

Si no se está logado, indicar usuario y contraseña y logarse:

![](images/login.png)

## Paso 2. Acceder a mi listado de ECOES.

Seleccionar la opción 'ECOES' del menú de la aplicación. Esto te mostrará el listado de tus ECOES (al logarse le llevará automáticamente):

![](images/listado_ecoes.png)

## Paso 3. Crear mi primera ECOE.

Clicamos en el botón de añadir 'Nueva ECOE':

![](images/add_ecoe.png)

Se nos mostrará un formulario lateral donde podremos introducir el nombre identificativo que queramos poner a nuestra ECOE:

![](images/name_ecoe.png)

Una vez hecho esto, clicamos en 'Aceptar' para crear y guardar nuestra ECOE.


## Paso 4. Acceder al menú de la ECOE creada.

Desde el listado de ECOES, clicar en el botón de 'Menú' de la ECOE a acceder:

![](images/submenu_ecoe_btn.png)

## Paso 5. Configurar los elementos de la ECOE.

Nos mostrará la página de información de la ECOE en la opción 'Configuración' del submenú de ECOE. Como se pude ver, inicialmente no existe ningún elemento configurado:

![](images/info_ecoe.png)

En este punto, deberemos ir configurando paso a pasa cada uno de los elementos de la ECOE.

Recordemos, **¡IMPORTANTE!**:

  El exámen ECOE está constituido por estaciones que forman un circuito, en cada estación el alumno se enfrenta un escenario que evalúa la habilidad clínica en tres áreas de dominio: cognitivo, actitudinal y psicomotriz.

  La prueba ECOE evalua 8 competencias clínicas:
  1. Anamnesis
  2. Exploración física
  3. Comunicación
  4. Habilidades técnicas
  5. Juicio clínico
  6. Manejo diagnóstico y tratamiento
  7. Prevención y promoción de la salud
  8. Relaciones interprofesionales y aspectos éticos y legales.



### 1. Áreas

Hacemos clic en el botón 'Configurar' de Áreas, que inicialmente es el único habilitado, y accederemos a su página de configuración:

![](images/areas.png)

Como vemos en la imagen podemos añadir tantas áreas como deseemos y sólo es necesario añadir el nombre del área y asignar un código de identificación.

![](images/add_area.png)

También existe la opción de importarlas mediante fichero.

![](images/config_areas.png)


### 2. Estaciones

En el ECOE existen 3 tipos de estaciones:
1. Con **paciente simulado estandarizado**: donde el alumno interactúa con el paciente como si estuviera en consultorio u hospital.
2. De **silla o banco**: donde el estudiante interpreta estudios de laboratorio o gabinete y establece un diagnóstico y el posible tratamiento.
3. Con **simuladores o maniquíes**: donde habitualmente se evalúan competencias instrumentales o procedimientos, estando presente un evaluador que valora el desempeño del alumno.

![](images/estaciones.png)

Como vemos en la imagen de nuevo podemos añadir tantas estaciones como deseemos y sólo es necesario añadir el nombre del área y asignar un código de identificación.

![](images/add_estacion.png)

También existe la opción de importarlas.

![](images/config_estaciones.png)

En este punto se puden incluir bloques de preguntas y preguntas de tres tipos: respuesta única, respuesta múltiple o rango de valores. Solo será necesario hacer click sobre el nombre de la estación en el listado.

![](images/click_estaciones.png)

Vemos el listado de bloques de preguntas y sus preguntas asociadas, inicialmente vacío:

![](images/bloques_preguntas.png)

De nuevo podemos importar los bloques de preguntas con sus preguntas asociadas o crearlas desde la interfaz de usuario:

![](images/add_preguntas.png)

![](images/add_preguntas_ui.png)

Finalmente podremos ver el resumen:

![](images/resumen_bloques.png)
![](images/resumen_preguntas.png)

Notar que el tipo de preguntas se describen tal que:

- **Respuesta única**: Este tipo de pregunta permite elegir una y sólo una respuesta, al proporcionar botones de elección al lado de las respuestas.
- **Respuesta múltiple**: Este tipo de pregunta permite seleccionar una o más respuestas por medio de casillas de verificación.
- **Rango de valores**: Este tipo de pregunta permite seleccionar entre un rango de valores predefinidos.

También existe tanto la opción de importar las estaciones y los bloques con sus preguntas mediante fichero.

### 3. Cronómetros

El tiempo para cada una de las estaciones suele ser de entre 10 y 15 minutos y cada estación representa un instrumento de evaluación independiente.

Este cronometraje estará configurado en fases:

![](images/add_fase_btn.png)
![](images/add_fase.png)

Y cada fase dispondrá de una serie de eventos de aviso:

![](images/add_evento_btn.png)
![](images/add_evento.png)

El resumen de este cronometraje se muestra en la siguiente imagen, configurado con dos fases (descanso y evaluación) y sus respectivos eventos:

![](images/fases_eventos.png)


### 4. Estudiantes

Como en los casos anteriores, se podrán crear Alumnos indicando su email, nombre, apellidos y DNI o importarlo mediante fichero.

![](images/add_estudiantes.png)

![](images/add_estudiante.png)

Finalmente, contamos con el listado de alumnos el cual, como en el resto de casos, podrá ser editado:

![](images/estudiantes.png)


### 5. Planificador

El planificador nos permitirá distribuir en número de ruedas a nuestros estudiantes y asignarles un turno (número de ruedas por turno).

La aplicación además nos permite una asignación automática de alumnos.

![](images/planificador.png)

Un ejemplo:

Si el centro quiere pasar el ECOE a un número de 100 alumnos y dispone de 10 estaciones, podemos examinar a 10 alumnos por rueda, siendo cada rueda el conjunto de estas 10 estaciones. Esto quiere decir que necesitamos 10 ruedas para poder evaluar a los 100 alumnos.

Podemos, por ejemplo, distribuir por turnos decidiendo cuantas ruedas realizaremos por turno. Así podemos realizar la prueba en un dia, diseñando 2 turnos (uno de mañana y otro de tarde), quedando 5 ruedas por la mañana y 5 por la tarde. La rueda implica diferencias en los tiempos de espera antes de realizar el examen.


Para esto debemos crear los turnos:

![](images/add_turno.png)

Las rondas:

![](images/add_ronda.png)

Y asignar estudiantes:

![](images/add_alumnos_planner.png)
![](images/planificacion.png)

### 6. Evaluadores

Esta opción nos permite asignar estaciones a los evaluadores, otorgándoles a estos los permisos necesarios para que las evaluen.

Nuevamente se pueden añadir desde la interfaz o importarlos desde un fichero.

> Los usuarios deben ser creados previamente desde el panel de control y asignarle el rol de **evaluador**

![](images/add_evaluators.png)

También podremos editar las estaciones que están asignadas al evaluador, puediendo añadir o quitar.

![](images/edit_evaluators.png)

## Paso 6. Iniciar ECOE.

Desde la opción 'Cronómetros' del submenú de ECOE podemos gestionar el cronometraje. Para esto previamente se deberá publicar la ECOE (para más información ver el **Paso 8**).

![](images/cronometros_publish.png)

Una vez se ha publicado la ECOE, sus cronómetros estarán cargados y se podrá:

- Iniciar la ECOE
- Pausar la ECOE
- Continuar la ECOE, tras pausarlar
- Detener la ECOE **¡IMPORTANTE!** Tras detenarla no se podrá recuperar el cronometraje y se empezará de nuevo
- Para alguna de las ruedas
- Contiar, tras parar, alguna de las ruedas

![](images/cronometros.png)

## Paso 7. Evaluar ECOE.

Desde la opción 'Evaluación' del submenú de ECOE podemos evaluar la ECOE. Inicialmente deberemos, por pasos:
1. Seleccionar fecha
![](images/evaluacion_fecha.png)
2. Seleccionar rueda
![](images/evaluacion_rueda.png)
3. Seleccionar estación
![](images/evaluacion_estacion.png)
4. Seleccionar turno
![](images/evaluacion_turno.png)

Con esto, nos apareceran los alumnos a evaluar y podremos evaluarlos.

![](images/evaluacion.png)


## Paso 8. Estados ECOE.

Nuestra ECOE pasará por 3 **ESTADOS**:

1. Borrador
2. Publicada
3. Archivada

Estos tres estados pueden gestionarse o bien desde la 'Configuración' de la ECOE:

![](images/config_publish.png)
![](images/config_draft.png)

O bien desde la opción de 'Cronómetros' de la ECOE:

![](images/cronometros_publish.png)
![](images/cronometros_draft.png)
