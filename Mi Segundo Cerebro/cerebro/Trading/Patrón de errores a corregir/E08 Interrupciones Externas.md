[[E07 Vacío Conceptual]]
#trading
[[E09 Salida Prematura TP]]

# E08: Interrupciones Externas

> [!Descripción]
> **No es un error tuyo, pero es necesario documentar cuántas veces ocurren eventos ajenos a ti que afectan tu rendimiento o te hacen perder oportunidades claras.**

---

## Tipos de Interrupciones
| Tipo | Ejemplos | Impacto |
|------|----------|---------|
| **Técnicas** | WiFi, PC, plataforma, cortes luz | Pierdes entrada/salida, SL no ejecuta |
| **Entorno** | Arreglos casa, ruido, familia | Distracción, pierdes setup |
| **Personales** | Salud, emergencias, citas | No estás presente en hora clave |
| **Plataforma/Broker** | Lag, freeze, spread anómalo | SL no ejecuta, fill malo |

---

## Registro Obligatorio
> **"No es un error mío, pero es necesario documentar cuántas veces ocurre."**

### Plantilla Registro
| Fecha/Hora | Tipo | Descripción | Oportunidad Perdida | Acción Preventiva |
|------------|------|-------------|---------------------|-------------------|
| 2025-01-15 08:15 | WiFi | Corte 5 min en 8:20 | Entrada 8:25 low break | Router 4G backup |
| 2025-01-16 11:00 | Familia | Llamada urgente 11:05 | Giro 11:10 | Modo "No molestar" 8-12 |

---

## Protocolos de Resiliencia

### 1. Backup Técnico
- [ ] **Internet**: 4G/5G hotspot listo + router dual WAN
- [ ] **PC**: Laptop backup cargada + MT5/TradingView en móvil
- [ ] **Plataforma**: App broker en móvil + web trader
- [ ] **Energía**: UPS 30 min + power bank laptop

### 2. Protocolo "Modo Trading"
- [ ] **Horario sagrado**: 8:00-12:00 / 15:00-19:00 = **Solo trading**
- [ ] **Modo avión** en móvil (solo alarmas trading)
- [ ] **Cartel "En trading"** en puerta
- [ ] **Notificaciones**: solo alarmas trading + broker

### 3. Protocolo Caída Sistema
| Evento | Acción Inmediata |
|--------|------------------|
| **WiFi cae** | Conectar 4G hotspot < 30 seg |
| **PC freeze** | Cambiar a móvil app < 1 min |
| **Broker down** | Cambiar a broker backup (cuenta mirror) |
| **Corte luz** | UPS 30 min → laptop battery → móvil |

---

## Métrica de Seguimiento
- **Interrupciones/mes**: meta < 2
- **Oportunidades perdidas por interrupción**: 0 (meta)
- **Tiempo recuperación**: < 2 min (meta)

> **"Registrar cuántas veces ocurre... para luego ver si vale la pena invertir en redundancia."**