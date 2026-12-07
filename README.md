# Sistema Inteligente de Gestión Comercial mediante IA y Automatización en n8n — **Lizard Threads**

> **Curso:** Inteligencia Artificial Aplicada — Colegio Universitario de Cartago (CÚC)
>
> **Modalidad:** Asistente Administrativo Conversacional (Operaciones Transaccionales y Análisis Estratégico)

## 1. Descripción General y Problemática

### Contexto y Relevancia

**Lizard Threads** es una tienda virtual dedicada a la comercialización de ropa y accesorios *vintage/streetwear* en Costa Rica (operando en colones `₡`) bajo un modelo de lanzamientos por lotes llamados **Drops**. A medida que crece el volumen de prendas, apartados con abonos parciales y gastos operativos por lanzamiento, la gestión manual mediante hojas de cálculo dispersas genera fricción operativa.

### Problemática Identificada

1. **Fragmentación de datos:** La información crítica del negocio se divide en cuatro dimensiones distintas (inventario por prenda, control de apartados y vencimientos, gastos operativos por drop y métricas globales de rentabilidad), dificultando cruzar datos rápidamente para tomar decisiones.

2. **Lentitud en consultas operativas y seguimiento:** Verificar disponibilidad por talla/marca, calcular saldos pendientes de apartados activos o redactar recordatorios personalizados para clientes consume tiempo administrativo valioso.

3. **Falta de visibilidad financiera en tiempo real:** Determinar qué *Drop* tiene mejor retorno de inversión (`ROI`) o qué prendas requieren promoción por baja rotación exige cálculos manuales propensos a error.

### Solución Propuesta

Se diseñó e implementó un **asistente inteligente de uso interno** orquestado en **n8n**, conectado vía API REST a **Airtable** y potenciado por **Google Gemini (`gemini-3.5-flash-lite`)**. El sistema permite a la administración consultar información en lenguaje natural, enviar recordatorios por correo electrónico a clientes y obtener análisis financieros y recomendaciones comerciales automatizadas.

## 2. Rol de la Inteligencia Artificial y Arquitectura Híbrida

Para garantizar tanto **precisión determinista** en consultas puntuales como **capacidad de razonamiento** en análisis complejos, la solución implementa una **Arquitectura Híbrida** dividida en dos paradigmas:

1. **Enrutamiento Semántico (LLM Classifier + Switch):** Un modelo de lenguaje con salida estructurada (`Structured Output Parser`) analiza la intención del usuario y clasifica la solicitud en tres rutas: operativa (`llm_chain`), estratégica (`agente`) o cierre de sesión (`finalizar`).

2. **Módulo Operativo basado en LLM Chains:** Diseñado para consultas directas sobre tablas específicas, cálculos aritméticos exactos y automatización de correos electrónicos. Minimiza el consumo de tokens consultando únicamente la tabla necesaria en Airtable.

3. **Módulo Estratégico basado en Agente IA (`AI Agent`):** Equipado con memoria conversacional (`Simple Memory`) y acceso consolidado a las cuatro tablas del negocio simultáneamente. Realiza cruces multidimensionales, detecta riesgos de inventario y formula recomendaciones comerciales justificadas exclusivamente con datos reales.

## 3. Diagrama de Arquitectura del Flujo en n8n

```
                        [ Usuario / Administrador ]
                                     │
                                     ▼
                    ( When chat message received )
                                     │
                                     ▼
                    [ Clasificador de Consulta (LLM) ]
                    ( Gemini 3.5 Flash Lite + JSON )
                                     │
                                     ▼
                         < Operador Switch >
           ┌─────────────────────────┼─────────────────────────┐
           │ (llm_chain)             │ (finalizar)             │ (agente / fallback)
           ▼                         ▼                         ▼
  [ Seleccionador LLM ]      [ Mensaje Despedida ]     ┌───────────────────────┐
  (Tabla / Operación)             (Chat)               │ Carga Paralela (GET)  │
           │                                           │ • Inventario          │
           ▼                                           │ • Apartados           │
     < Operador IF >                                   │ • Gastos_Drops        │
     ┌─────┴─────┐                                     │ • Drops               │
     │ (enviar)  │ (consultar)                         └───────────┬───────────┘
     ▼           ▼                                                 ▼
[GET Apartados] [GET Tabla Dinámica]                        [ Merge (4 Inputs) ]
     │           │                                                 │
     ▼           ▼                                                 ▼
[Operador Correo] [Operador LLM]                         [ AI Agent + Memory ]
     │           │                                                 │
     ▼           ▼                                                 ▼
<Verificar Correo> [ Respuesta Chat2 ]                   [ Respuesta Chat1 ]
   ┌───┴───┐
   │(@)    │(Sin @)
   ▼       ▼
[SMTP]  [Aviso Chat4]
   │
   ▼
[Confirmación Chat3]

```

