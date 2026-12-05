el dispositivo se comunica con un servidor MDM mediante servicios y marcos oficiales de los fabricantes de sistemas operativos 

GOOGLE
- Android Enterprise y la android management API (aquí se define las políticas y perfiles de trabajo)
APPLE (IOS / iPadOS / macOS)
- Apple push notification service (APNs) 
programas como Apple business manager y el protocolo MDM de Apple para enrolamiento supervisado y gestión 

el dispositivo recibe un aviso para sincronizar  descargar y aplicar en el sistema operativo las políticas, el OS del dispositivo es quien tiene los permisos reales para bloquear funciones crear un perfil de trabajo o instalar apps y el MDM es quien le da las instrucciones firmadas y autorizadas 


| accion                                 | consecuencia                                                                                                                            |
| -------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| el admin crea o cambia una política    | el servidor guarda ese estado deseado                                                                                                   |
| llega el aviso o toca sincronizar      | el servidor suele mandar un  wake-up ligero como APNs en Apple o FCM en android Enterprise el dispositivo hace check-in periódico       |
| le sistema del equipo pide la politica | el dispositivo contacta al servidor MDM por HTTPS, verifica identidad/certificados y descarga el paquete de reglas                      |
| OS aplica la regla y reporta           | el sistema operativo ejecuta la configuración y el dispositivo notifica al MDM si quedo aplicada (compliant) o si fallo (non-compliant) |

el MDM da instrucciones el OS aplica

#IDS 
[[MDM]]