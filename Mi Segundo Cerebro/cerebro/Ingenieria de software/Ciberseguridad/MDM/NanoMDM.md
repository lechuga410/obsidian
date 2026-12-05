es un servidor y librería MDM minimalista y de código abierto escrito en GO, enfocado exclusivamente en el protocolo de gestión de dispositivos Apple  (iOS, iPadOS, macOS, tvOS) nació dentro de un ecosistema llamao microMDM como una alternativa ligera y modular para manejar la parte central del protocolo sin meter todo en un solo bloque gigante 

#### QUE HACE Y QUE NO HACE

no es un MDM todo en uno, nanoMDM se concentra en el **núcleo del protocolo MDM de apple** 

1. Ciclo de enrolamiento: 
gestiona el registro y autenticación de dispositivos/usuarios con certificados de enrolamiento (incluye soporte para enrolamiento ADE/DEP)

2. notificaciones push (APNs)
envía avisos push mediante apple push notification service para despertar a los equipos y hacer que sincronicen

3. cola y entrega de comando
encola comandos MDM (en forma de plist vía API) y procesa las respuestas que devuelve el dispositivo notificando eventos mediante webhooks

4. estabilidad y almacenamiento
mantiene poco o nulo estado local en el servidor y soporte backend de persistencia como MySQL o PostgreSQL (además de archivo), lo que facilita escalarlo horizontalmente 

no incluye por si solo piezas como servidores SCEP, terminación TLS (se apoya en proxy  inverso/balanceador ) gestión directa de VPP o flujos automáticos complejos; esos suelen separarse en otros componentes o servicios complementarios del ecosistema "nano"

en resumen hace lo esencial y delega el resto a otras piezas en ves de meterlo todo en el mismo programa 

**no trae un servidor SCEP** integrado que es el que se usa para entregar  y renovar certificados digitales automáticamente a los dispositivos 

nanoMDM se sugiere delegar de un proxy para poder descifrara las peticiones TLS, esto también evita complejidad a la hora de construir para no mezclar cosas y que nanoMDM se centro solo en la gestión, también permite una escalabilidad mucho mas cómoda al no gestionar las peticiones desde aquí 

#IDS 
[[MDM]]