## 4. Documentación Técnica de Nodos y Configuración

El flujo de trabajo (`Proyecto Final - Blindado`) está compuesto por **36 nodos** organizados en cinco bloques funcionales:

### A. Recepción y Clasificación de Intención

* **`When chat message received` (`Chat Trigger`):** Punto de entrada conversacional configurado con `responseMode: "responseNodes"` para controlar exactamente qué nodo responde en cada rama.

* **`Clasificador de Consulta` (`Chain LLM`):** Utiliza `Google Gemini Chat Model` (`temperature: 0`) junto con `Structured Output Parser` para devolver exclusivamente el esquema `{"tipo_consulta": "llm_chain | agente | finalizar"}`. Incluye reintentos automáticos (`Retry On Fail`) y reglas contra solicitudes fuera de dominio.

* **`Switch`:** Evalúa el valor de `tipo_consulta` y enruta el flujo hacia la rama correspondiente, contando con una salida `Fallback` conectada al módulo analítico para evitar bloqueos.

### B. Rama Operativa y Transaccional (`llm_chain`)

* **`Seleccionador LLM` (`Chain LLM`):** Interpreta la consulta operativa y extrae tres parámetros estructurados mediante `Structured Output Parser1`:

  * `tabla`: Restringido estrictamente a `Inventario`, `Apartados`, `Gastos_Drops` o `Drops`.

  * `operacion`: Clasificado en `consultar` o `enviar`.

  * `filtro`: Criterio resumido de búsqueda.

* **`If` (Operador de bifurcación):** Separa las solicitudes de envío de correo (`operacion == "enviar"`) de las consultas de datos (`false`).

* **`HTTP Request` (Consulta Dinámica):** Ejecuta peticiones `GET` a la API REST de Airtable (`https://api.airtable.com/v0/appIilnQt4nicUeTR/{{$json.output.tabla}}`) autenticadas mediante *Bearer Token*.

* **`Operador` (`Chain LLM`):** Procesa los registros recuperados de Airtable y redacta respuestas claras en español con formato Markdown y montos en colones (`₡`), operando bajo reglas estrictas de cero alucinaciones.

### C. Rama de Notificaciones por Correo Electrónico

* **`HTTP Request1` (`GET Apartados`):** Obtiene los registros de clientes y prendas apartadas desde Airtable.

* **`Operador Correo` (`Chain LLM`):** Localiza al cliente solicitado y genera un objeto JSON (`correo`, `asunto`, `mensaje`). Si el cliente solo posee teléfono o usuario de red social, marca el correo como no disponible.

* **`Verificar Correo` (`If`):** Valida que el destinatario contenga `@` antes de intentar el envío.

* **`Send an Email` (`SMTP`):** Envía el correo electrónico utilizando credenciales SMTP autenticadas (Gmail App Passwords) y notifica el resultado en pantalla mediante los nodos **`Chat3`** (éxito/error SMTP) o **`Chat4`** (cliente sin correo registrado).

### D. Rama de Inteligencia Comercial (`AI Agent`)

* **Carga Paralela de Datos (`Inventario`, `Apartado`, `Gastos_Drops`, `Drops`):** Cuatro nodos `HTTP Request` (`GET`) que extraen simultáneamente la totalidad de las tablas en Airtable.

* **`Merge`:** Consolida las cuatro fuentes de información en una sola estructura de entrada.

* **`AI Agent` + `Simple Memory`:** Agente configurado con ejecución única (`Execute Once`) que analiza indicadores financieros, rotación de inventario, rentabilidad por *Drop* y riesgos de apartados vencidos, manteniendo contexto conversacional entre preguntas.

### E. Reglas de Seguridad y Control (*Guardrails*)

Para garantizar estabilidad y confiabilidad en entornos de evaluación, el sistema incorpora controles estrictos:

1. **Protección contra *Prompt Injection*:** Los prompts rechazan instrucciones que intenten alterar su identidad, revelar credenciales/API keys o responder temas ajenos a *Lizard Threads*.

2. **Modo Solo Lectura:** El asistente informa explícitamente que no tiene permisos para eliminar registros ni alterar precios sin autorización transaccional.

3. **Cero Alucinaciones:** Si una marca, talla o cliente no existe en Airtable, el sistema indica que no hay registros disponibles sin inventar cifras.

4. **Tolerancia a Fallos:** Los nodos críticos cuentan con manejo de errores (`Continue`) y validación previa de correos para evitar interrupciones en la interfaz de chat.

## 5. Modelo de Datos en Airtable

