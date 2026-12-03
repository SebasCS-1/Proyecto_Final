# Proyecto Final: Sistema Inteligente de Gestión para Tienda Virtual mediante IA y n8n



## Descripción General



El proyecto consiste en el desarrollo de un asistente inteligente para la gestión interna de una tienda virtual de ropa. El sistema permitirá consultar información del inventario, actualizar automáticamente la disponibilidad de productos, analizar ventas y ganancias, y generar recomendaciones comerciales mediante el uso de Inteligencia Artificial, Automatización y Procesamiento de Lenguaje Natural.



La solución estará orientada exclusivamente para uso interno de la administración de la tienda, permitiendo realizar consultas en lenguaje natural a través de una interfaz conversacional accesible desde Telegram o una aplicación web desarrollada en Streamlit.



El sistema utilizará una arquitectura híbrida basada en ***LLM Chains*** para las operaciones transaccionales y un ***Agente IA*** para los análisis estratégicos y recomendaciones comerciales.



\---



# Objetivo General



Desarrollar un asistente inteligente utilizando n8n que permita automatizar la gestión de inventario, ventas y análisis comercial de una tienda virtual mediante consultas en lenguaje natural, automatización de procesos y generación de recomendaciones para la toma de decisiones.



\---



# Objetivos Específicos



\- Consultar información detallada sobre productos almacenados en inventario.

\- Actualizar automáticamente la disponibilidad de productos según ventas y apartados realizados.

\- Registrar y controlar productos apartados.

\- Calcular ganancias brutas y netas considerando costos operativos.

\- Generar reportes automáticos de ventas y rendimiento comercial.

\- Proporcionar recomendaciones inteligentes para reposición y promoción de productos.

\- Facilitar la toma de decisiones mediante análisis automatizados.



\---



# Arquitectura General de la Solución



La solución utilizará una arquitectura híbrida donde cada tecnología se aplicará según el tipo de tarea que deba resolver.



## Componentes Principales

#### 

### Interfaz de Usuario



La interacción con el sistema podrá realizarse mediante:



\- Telegram Bot

\- Aplicación Web desarrollada en Streamlit



El usuario podrá comunicarse utilizando lenguaje natural.



\---



### n8n



n8n será el núcleo del sistema y tendrá las siguientes responsabilidades:



\- Recepción de consultas.

\- Orquestación de flujos.

\- Integración con Google Sheets.

\- Integración con modelos de Inteligencia Artificial.

\- Gestión de actualizaciones y consultas.



\---



### Clasificador de Intención (LLM Chain)



La primera etapa del procesamiento será un modelo LLM encargado de identificar la intención de la solicitud del usuario.



Ejemplos:



| Consulta del Usuario | Intención Detectada |

|----------------------|---------------------|

| ¿Cuántas blusas negras hay disponibles? | CONSULTA\_INVENTARIO |

| Aparta el vestido rojo talla M | APARTAR\_PRODUCTO |

| Registra una venta de dos jeans | REGISTRAR\_VENTA |

| ¿Cuál fue la ganancia de noviembre? | CONSULTA\_FINANCIERA |

| ¿Qué productos me recomiendas promocionar? | ANALISIS\_COMERCIAL |



Dependiendo de la intención identificada, el sistema enviará la solicitud a un flujo específico.



\---



# Módulos Basados en LLM Chains



Las operaciones del negocio seguirán flujos predefinidos para garantizar rapidez, exactitud y estabilidad.



## 1\. Consulta Inteligente de Inventario



Permite consultar:



\- Precio de productos.

\- Disponibilidad.

\- Tallas.

\- Colores.

\- Cantidades disponibles.

\- Estado de un producto.



Ejemplos:



\- ¿Cuántas unidades quedan del vestido azul?

\- ¿Cuál es el precio de la blusa negra talla M?

\- ¿Está disponible el pantalón beige?



\---



## 2\. Actualización Automática de Inventario



### Registro de Ventas



Cuando se registra una venta:



\- Se descuenta la cantidad vendida.

\- Se registra la transacción.

\- Se actualiza el inventario.



Ejemplo:



Usuario:



> Vendí una blusa negra talla M.



Respuesta:



> Venta registrada correctamente. El inventario pasó de 5 a 4 unidades.



\---



### Gestión de Apartados



Permite:



\- Apartar productos.

\- Liberar apartados.

\- Consultar artículos apartados.



Ejemplo:



Usuario:



> Aparta el vestido azul talla S.



Respuesta:



> Producto apartado exitosamente.



\---



## 3\. Análisis Financiero



El usuario podrá consultar:



\- Ganancias mensuales.

\- Ganancias netas.

\- Gastos operativos.

\- Promedio de ventas.

\- Rendimiento económico.



Los cálculos considerarán:



\- Precio de compra.

\- Precio de venta.

\- Lavandería.

\- Empaque.

\- Transporte.

\- Costos de envío.



Ejemplos:



\- ¿Cuál fue la ganancia de noviembre?

\- ¿Cuánto gasté en lavandería este mes?

\- ¿Cuál es el promedio mensual de ventas?



\---



## 4\. Generación de Reportes



El sistema podrá generar reportes automáticos sobre:



\- Ventas mensuales.

\- Ganancias netas.

\- Ganancias brutas.

\- Gasto operativo.

\- Inventario disponible.

\- Productos más vendidos.

\- Productos menos vendidos.



\---



