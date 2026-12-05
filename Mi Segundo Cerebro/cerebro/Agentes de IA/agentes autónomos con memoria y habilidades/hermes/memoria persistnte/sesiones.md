### Eliminar una sesión

##### Delete a specific session (with confirmation)
##### hermes sessions delete 20250305_091523_a1b2c3d4

##### Delete without confirmation
hermes sessions delete 20250305_091523_a1b2c3d4 --yes

#### **borrar las viejas sesiones**
borrar sessions con el numero de días de inactividad elegidos 
hermes sessions prune --older-than 30

#### **reparar las sesiones cuando el agente ignora los mensajes recientes y habla de temas de hace días**
hermes sessions repair-routing
hermes sessions repair-routing --apply

#### **repara perfiles** 
Report only — every store is scanned, nothing is written  
hermes sessions repair-profiles  

  Perform the repairs (stop the gateway first; a snapshot of every store is taken)  
hermes sessions repair-profiles --apply  

###### Machine-readable report  
hermes sessions repair-profiles --json


## Importar sesiones desde Claude Code y Codex CLI
###### Interactive picker across both tools, newest first  
hermes sessions import  
###### **Limit to one tool, or point at a specific file**  
hermes sessions import --from claude  
hermes sessions import --from codex ~/.codex/sessions/2026/08/15/rollout-....jsonl  
###### **Import-and-resume in one step**  
hermes --resume @claude  
hermes --resume @codex

#IA
[[memoria persistente]]