# Bitácoras del laboratorio

## Laboratorio 2.1: Inspección de Arquitectura y Componentes de Kubernetes

### Objetivo

**El objetivo:** Inspeccionarás los componentes del Control Plane, rastrearás el ciclo de vida completo de un _Deployment_, validarás la asignación de IPs de red plana entre Pods y comprobarás la conectividad directa sin NAT.

### Verificación de requisitos

- **Minikube** v1.32+ (o **Kind** v0.20+) - clúster Kubernetes local
- **kubectl** CLI instalado y configurado
- **curl** para pruebas de conectividad HTTP

![requisitos](2.1.1.png)

### Paso 1: Inspeccionar los componentes del Control Plane

![paso1](2.1.2.png)

### Paso 2: Rastrear el ciclo de vida de un Deployment

[demo-deployment.yaml](02-laboratorio/demo-deployment.yaml)

![paso2-1](2.1.3.png)

![paso2-2](2.1.4.png)

### Paso 3: Validar la asignación de IPs y red plana de Pods

![paso3-1](2.1.5.png)

![paso3-2](2.1.6.png)

![paso3-3](2.1.7.png)

### Paso 4: Probar conectividad directa entre Pods (red plana))

![paso4-1](2.1.8.png)

![paso4-2](2.1.9.png)

### Paso 5: Inspeccionar ReplicaSets y Control de réplicas

![paso5-1](2.1.10.png)

![paso5-2](2.1.11.png)

---

## Laboratorio 2.2: Despliegue Multiservicios con Health Checks y Rolling Updates

### Objetivo

Crearás un **nuevo microservicio** (`inventory-service`) en Quarkus, lo desplegarás en Kubernetes junto a `catalog-service` (heredado de Unidad 1), e implementarás **Health Checks** para autorreparación y **Rolling Updates** sin tiempo de inactividad.

**Salida esperada:** Dos servicios (`catalog` e `inventory`) ejecutándose en Minikube con resiliencia infraestructural.

### Verificación de requisitos

- **Docker Engine** v24+ o **Podman** v4.5+
- **Minikube** v1.32+ (o **Kind** v0.20+)
- **kubectl** CLI instalado y configurado
- **Java OpenJDK** 25
- **Apache Maven** 3.9+

![requisitos2](2.2.1.png)

### Iniciar Minikube

![minikube](2.2.2.png)

### Paso 1: Heredar `catalog-service` de Laboratorio 1.3

![paso1-1](2.2.3.png)

![paso1-2](2.2.4.png)

### Paso 2: Crear nuevo `inventory-service` desde Maven

![paso2-1](2.2.5.1.png)
![paso2-2](2.2.5.2.png)

### Paso 3: Implementar Endpoint REST en `inventory-service`

[InventoryResource.java](02-laboratorio\proyecto-base-unidad-02\inventory-service\src\main\java\com\ecom\inventory\InventoryResource.java)

[application.properties](02-laboratorio\proyecto-base-unidad-02\inventory-service\src\main\resources\application.properties)

![paso3-1](2.2.6.1.png)
![paso3-2](2.2.6.2.png)
![paso3-3](2.2.6.3.png)

### Paso 4: Crear Dockerfile

[Dockerfile](02-laboratorio\proyecto-base-unidad-02\inventory-service\Dockerfile)

![paso4-1](2.2.7.png)

![paso4-2](2.2.8.png)

![paso4-3](2.2.9.png)

### Paso 5: Crear Manifiestos YAML con Health Probes

![paso5-1](2.2.10.png)

[deployment-service.yaml](02-laboratorio\proyecto-base-unidad-02\inventory-service\k8s\deployment-service.yaml)

![paso5-2](2.2.11.png)

![paso5-3](2.2.12.png)

![paso5-4](2.2.13.png)

![paso5-5](2.2.14.png)

![paso5-6](2.2.15.png)

![paso5-7](2.2.16.png)

### Paso 6: Validar Health Checks

![paso6-1](2.2.17.1.png)
![paso6-2](2.2.17.2.png)

![paso6-3](2.2.18.png)

![paso6-4](2.2.19.png)

![paso6-5](2.2.20.png)

### Paso 7: Demostrar Autorreparación (Self-Healing)

![paso7-1](2.2.21.png)

![paso7-2](2.2.22.png)

![paso7-3](2.2.23.png)

![paso7-4](2.2.24.png)

### Paso 8: Demostrar Rolling Update sin downtime

[InventoryResource.java](02-laboratorio\proyecto-base-unidad-02\inventory-service\src\main\java\com\ecom\inventory\InventoryResource.java)

![paso8-1](2.2.25.1.png)
![paso8-2](2.2.25.2.png)

![paso8-3](2.2.26.png)

![paso8-4](2.2.27.png)

![paso8-5](2.2.28.png)

![paso8-6](2.2.29.png)

![paso8-7](2.2.30.png)

![paso8-8](2.2.31.png)

![paso8-9](2.2.32.png)

![paso8-10](2.2.33.png)

![paso8-11](2.2.34.png)

![paso8-12](2.2.35.png)

![paso8-13](2.2.36.png)

![paso8-14](2.2.37.png)

![paso8-15](2.2.38.png)

![paso8-16](2.2.39.png)

### Paso 9: Rollback a versión anterior

![paso9-1](2.2.40.png)

![paso9-2](2.2.41.png)

![paso9-3](2.2.42.png)

---

## Laboratorio 2.3: Configuración Externa y Escalamiento Automático

### Objetivo

Externalizarás configuración e implementarás escalamiento automático en la plataforma e-commerce, demostrando competencia completa en orquestación Kubernetes con alta disponibilidad.

### Verificación de requisitos

- **Minikube** v1.32+ (o **Kind** v0.20+)
- **kubectl** CLI instalado y configurado
- El `inventory-service` desplegado (del Laboratorio 2.2)
- Acceso desde el clúster al registro de imágenes para descargar **BusyBox**, usado como generador de carga

![requisitos](2.3.1.png)

### Iniciar Minikube

![minikube](2.3.2.png)

### Paso 0: Punto de partida

![paso0](2.3.3.png)

### Paso 1: Crear ConfigMap y Secret para externalizar configuración

[config-secrets.yaml](02-laboratorio\proyecto-base-unidad-02\inventory-service\k8s\config-secrets.yaml)

![paso1-1](2.3.4.png)

![paso1-2](2.3.5.png)

![paso1-3](2.3.6.png

### Paso 2: Actualizar Deployment para inyectar ConfigMap y Secret)

[deployment-service.yaml](02-laboratorio\proyecto-base-unidad-02\inventory-service\k8s\deployment-service.yaml)

![paso2-1](2.3.7.png)

![paso2-2](2.3.8.png)

### Paso 3: Verificar inyección de variables

![paso3](2.3.9.png)

### Paso 4: Habilitar Metrics Server para HPA

![paso4-1](2.3.10.png)

![paso4-2](2.3.11.png)

![paso4-3](2.3.12.png)

### Paso 5: Configurar Horizontal Pod Autoscaler (HPA)

[hpa.yaml](02-laboratorio\proyecto-base-unidad-02\inventory-service\k8s\hpa.yaml)

![paso5-1](2.3.13.png)

![paso5-2](2.3.14.png)

### Paso 6: Generar carga y observar escalamiento automático

[load-generator.yaml](02-laboratorio\proyecto-base-unidad-02\inventory-service\k8s\load-generator.yaml)

![paso6-1](2.3.15.png)

![paso6-2](2.3.16.png)

![paso6-3](2.3.17.png)

![paso6-4](2.3.18.png)

![paso6-5](2.3.19.png)