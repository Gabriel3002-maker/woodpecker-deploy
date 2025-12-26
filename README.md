# Woodpecker-deploy

Despliegue de Woodpecker CI
Descripción del Archivo docker-compose
Este archivo configura un sistema completo de Woodpecker CI, una plataforma de integración continua ligera y de código abierto. Woodpecker está diseñado para ser simple, rápido y fácil de usar.

### Componentes Configurados

### Woodpecker Server (woodpecker-server)
1. Imagen: woodpeckerci/woodpecker-server:v3

2. Puerto: 8000 (accesible externamente)

3.Almacenamiento: Volumen persistente para datos del servidor

### Variables de entorno:

1. WOODPECKER_OPEN=true: Permite registro abierto

2. WOODPECKER_HOST=HOST_IP: Dirección del servidor (requiere configuración)

3. WOODPECKER_GITHUB=true: Habilita integración con GitHub

4.WOODPECKER_GITHUB_CLIENT=GITHUB_CLIENT: ID de cliente GitHub (requiere configuración)

5. WOODPECKER_GITHUB_SECRET=GITHUB_SECRET: Secreto GitHub (requiere configuración)

6. WOODPECKER_AGENT_SECRET=test: Secreto compartido con agentes

7. WOODPECKER_ADMIN=NAME_GITHUB: Usuario administrador

###  Woodpecker Agent (woodpecker-agent)
Imagen: woodpeckerci/woodpecker-agent:v3

Función: Ejecuta las pipelines de CI/CD

Dependencias: Requiere el servidor

Volúmenes:

Configuración del agente

Socket Docker para ejecutar contenedores

Variables de entorno:

WOODPECKER_SERVER: Conexión al servidor

WOODPECKER_AGENT_SECRET: Secreto compartido

###  Volúmenes Persistente
woodpecker-server-data: Almacena datos del servidor

woodpecker-agent-config: Configuración del agente

### Configuración Requerida
Antes de ejecutar, debes reemplazar:

1. HOST_IP: Dirección IP o dominio de tu servidor

2. GITHUB_CLIENT: ID de aplicación OAuth de GitHub

3. GITHUB_SECRET: Secreto de aplicación OAuth de GitHub

4. NAME_GITHUB: Nombre de usuario GitHub del administrador

###  Cómo Usar
Configurar aplicación GitHub OAuth:

1.Crear app en GitHub Developer Settings

Callback URL: http://HOST_IP:8000/authorize

###  Iniciar el sistema:

bash
docker-compose up -d
Acceder a la interfaz:

Abrir navegador en http://HOST_IP:8000

###  Flujo de Trabajo
Usuarios se autentican con GitHub

Woodpecker accede a repositorios autorizados

Cuando hay cambios (push, PR), ejecuta pipelines

El agente ejecuta trabajos en contenedores Docker

### Características Destacadas
✅ Integración nativa con GitHub

✅ Arquitectura server/agent separada

✅ Almacenamiento persistente

✅ Uso de Docker para aislamiento

✅ Configuración vía variables de entorno

### Consideraciones de Seguridad
⚠️ Este archivo usa secretos de prueba (test). En producción:

Cambiar WOODPECKER_AGENT_SECRET por un valor seguro

Usar secretos reales de GitHub OAuth

Considerar HTTPS/TLS

### Escalabilidad
Puedes agregar múltiples instancias de woodpecker-agent para manejar más trabajos en paralelo, todos conectándose al mismo servidor.

