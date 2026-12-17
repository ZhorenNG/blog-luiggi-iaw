---
layout: post
title: "Cloud y Serverless: ejecutar código en la nube sin gestionar servidores"
subtitle: "Computación en la nube, FaaS, BaaS y arquitectura con funciones gestionadas"
date: 2026-12-16
author: "Luiggi Neyra"
categories: [IAW, Cloud]
tags: [cloud, serverless, faas, baas, aws-lambda, cloudflare-workers]
---

*Bloque 5 (Parte 1/3) · Computación en la nube, FaaS, BaaS y arquitectura con funciones gestionadas*

---

## 1. Introducción al tema

Hasta hace pocos años, desplegar una aplicación web implicaba comprar o alquilar un servidor físico o virtual, instalar el sistema operativo, configurar el servidor web, aplicar parches de seguridad y dimensionar recursos pensando en los picos máximos de tráfico. Este enfoque tradicional genera costes fijos incluso cuando nadie está utilizando la aplicación.

Dentro del **Cloud, Serverless** del proyecto, este primer artículo analiza cómo la computación en la nube y el modelo **serverless** transforman la forma en que ejecutamos aplicaciones modernas. A partir de esta base, veremos después cómo organizar y repartir las peticiones hacia nuestras funciones mediante un [Proxy Inverso y API Gateway (artículo de Dario Wallner)](URL_POST_DARIO) y cómo proteger cada recurso aplicando [Autenticación y Autorización (artículo de David Portillo)](URL_POST_DAVID).

---

## 2. Desarrollo técnico

### 2.1. ¿Qué es la computación en la nube?

La **computación en la nube (Cloud Computing)** es el suministro bajo demanda de recursos informáticos —servidores, almacenamiento, bases de datos, redes y software— a través de Internet con un modelo habitual de **pago por uso**. En lugar de comprar y mantener centros de datos propios, las organizaciones alquilan capacidad elástica a proveedores como AWS, Google Cloud, Microsoft Azure o Cloudflare.

Tradicionalmente se divide en tres modelos principales según el nivel de responsabilidad que asume el cliente:

* **IaaS (Infrastructure as a Service):** alquilas infraestructura básica (máquinas virtuales, discos y redes), pero administras el sistema operativo y las aplicaciones (ej. Amazon EC2).
* **PaaS (Platform as a Service):** el proveedor gestiona el sistema operativo y el entorno de ejecución; tú solo despliegas tu código y datos (ej. Heroku, Google App Engine).
* **SaaS (Software as a Service):** utilizas una aplicación completa lista para el usuario final (ej. Gmail, Microsoft 365).

### 2.2. ¿Qué significa *serverless* y por qué siguen existiendo servidores?

El término ***serverless* ("sin servidor")** no significa que el código se ejecute en el aire sin hardware físico. **Los servidores siguen existiendo** en los centros de datos del proveedor cloud, pero quedan completamente abstraídos y ocultos para el desarrollador o administrador de la aplicación.

El proveedor asume automáticamente:
1. El aprovisionamiento y mantenimiento del hardware y del sistema operativo.
2. Los parches de seguridad y la alta disponibilidad.
3. El **escalado automático** (incluso hasta cero instancias cuando no hay tráfico).
4. La facturación exacta por ejecución y recursos consumidos, en lugar de pagar por horas de servidor inactivo.

### 2.3. ¿Qué son FaaS y BaaS?

Una arquitectura *serverless* suele apoyarse en dos pilares complementarios:

* **FaaS (Function as a Service):** permite desplegar pequeñas funciones de código independientes que permanecen inactivas hasta que un **evento** (una petición HTTP, la subida de un archivo, un mensaje en una cola o un temporizador) las dispara. Se ejecutan, devuelven un resultado y liberan los recursos. Ejemplos: AWS Lambda, Cloudflare Workers, Azure Functions.
* **BaaS (Backend as a Service):** son servicios de backend completamente gestionados que sustituyen la necesidad de programar y mantener infraestructura auxiliar, como bases de datos, autenticación o almacenamiento de archivos. Ejemplos: Firebase, Supabase, Amazon DynamoDB, Amazon S3 o Auth0.

### 2.4. ¿Qué ofrecen AWS Lambda y Cloudflare Workers?

