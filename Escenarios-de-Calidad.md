# Escenarios de Calidad

## Escenario 1 – Desempeño
- **Fuente**: Ciudadanos.  
- **Estímulo**: 10.000 usuarios intentan acceder al sistema al mismo tiempo.  
- **Artefacto**: Plataforma de trámites para la ciudadanía.  
- **Ambiente**: Primer día de pago de impuestos.  
- **Respuesta**: El sistema procesa las solicitudes concurrentes sin fallar.  
- **Medida de respuesta**: Tiempo de respuesta promedio menor a 2 segundos por transacción.  

---

## Escenario 2 – Seguridad
- **Fuente**: Un atacante.  
- **Estímulo**: Intenta interceptar la información transmitida entre el usuario y el sistema.  
- **Artefacto**: Módulo de comunicación y base de datos.  
- **Ambiente**: Durante la transmisión de documentos.  
- **Respuesta**: El sistema encripta los datos y bloquea accesos no autorizados.  
- **Medida de respuesta**: 0 accesos exitosos no autorizados.  

---

## Escenario 3 – Disponibilidad
- **Fuente**: Ciudadanos.  
- **Estímulo**: Intentan ingresar al sistema para radicar solicitudes.  
- **Artefacto**: Servidores de la plataforma.  
- **Ambiente**: Durante todo el año.  
- **Respuesta**: El sistema sigue operativo y accesible para los usuarios.  
- **Medida de respuesta**: Disponibilidad del sistema de 99,9% anual.  
