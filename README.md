# ⚙️ RPA & Automation Architecture Concepts

Este repositorio documenta, de forma conceptual, los patrones de arquitectura e integración de una plataforma de automatización (RPA) en la que trabajé durante mi práctica profesional en 2026.

> **Nota de confidencialidad:** El código de la plataforma es privado y está sujeto a un acuerdo de confidencialidad (NDA). Acá solo hay teoría, patrones y fragmentos genéricos escritos para ilustrarlos; no son código de producción.

---

## Sobre el proyecto

El sistema permite la creación visual de flujos lógicos complejos mediante **Grafos Acíclicos Dirigidos (DAGs)**, los cuales se serializan en formato JSON para ser ejecutados de forma remota. A diferencia del RPA tradicional, utiliza un modelo distribuido donde un **cerebro central en la nube** coordina múltiples agentes locales capaces de interactuar con el sistema operativo a bajo nivel.

---

## Stack tecnológico

| Capa | Tecnología | Rol |
|------|-----------|-----|
| Orquestación y lógica | Python · FastAPI | Backend central, motor de DAGs, cola de trabajo |
| Control y visualización | Angular · TypeScript (Nx) | Dashboard, editor visual de flujos |
| Ejecución y bajo nivel | .NET / C# | Agente remoto, interacción con SO legacy |
| Transporte | WebSocket | Comunicación en tiempo real entre backend y agente |
| Definición de flujos | JSON | Serialización y transporte de los DAGs |

---

## Arquitectura general

```mermaid
flowchart TB
subgraph CTRL["Capa de control y visualización · Angular (Nx)"]
direction LR
C1["Editor visual de DAGs"] ~~~ C2["Dashboard y monitor de estado"]
end
subgraph ORQ["Capa de orquestación · Python / FastAPI"]
direction LR
O1["API REST"] --> O2["Motor de DAGs"] --> O3["Cola de tareas"]
end
subgraph EJE["Capa de ejecución · Agente .NET / C#"]
direction LR
E2["UI Automation"] ~~~ E1["Node Runner"] ~~~ E3["API nativa de Windows (user32.dll)"]
end
CTRL -->|"HTTP / REST · WebSocket"| ORQ
ORQ -->|WebSocket| EJE
```


## 1. Orquestación mediante Grafos Acíclicos Dirigidos (DAGs)

Para evitar la fragilidad de los scripts de automatización lineales, la ejecución se estructura en nodos de decisión. Esto permite tolerancia a fallos, reintentos automáticos y ramificaciones lógicas complejas.

Esquema simplificado de cómo el orquestador procesa una tarea:

```mermaid
graph TD
    A[Recepcion de Payload JSON] --> B{Validacion Estructural OK?}
    B -->|Si| C[Agente C# - Iniciar Interaccion UI]
    B -->|No| D[FastAPI - Registrar Error y Notificar]
    C --> E{Elemento Legacy Encontrado?}
    E -->|Si| F[Ejecutar Accion Nivel SO]
    E -->|No| G[Trigger - Logica de Reintento / Fallback]
    F --> H[Actualizar Estado en Dashboard]
    G --> D
```

---

## 2. Ejecución local (el agente en C#)

Para interactuar con software legacy que no tiene APIs modernas, el agente usa `.NET / C#` y **UI Automation**: ubica cada control por su identificador (`AutomationId`) o su nombre, no por coordenadas de pantalla, así un cambio de resolución o de posición de ventana no rompe el flujo. La **API nativa de Windows** (`user32.dll`) queda como último recurso, para aplicaciones que no exponen su interfaz a UI Automation.

La conexión con el backend se mantiene a través de un **WebSocket persistente**, por el que el agente recibe instrucciones en tiempo real y reporta el estado de cada nodo ejecutado.

**Snippet conceptual:** buscar un control por identificador e invocarlo, con reintentos.

```csharp
using System.Threading;
using System.Windows.Automation;

namespace RPA.Core.Native
{
    public static class UiaExecutor
    {
        /// <summary>
        /// Busca un control por AutomationId dentro de una ventana y lo invoca.
        /// Reintenta mientras la UI legacy termina de cargar; si no lo encuentra,
        /// lanza una excepción que el orquestador convierte en la rama de fallback del DAG.
        /// </summary>
        public static void InvokeById(AutomationElement window, string automationId,
                                      int retries = 3, int delayMs = 500)
        {
            var condition = new PropertyCondition(
                AutomationElement.AutomationIdProperty, automationId);

            for (int attempt = 1; attempt <= retries; attempt++)
            {
                var element = window.FindFirst(TreeScope.Descendants, condition);
                if (element != null &&
                    element.TryGetCurrentPattern(InvokePattern.Pattern, out object pattern))
                {
                    ((InvokePattern)pattern).Invoke();
                    return;
                }
                Thread.Sleep(delayMs);
            }

            throw new ElementNotAvailableException(
                $"No se encontró el control '{automationId}' tras {retries} intentos.");
        }
    }
}
```

---

## 3. El cerebro backend (Python / FastAPI)

El agente local es "ciego" a la estrategia del negocio; simplemente ejecuta nodos. El verdadero orquestador es el backend en Python, que gestiona la cola de trabajo, define qué camino del DAG se debe tomar y expone los resultados al dashboard en tiempo real.

**Snippet conceptual:** endpoint que recibe la orden de ejecutar un nodo y la encola para el agente. En el sistema real la cola es un broker de mensajes; acá se usa una cola en memoria para que el ejemplo corra solo.

```python
import asyncio
import logging
from typing import Any, Dict

from fastapi import FastAPI, HTTPException
from pydantic import BaseModel, Field

logger = logging.getLogger("orchestrator")
app = FastAPI(title="RPA Orchestrator Core")


class NodePayload(BaseModel):
    workflow_id: str
    node_action: str
    parameters: Dict[str, Any] = Field(default_factory=dict)


# Cola en memoria: en producción, un broker que consume el agente en C#.
task_queue: "asyncio.Queue[NodePayload]" = asyncio.Queue()


async def enqueue_to_agent(payload: NodePayload) -> int:
    await task_queue.put(payload)
    return task_queue.qsize()


@app.post("/api/v1/agent/trigger", status_code=202)
async def trigger_dag_node(payload: NodePayload):
    """
    Recibe la orden de ejecución desde el dashboard o un evento programado
    y la despacha al agente remoto. Responde 202: la tarea queda encolada,
    su resultado llega después por WebSocket.
    """
    try:
        position = await enqueue_to_agent(payload)
    except Exception:
        logger.exception("No se pudo encolar %s (flujo %s)",
                         payload.node_action, payload.workflow_id)
        raise HTTPException(status_code=503, detail="No se pudo encolar el nodo.")

    return {
        "status": "queued",
        "workflow": payload.workflow_id,
        "action": payload.node_action,
        "queue_position": position,
    }
```

---

## Principios de diseño

- **Desacoplamiento total** — cada capa ignora los detalles de implementación de las demás.
- **Resiliencia por diseño** — los DAGs incluyen nodos de fallback y reintentos explícitos.
- **Selectores antes que coordenadas** — los controles se ubican por identificador con UI Automation; la API nativa de Windows queda como último recurso.
- **Observabilidad** — cada nodo reporta su estado al orquestador, que lo refleja en el dashboard en tiempo real.