* **AWS Lambda:** es el servicio FaaS más consolidado del mercado. Ejecuta código en respuesta a eventos procedentes de más de 200 servicios de AWS (como Amazon S3, DynamoDB o API Gateway). Soporta múltiples lenguajes de forma nativa (Python, Node.js, Java, Go, C#, Ruby) e imágenes de contenedor personalizadas, y se ejecuta en regiones cloud tradicionales mediante entornos aislados (microVMs).
* **Cloudflare Workers:** adopta un enfoque de **computación en el borde (*edge computing*)**. En lugar de ejecutar funciones en una única región centralizada, despliega el código en más de 300 ubicaciones globales cercanas al usuario final utilizando aislados de JavaScript/WebAssembly (motor V8). Esto reduce drásticamente la latencia y elimina prácticamente los arranques en frío (*cold starts*). En su plan gratuito ofrece 100.000 peticiones diarias con hasta 10 ms de tiempo de CPU por invocación.

### 2.5. Ventajas y limitaciones del modelo *serverless*

**Ventajas principales:**
* **Ahorro de costes en cargas variables:** solo pagas por el tiempo real de ejecución; si no hay tráfico, el coste es cero.
* **Escalado elástico automático:** soporta picos repentinos ejecutando cientos de instancias en paralelo sin intervención manual.
* **Menor carga operativa:** elimina tareas rutinarias de parcheo del sistema operativo y gestión de máquinas.
* **Mayor velocidad de entrega:** los equipos se centran directamente en la lógica de negocio.

**Limitaciones a tener en cuenta:**
* ***Cold starts* (arranques en frío):** cuando una función lleva tiempo sin ejecutarse, el proveedor necesita inicializar un nuevo entorno, añadiendo una latencia extra en la primera petición.
* **Límites de ejecución y estado:** las funciones son *stateless* (sin estado persistente local) y tienen límites estrictos de duración máxima, memoria y tamaño de carga útil.
* ***Vendor lock-in* (dependencia del proveedor):** integrar profundamente disparadores y servicios BaaS de un proveedor dificulta migrar la arquitectura a otra nube.
* **Coste en cargas constantes 24/7:** para tráfico alto y continuo sin pausas, un servidor reservado o contenedor puede resultar más económico y predecible.
* **Depuración distribuida:** monitorizar y reproducir en local flujos con múltiples funciones y eventos es más complejo que depurar un servidor clásico.

---

## 3. Caso práctico y comparativa

### 3.1. Tabla comparativa: Servidor tradicional vs. Función gestionada (*Serverless* / FaaS)

| Criterio | Aplicación en servidor propio / VPS | Función gestionada (*Serverless* / FaaS) |
| :--- | :--- | :--- |
| **Gestión del SO y parches** | Responsabilidad total del administrador | Gestionado íntegramente por el proveedor cloud |
| **Modelo de facturación** | Cuota fija mensual o por hora activa (24/7) | Pago exacto por número de peticiones y tiempo de ejecución |
| **Escalado ante picos** | Manual o mediante grupos de autoescalado (lento) | Automático, granular y en paralelo; escala a cero en reposo |
| **Estado (*State*)** | Puede mantener sesiones y archivos en disco local | Sin estado (*stateless*); requiere BaaS externo (BD, S3) |
| **Latencia inicial** | Constante (el proceso siempre está encendido) | Posible *cold start* tras periodos de inactividad |
| **Duración de tareas** | Ilimitada (procesos largos en segundo plano) | Limitada por *timeout* máximo configurado |
| **Control de infraestructura** | Total (kernel, red, paquetes, puertos) | Reducido (solo código, memoria, variables y *timeout*) |

### 3.2. Documentación de un proveedor concreto: AWS Lambda

Para aterrizar el modelo en un servicio real, estas son las características técnicas oficiales más relevantes de **AWS Lambda**:

* **Memoria y CPU acopladas:** configurable entre **128 MB y 10.240 MB** (en incrementos de 1 MB). La potencia de CPU se asigna proporcionalmente a la memoria (a partir de ~1.769 MB equivale a 1 vCPU completo, llegando hasta 6 vCPUs al máximo).
* **Tiempo máximo de ejecución (*timeout*):** configurable por defecto en 3 segundos y ampliable hasta **900 segundos (15 minutos)** en ejecuciones estándar (pudiendo ampliarse a 30–90 minutos en configuraciones avanzadas de instancias gestionadas).
* **Almacenamiento efímero (`/tmp`):** entre 512 MB y 10.240 MB temporales durante la vida del entorno de ejecución.
* **Tamaño del paquete:** hasta 50 MB comprimido en `.zip` (250 MB descomprimido incluyendo capas) o hasta **10 GB** usando imágenes de contenedor.
* **Payload de invocación:** máximo 6 MB en invocaciones síncronas (por ejemplo, detrás de un API Gateway) y 1 MB en asíncronas.
* **Concurrencia:** 1.000 ejecuciones simultáneas por defecto a nivel de cuenta y región (ampliable).
* **Capa gratuita (*Always Free*):** incluye **1 millón de solicitudes gratuitas al mes** y 400.000 GB-segundos de tiempo de cómputo mensual.

### 3.3. Ejemplo práctico y justificación de elección

Imaginemos una **tienda online** que necesita generar facturas en PDF y redimensionar las fotografías que suben los vendedores a su catálogo. En lugar de mantener un servidor dedicado encendido las 24 horas esperando a que alguien suba una imagen, desplegamos una función en **AWS Lambda** conectada a un bucket de Amazon S3: cada vez que se sube una foto nueva, el evento dispara la función, genera las miniaturas, las guarda y se apaga en menos de 2 segundos.

**¿Cuándo elegiría el modelo *serverless*?**
Elegiría *serverless* en aplicaciones con **tráfico impredecible o intermitente** (picos puntuales como campañas de rebajas), **procesamiento orientado a eventos** (miniaturas, envío de correos, webhooks, generación de informes), prototipos rápidos (MVP) y microservicios ligeros. Por el contrario, lo descartaría para procesos continuos de larga duración (entrenamiento de modelos, renderizado pesado) o sistemas con tráfico constante y muy elevado donde un clúster de contenedores resulte más barato y sin latencia de arranque en frío.

> **Conexión con el siguiente artículo del equipo:** La función resuelve una tarea concreta, pero cuando nuestra aplicación crece necesitamos organizar y controlar cómo llegan las peticiones. Ahí es donde entra el [Proxy Inverso y API Gateway explicado por Dario Wallner](URL_POST_DARIO).

---

## 4. Diagrama y apoyo visual

<video autoplay loop muted playsinline style="width: 100%; height: auto; display: block; pointer-events: none; border-radius: 8px;">
  <source src="{{ '/assets/images/alumno_A.mp4' | relative_url }}" type="video/mp4">
</video>


*Flujo completo de una petición en arquitectura serverless: el cliente o evento activa el disparador cloud, este invoca bajo demanda la función FaaS, que interactúa con servicios BaaS para persistir datos y devuelve la respuesta en formato JSON.*

---

## 5. Vídeo de apoyo

* **Título:** *¿Qué es AWS Lambda? ¿Cómo funciona AWS Lambda? Para principiantes y en español*
* **Canal:** CodingMX
* **Duración:** **4:01 minutos**
* **Qué aporta y qué refuerza:** El vídeo refuerza de forma visual y sencilla el funcionamiento real de una plataforma FaaS concreta (AWS Lambda). Destaca tres ideas clave de este artículo: la ejecución paralela y automática ante cada evento sin gestionar servidores, el cálculo de costes basado únicamente en tiempo de ejecución y memoria (junto con la capa gratuita) y ejemplos prácticos reales de integración con servicios BaaS como S3, SNS y DynamoDB.

<div style="position: relative; padding-bottom: 56.25%; height: 0; overflow: hidden; max-width: 100%; margin: 1.5rem 0;">
  <iframe
    src="https://www.youtube.com/embed/1OHLtQHGM_k"
    title="¿Qué es AWS Lambda? ¿Cómo funciona AWS Lambda?"
    style="position: absolute; top: 0; left: 0; width: 100%; height: 100%; border: 0;"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
    allowfullscreen>
  </iframe>
</div>

*Si no carga el reproductor, puedes verlo aqui directamente [YouTube](https://www.youtube.com/watch?v=1OHLtQHGM_k).*
---

## 6. Referencias y artículos del equipo

### Documentación técnica oficial
* Amazon Web Services (AWS). *Lambda quotas and configuration limits*. Disponible en: [https://docs.aws.amazon.com/lambda/latest/dg/gettingstarted-limits.html](https://docs.aws.amazon.com/lambda/latest/dg/gettingstarted-limits.html)
* Cloudflare Docs. *Cloudflare Workers – Pricing & Limits*. Disponible en: [https://developers.cloudflare.com/workers/platform/pricing/](https://developers.cloudflare.com/workers/platform/pricing/)

### Blogs y artículos de divulgación técnica
* Cloudflare Learning Center. *¿Qué es la función como servicio (FaaS)?* Disponible en: [https://www.cloudflare.com/es-es/learning/serverless/glossary/function-as-a-service-faas/](https://www.cloudflare.com/es-es/learning/serverless/glossary/function-as-a-service-faas/)
* Figueroa, E. *Arquitecturas Serverless con AWS Lambda: Guía Práctica*. Disponible en: [https://blog.efigueroah.cloud/posts/serverless-con-lambda/](https://blog.efigueroah.cloud/posts/serverless-con-lambda/)

### Artículos del equipo (Grupo 5 — Bloque 5)
* **Parte 2 (Alumno B — Dario Wallner):** [Proxy Inverso y API Gateway](URL_POST_DARIO) — *Explica cómo enrutar, balancear y controlar el tráfico entrante antes de que llegue a nuestras funciones serverless o microservicios.*
* **Parte 3 (Alumno C — David Portillo):** [Autenticación y Autorización](URL_POST_DAVID) — *Detalla cómo verificar la identidad del usuario y sus permisos (JWT, OAuth 2.0 y OIDC) para proteger los endpoints expuestos.*