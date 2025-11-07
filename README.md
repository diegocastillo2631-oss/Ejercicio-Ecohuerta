Proyecto ECOHUERTA utilizando Tailwind !!!

Este proyecto consiste en tres páginas que simulan funciones básicas de una ecohuerta usando **HTML + JavaScript + Tailwind CSS**.
Cada página representa una función distinta como por ejemplo:

Página       
- index.html  
- index2.html  
- index3.html 

Función 
- Filtrado de plantas
- Control de riego (encender/apagar)
- Calculadora de crecimiento de plantas 

PREGUNTAAS !!!

1.

El flujo de datos va en un solo sentido:  
- El usuario interactúa luego cambia el estado y se actualiza la interfaz.
No regresamos información desde el DOM hacia los datos, todo fluye desde la lógica hacia la vista.

Ejem:
Cuando el usuario cambia el filtro de plantas, el código genera la lista otra vez con base en la selección.


2. 

El estado es la información que cambia con la interacción y hace que la UI responda.

Por ejemplo:
- Estado de riego (encendido o apagado)
- Nivel de humedad
- Días ingresados en la calculadora
Cuando el estado cambia, la página actualiza la parte visual.


3.

Porque permite:

- Reutilizar código
- Facilitar el mantenimiento
- Evitar errores
- Mejor organización
Un componente puro recibe datos y muestra algo en pantalla sin modificar directamente otras partes.


4.

Aunque usamos JS normal, lo aprendimos así:

Declarativo (como JSX)
- Digo *qué quiero que pase* 
- Más fácil, limpio y legible
- React actualiza lo necesario 

Imperativo (DOM)
- Digo *paso a paso cómo hacerlo* |
- Más código y más propenso a errores |
- Tú debes actualizar todo manualmente |


5. 

Posibles mejoras coherentes con la temática:

Componente
- Sensor de temperatura
- Calendario de siembra
- Simulador de fertilización

Función
- Mostrar temperatura del suelo 
- Fechas ideales para plantar cada cultivo  
- Cambiar nutrientes y ver efecto  

Cada uno de los anteriores mencionados podria darle realismo a la ecohuerta digital.

Gracias por leer !!!


Instructor:Esteban Hernandez 
Aprendiz: Diego Fernando Castillo Cruz 
Ficha: 3293689
