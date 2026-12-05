hermes tiene dos archivo por perfil  .md **MEMORY.md** 2.200 caracteres y **USER.md** y 1300 caracteres uno guarda la información del agente del proyecto de el perfil y el otro las preferencias del usuario

donde el agente guarda información relevante esta información, tiene limites de caracteres y cuando llega al máximo rescribe la vieja y guarda la nueva 

muchas veces cuando ocurren problemas de que el agente olvida información importante es porque el dice que guardo la información pero no llamo la herramienta aunque el diga que la guardo es solo texto, agentes con pocos parámetros suelen cometer estos errores, hay que ser mas explicito y decirle directamente que invoque la herramienta 

el agente guarda información cuando aprende, una buena practica cuando al perfil llena la memoria es consolidar lo aprendido en algo mas general sin perder el rumbo por completo hacerlo manual no dejar que el lo haga solo o decirle

## Búsqueda de sesiones
el agente puede buscar en sus sesiones anteriores usando al herramienta session_search
ya que las sesiones se almacenan en SQlite
- El agente puede encontrar cosas que habló semanas atrás, incluso si no están en su memoria activa
el agente puede desplazarse hacia atrás o hacia adelante en cualquier sesión que encuentre 

#IA
[[hermes]]