# Módulo Basado en Agente IA



El Agente Inteligente estará destinado exclusivamente al análisis estratégico del negocio.



A diferencia de las operaciones transaccionales, el agente podrá consultar múltiples fuentes de información antes de generar una respuesta.



\---



## Herramientas Disponibles para el Agente



### Consulta de Inventario



Permite obtener información sobre:



\- Existencias.

\- Productos agotados.

\- Productos con stock bajo.

\- Disponibilidad por talla o color.



### Consulta de Ventas



Permite analizar:



\- Ventas históricas.

\- Tendencias.

\- Productos más vendidos.

\- Productos menos vendidos.



### Consulta de Gastos



Permite analizar:



\- Lavandería.

\- Empaque.

\- Transporte.

\- Envíos.

\- Gastos operativos.



### Indicadores Comerciales



Permite calcular:



\- Margen de ganancia.

\- Rentabilidad.

\- Rotación de inventario.

\- Rendimiento por categoría.



\---



# Recomendaciones Inteligentes de Venta



El Agente IA será capaz de generar recomendaciones basadas en información histórica.



## Reposición de Inventario



Ejemplo:



> Se recomienda reabastecer las blusas blancas talla M debido a que solamente queda una unidad disponible.



\---



## Recomendaciones de Promoción



Ejemplo:



> Se recomienda aplicar descuentos a los vestidos azules debido a su baja rotación durante los últimos 45 días.



\---



## Productos Más Rentables



Ejemplo:



> Los productos con mayor margen de ganancia este mes fueron los vestidos de temporada y las blusas premium.



\---



## Productos con Baja Demanda



Ejemplo:



> Existen cinco productos que no registran ventas durante los últimos dos meses.



\---



## Resumen Estratégico del Negocio



Ejemplo:



Usuario:



> Dame un resumen estratégico de mi negocio durante este mes.



Respuesta:



\- Ventas totales.

\- Ganancia neta.

\- Productos más exitosos.

\- Productos de baja rotación.

\- Recomendaciones para el siguiente mes.



\---



# Estructura de Datos



## Hoja 1: Inventario



| ID | Producto | Talla | Color | Costo | Precio Venta | Stock | Estado |

|----|-----------|--------|--------|--------|---------------|--------|---------|



\---



## Hoja 2: Ventas



| Fecha | Producto | Cantidad | Total Venta |

|--------|-----------|-----------|-------------|



\---



## Hoja 3: Apartados



| Fecha | Producto | Cliente | Estado |

|--------|-----------|----------|---------|



\---



## Hoja 4: Gastos



| Fecha | Tipo de Gasto | Monto |

|--------|----------------|--------|



Tipos de gasto:



\- Lavandería

\- Empaque

\- Transporte

\- Envíos

\- Otros



\---



# Tecnologías Utilizadas



## n8n



Responsable de la automatización, integración y gestión de flujos.



\---



## OpenAI o Gemini



Utilizados para:



\- Comprensión del lenguaje natural.

\- Clasificación de intenciones.

\- Generación de respuestas.

\- Análisis estratégico.

\- Recomendaciones inteligentes.



\---



## Google Sheets



Base de datos principal para:



\- Inventario

\- Ventas

\- Apartados

\- Gastos



\---



## Telegram o Streamlit



Interfaz de acceso al sistema.



## Telegram



\- Fácil implementación.

\- Accesible desde cualquier dispositivo.



## Streamlit



\- Interfaz web más profesional.

\- Posibilidad de mostrar gráficos y reportes visuales.



\---



# \# Diagrama General de Arquitectura



```text

&#x20;                         Usuario

&#x20;                            │

&#x20;                            ▼

&#x20;            	     Telegram / Streamlit

&#x20;                      	     │

&#x20;                            ▼

&#x20;                      n8n Chat Trigger

&#x20;                            │

&#x20;                            ▼

&#x20;           	    Clasificador (LLM Chain)

&#x20;                            │

&#x20;        ┌──────────────┴──────────────┐

&#x20;        │                             			│

&#x20;        ▼                             		▼



&#x20;  Operaciones                    	     Análisis

&#x20;Transaccionales                 	   Estratégico



&#x20;  (LLM Chains)                  	   (Agente IA)



&#x20;   Inventario                      	 Recomendaciones

&#x20;    Ventas                          	  Rentabilidad

&#x20;   Apartados                       	    Rotación

&#x20;    Finanzas                        	   Tendencias



&#x20;        │                             			│

&#x20;        └──────────────┬──────────────┘

&#x20;                           ▼

&#x20;                      Google Sheets

```



\---



# Beneficios Esperados



\- Automatización de procesos internos.

\- Reducción del tiempo de consulta y gestión.

\- Mejor control del inventario.

\- Mayor precisión en el seguimiento de ventas.

\- Análisis financiero automatizado.

\- Apoyo en la toma de decisiones.

\- Generación de recomendaciones basadas en datos reales.

\- Mejor aprovechamiento de la Inteligencia Artificial para gestión comercial.



\---



# Resultado Esperado



Al finalizar el proyecto, la tienda contará con un asistente inteligente capaz de gestionar inventario, registrar ventas, controlar apartados, calcular ganancias, generar reportes y proporcionar recomendaciones estratégicas mediante una arquitectura híbrida basada en LLM Chains y Agentes IA, accesible desde Telegram o una aplicación web desarrollada en Streamlit.

