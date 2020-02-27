# Mi primera ECOE

Guía de pasos para la gestión de una ECOE.


## Paso 1. Logarse.

Si no se está logado, indicar usuario y contraseña y logarse:

<img src="./images/i3.png" width="80%">

## Paso 2. Acceder a mi listado de ECOES.

Seleccionar la opción 'ECOES' del menú de la aplicación. Esto te mostrará el listado de tus ECOES (al logarse le llevará automáticamente):

<img src="./images/i5.png" width="80%">

## Paso 3. Crear mi primera ECOE.

Clicamos en el botón de añadir 'Nueva ECOE':

<img src="./images/i6.png" width="60%">

Se nos mostrará un formulario lateral donde podremos introducir el nombre identificativo que queramos poner a nuestra ECOE:

<img src="./images/i7.png" width="60%">

Una vez hecho esto, clicamos en 'Aceptar' para crear y guardar nuestra ECOE.


## Paso 4. Acceder al menú de la ECOE creada.

Desde el listado de ECOES, clicar en el botón de 'Menú' de la ECOE a acceder:

<img src="./images/i8.png" width="60%">

## Paso 5. Configurar los elementos de la ECOE.

Nos mostrará la página de información de la ECOE en la opción 'Configuración' del submenú de ECOE. Como se pude ver, inicialmente no existe ningún elemento configurado:

<img src="./images/i9.png" width="60%">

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

<img src="./images/i10.png" width="60%">

Como vemos en la imagen podemos añadir tantas áreas como deseemos y sólo es necesario añadir el nombre del área y asignar un código de identificación.

También existe la opción de importarlas mediante fichero.


### 2. Estaciones

En el ECOE existen 3 tipos de estaciones:
1. Con **paciente simulado estandarizado**: donde el alumno interactúa con el paciente como si estuviera en consultorio u hospital.
2. De **silla o banco**: donde el estudiante interpreta estudios de laboratorio o gabinete y establece un diagnóstico y el posible tratamiento.
3. Con **simuladores o maniquíes**: donde habitualmente se evalúan competencias instrumentales o procedimientos, estando presente un evaluador que valora el desempeño del alumno.

Como vemos en la imagen de nuevo podemos añadir tantas estaciones como deseemos y sólo es necesario añadir el nombre del área y asignar un código de identificación.

<img src="./images/i11.png" width="60%">

También existe la opción de importarlas.

En este punto se puden incluir bloques de preguntas y preguntas de tres tipos: respuesta única, respuesta múltiple o rango de valores.

<img src="./images/i12.png" width="60%">

Finalmente podremos ver el resumen:

<img src="./images/i15.png" width="60%">

Notar que el tipo de preguntas se describen tal que:

- **Respuesta única**: Este tipo de pregunta permite elegir una y sólo una respuesta, al proporcionar botones de elección al lado de las respuestas.
- **Respuesta múltiple**: Este tipo de pregunta permite seleccionar una o más respuestas por medio de casillas de verificación.
- **Rango de valores**: Este tipo de pregunta permite seleccionar entre un rango de valores predefinidos.

También existe tanto la opción de importar las estaciones y los bloques con sus preguntas mediante fichero.

### 3. Cronómetros

El tiempo para cada una de las estaciones suele ser de entre 10 y 15 minutos y cada estación representa un instrumento de evaluación independiente.

Este cronometraje estará configurado en fases:

<img src="./images/i18.png" width="60%">

Y cada fase dispondrá de una serie de eventos de aviso:

<img src="./images/i22.png" width="60%">

El resumen de este cronometraje se muestra en la siguiente imagen, configurado con dos fases (descanso y evaluación) y sus respectivos eventos:

<img src="./images/i23.png" width="60%">


### 4. Estudiantes

Como en los casos anteriores, se podrán crear Alumnos indicando su email, nombre, apellidos y DNI o importarlo mediante fichero.


### 5. Planificador

El planificador nos permitirá distribuir en número de ruedas a nuestros estudiantes y asignarles un turno (número de ruedas por turno).

La aplicación además nos permite una asignación automática de alumnos.

<img src="./images/i23.png" width="60%">

Un ejemplo:

Si el centro quiere pasar el ECOE a un número de 100 alumnos y dispone de 10 estaciones, podemos examinar a 10 alumnos por rueda, siendo cada rueda el conjunto de estas 10 estaciones. Esto quiere decir que necesitamos 10 ruedas para poder evaluar a los 100 alumnos.

Podemos, por ejemplo, distribuir por turnos decidiendo cuantas ruedas realizaremos por turno. Así podemos realizar la prueba en un dia, diseñando 2 turnos (uno de mañana y otro de tarde), quedando 5 ruedas por la mañana y 5 por la tarde. La rueda implica diferencias en los tiempos de espera antes de realizar el examen.


Para esto debemos crear los turnos:

<img src="./images/i25.png" width="60%">

Las ruedas:

<img src="./images/i26.png" width="60%">

Y asignar estudiantes:

<img src="./images/i27.png" width="60%">
<img src="./images/i28.png" width="60%">


## Paso 6. Iniciar ECOE.

Desde la opción 'Cronómetros' del submenú de ECOE podemos gestionar el cronometraje. Para esto previamente se deberá publicar la ECOE (para más información ver el **Paso 8**).

Una vez se ha publicado la ECOE, sus cronómetros estarán cargados y se podrá:

- Iniciar la ECOE
- Puasar la ECOE
- Continuar la ECOE, tras pausarlar
- Detener la ECOE **¡IMPORTANTE!** Tras detenarla no se podrá recuperar el cronometraje y se empezará de nuevo
- Para alguna de las ruedas
- Contiar, tras parar, alguna de las ruedas

## Paso 7. Evaluar ECOE.

Desde la opción 'Evaluación' del submenú de ECOE podemos evaluar la ECOE. Inicialmente deberemos, por pasos:
1. Seleccionar fecha
2. Seleccionar rueda
3. Seleccionar estación
4. Seleccionar turno

Con esto, nos apareceran los alumnos a evaluar y podremos evaluarlos.

## Paso 8. Estados ECOE.

Nuestra ECOE pasará por 3 **ESTADOS**:

1. Borrador
2. Publicada
3. Archivada

Estos tres estados pueden gestionarse o bien desde la 'Configuración' de la ECOE o bien desde la opción de 'Cronómetros' de la ECOE.