La base de datos (`Base ID: appIilnQt4nicUeTR`) está estructurada en cuatro tablas relacionales:

| Tabla | Descripción | Campos Principales | 
| ----- | ----- | ----- | 
| **`Inventario`** | Catálogo maestro de prendas, costos, estado y registro de ventas individuales. | `ID`, `Fecha_compra`, `Descripcion`, `Marca`, `Categoria`, `Estilo`, `Talla`, `Origen`, `Costo`, `Estado` (*Disponible, Vendida, Apartada, Perdida*), `Precio_venta`, `Costo_envio`, `Gastos_extra`, `Fecha_venta`, `Ganancia_real`, `Drop`, `Notas` | 
| **`Apartados`** | Control de reservas de clientes, abonos del 50%, fechas límite y saldos. | `ID_apartado`, `ID_prenda`, `Descripcion`, `Cliente`, `Canal`, `Contacto`, `Fecha_apartado`, `Precio_total`, `Monto_apartado`, `Fecha_limite`, `Estado_apartado` (*Activo, Completado, Vencido*), `Saldo_pendiente`, `Ingreso_retenido` | 
| **`Gastos_Drops`** | Registro detallado de egresos operativos asociados a cada lanzamiento. | `ID_gasto`, `Fecha`, `Drop`, `Categoria_gasto` (*Transporte, Empaque, Publicidad, Fotografía, Herramientas*), `Descripcion`, `Monto` | 
| **`Drops`** | Resumen financiero consolidado y cálculo de retorno de inversión por lote. | `Drop`, `Nombre`, `Fecha_lanzamiento`, `Estado_drop`, `Prendas_totales`, `Prendas_vendidas`, `Porcentaje_vendido`, `Inversion_planificada`, `Inversion_real`, `Ingresos`, `Ganancia_neta`, `ROI` | 

## 6. Stack Tecnológico

* **Orquestación y Automatización:** n8n (Self-hosted / n8n Cloud)

* **Modelos de Lenguaje (LLM):** Google Gemini (`gemini-3.5-flash-lite`)

* **Base de Datos en la Nube:** Airtable REST API

* **Mensajería Transaccional:** Protocolo SMTP (Gmail App Passwords)

* **Interfaz Conversacional:** n8n Native Chat Trigger

## 7. Guía Rápida de Instalación y Ejecución

1. **Importar el flujo:** En n8n, crear un nuevo *Workflow*, abrir el menú `•••` → **Import from File** y seleccionar `Proyecto_Final_Blindado.json`.

2. **Configurar Google Gemini:** Abrir cualquiera de los nodos `Google Gemini Chat Model`, crear una credencial con una API Key válida de **Google AI Studio** y asignarla a los 5 nodos de modelo del lienzo.

3. **Verificar Token de Airtable:** Confirmar que los 6 nodos `HTTP Request` incluyan el encabezado `Authorization: Bearer <AIRTABLE_PAT>` con `Send Query Parameters` desactivado.

4. **Configurar Correo (Opcional para pruebas de envío):** En el nodo `Send an Email`, vincular una credencial SMTP (ej. `smtp.gmail.com`, puerto `465`, SSL/TLS con Contraseña de Aplicación) y actualizar el campo `From Email`.

5. **Ejecutar:** Guardar (`Ctrl + S`), abrir el panel inferior **Open chat** y comenzar a interactuar con el asistente.

## 8. Uso Responsable y Ético de la Inteligencia Artificial

En el desarrollo de este proyecto, las herramientas de Inteligencia Artificial Generativa se emplearon exclusivamente como **instrumentos de apoyo técnico y aprendizaje**, y nunca como un mecanismo de copia automática sin criterio:

* **Comprensión de procesos y arquitectura:** Se utilizó la IA para analizar el flujo de datos entre nodos de n8n, comprender el comportamiento de las expresiones JSON y estructurar la separación entre consultas operativas (*LLM Chains*) y análisis complejos (*AI Agents*).
* **Asistencia en depuración y pruebas:** Sirvió como soporte para diagnosticar errores de integración con la API REST de Airtable y protocolos SMTP, así como para diseñar casos de prueba extremos (*edge cases*) y reglas de seguridad (*guardrails*).
* **Supervisión y validación humana:** Cada prompt, esquema de datos, conexión de nodos y cálculo financiero fue revisado, ajustado y validado manualmente por los integrantes del equipo frente a los registros reales del negocio, garantizando el dominio técnico total de la solución presentada.
* **Protección de privacidad y credenciales:** Se aplicaron buenas prácticas de seguridad evitando exponer llaves de API o contraseñas dentro de la documentación pública y restringiendo el acceso del asistente a modo de solo lectura sobre la base de datos.
