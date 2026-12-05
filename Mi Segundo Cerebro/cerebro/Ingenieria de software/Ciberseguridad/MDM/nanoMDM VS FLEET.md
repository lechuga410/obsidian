
voy a evaluar como hace cada uno el proceso de enrolar un iPhone/iPad supervisado

las métricas en las cuales los voy a comparar son 
- Inscripción de iOS supervisado (Apple Configurator + SCEP)
- Manejo de perfiles y DDM
- Multicliente (varios clientes de ODS en la misma consola)
- Qué tan fácil es conectarlo a la capa de ODS

criterios de validación en los que profundizare 


| criterio                                                   | que mediré y anotare exactamente                                                                                                                                                                                                              |
| ---------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Inscripción de iOS supervisado (Apple Configurator + SCEP) | si la emisión de certificados vía SCEP funciona de forma nativa o requiere montar una CA externa (como smallstep/step-ca) y cuantos pasos manuales pide y si el dispositivo queda correctamente marcado como supervisado tras el enrolamiento |
| Manejo de perfiles y DDM                                   | como se crean actualizan y revocan perfiles ( .mobileconfig ) para restricciones DLP bloquear capturas airdrop, portapapeles gestionado, Open-in y si soporta DDM nativo o solo comando MDM clasicos                                          |
| Multicliente ( multi-tenant )                              | si permite aislar dispositivos certificados APNs y políticas por cliente de forma nativa (como los teams de fleet) o si toca levantar instancias/bases de datos separadas por cada cliente                                                    |
| Qué tan fácil es conectarlo a la capa de ODS               | que tan fácil es consumir su api rest, para listar inventario, enviar acciones destructivas ( wipe/lock) y recibir eventos de cumplimiento en tiempo real hacia SIEM-ODS sin tener que leer directo su base de datos                          |

METRICAS TECNICAS ADICIONALES QUE ME DARAN ARGUMENTOS


| complejidad de despliegue y mantenimiento | cantidad de contenedores, servicios externos (Redis, MySQL/PostgreSQL, servidor SCEP) y variables de entorno necesarias para levantar cada uno en dev-ods                                                                  |
| ----------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| velocidad de respuesta latencia APNs      | tiempo que tarda desde que envía una orden desde el servidor (aplicar restricción, bloquear o consultar inventario) hasta que el dispositivo la ejecuta y reporta el cambio                                                |
| fiabilidad y manejo de errores            | Que pasa si el dispositivo esta sin internet o bloqueado cuando envió un comando (?encola y reintenta solo al conectarse o falla silenciosamente?) y que tan claros son los logs cuando rechaza un perfil o un certificado |
| curva de desarrollo                       | si hay que construir desde cero la cola de comando, la interfaz  y la lógica  de estados o si la herramienta yatr5ea esa lógica resuelta para solo conectarla a ODS                                                        |



#IDS 
[[NanoMDM]]
[[Fleet Device Management]]