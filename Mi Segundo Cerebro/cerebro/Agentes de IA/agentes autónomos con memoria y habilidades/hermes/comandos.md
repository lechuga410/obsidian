

==🔵comandos que me parecen útiles==
/ review lanza un subagente independiente para revisar el trabajó que se acaba de comentar 
(PR, código, docs) 
(usage: /review [review instructions])

/plan se escribe un plan, le puedo especificar sobre que trata el plan o lo ejecuto el comando sin mas y el en base a la conversación ya sabe que hacer, analiza el problema o lo que se requiere, diseña los pasos, arquitectura o cambios necesarios y guarda esa propuesta en un archivo .md dentro de hermes/plans, solo documenta no aplica cambios, puedo decirle que corriga el plan o que cambie un paso y editara el plan
(usage: /plan [task])

/export Exportar un perfil (configuración, skills, tema) a un archivo compartible 
(usage: /export [profile] [-o output.tar.gz])

/diff Mostrar los cambios de git en el directorio de trabajo 
(usage: /diff [staged|all|session] [--stat] [path...])

/pet Mostrar u ocultar o adoptar una mascota de petdex (/pet, /pet list, /pet boba) 
(usage: /pet [toggle|list|scale <n>|<slug>])

/hatch Generar una mascota nueva (abre el generador) 
(usage: /hatch [description])

 /learn Aprender una skill reutilizable a partir de lo que describas (carpetas, URL, este chat, notas) 
para convertir el conocimiento, documentación, o el flujo de trabajo en una skill reutilizable  (SKILL.MD) para que el agente aplique esas mismas instrucciones en futuras sesiones sin que se lo tengas que explicar desde 0, puedo pedirle que extraiga la habilidad a partir de lo que acaba de resolver en el chat
(usage: /learn <what to learn from>)

/init Generar o actualizar las instrucciones de proyecto AGENTS.md a partir de un análisis de carpetas..... repositorio, escanea el repo, y se actualiza con la información y arquitectura del repositorio, archivos, stack es el manual de contexto del proyecto; el archivo AGENTS.md hermes lo lee cada ves que entra a esa carpeta, para no tener que descubrir desde 0 como esta organizado todo o que reglas debe respetar
que contiene el archivo AGENTS.MD
- estructura del proyecto
que carpetas hay, donde va el código, los scripts, las pruebas o las notas
- stack y dependencias
Que lenguajes, librerías o herramientas usa el proyecto 
- comandos habituales
como ejecutar el proyecto, correr pruebas, compilar o desplegar
- convenciones y restricciones
reglas de estilos, archivos que no debe tocar o flujos específicos del repositorios
(usage: /init [notes])

/blueprint Configurar una automatización a partir de una plantilla
para crear una automatización partiendo de una plantilla predefinida, ósea es para crear una tarea recurrente a partir de una plantilla ya lista
name: nombre de la plantilla
 [slot=value ...]: variables configurables de la plantilla
(usage: /blueprint [name] [slot=value ...])

/browser Gestionar el navegador del agente [connect|disconnect|status] 
para controlar  y revisar la conexión del navegador que usa Hermes agente para interactuar con paginas web
(usage: /browser [connect|disconnect|status])
#IA
[[hermes]]