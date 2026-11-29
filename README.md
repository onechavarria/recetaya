# 💊 RecetaYa | Cloud Native EV3

Gestión de recetas médicas, usuarios, inventario y dispensaciones.

**Java 21 · Spring Boot 4.0 · MySQL 8.4 · H2 Console · Docker Swarm · GitHub Actions · AWS**

```mermaid
flowchart LR
    P[Postman / SigV4] --> G[Amazon API Gateway]
    G --> V[VPC Link / ALB interno]
    subgraph E[EC2 - Swarm manager]
        V --> U[Usuario :8081]
        V --> R[Receta :8082]
        V --> I[Inventario :8083]
        V --> D[Dispensación :8084]
        U --> MU[(MySQL usuario)]
        R --> MR[(MySQL receta)]
        I --> MI[(MySQL inventario)]
        D --> MD[(MySQL dispensación)]
        R --> U
        D --> U & R & I
    end
    R --> Q[Amazon SQS]
    Q --> L[AWS Lambda]
    L --> S[Amazon S3 privado]
    CI[GitHub Actions] --> E
    CI --> G & Q & L & S
```

## 1. Ejecución local

Un solo `docker-compose.yml` sirve para Compose y Swarm. Cada servicio tiene un MySQL, usuario, red privada y volumen propios. H2 en memoria queda como configuración predeterminada de Maven; Compose activa el perfil `mysql`.

```powershell
Copy-Item .env.example .env
# Editar .env: definir cinco contraseñas seguras distintas antes de iniciar.
docker compose up --build -d
docker compose ps
```

| Servicio | GET local | Consola H2 | JDBC URL MySQL | Usuario MySQL |
|---|---|---|---|---|
| Usuario | `localhost:8081/api/usuarios` | `localhost:8081/h2-console` | `jdbc:mysql://mysql-usuario:3306/usuariodb` | `recetaya_usuario` |
| Receta | `localhost:8082/api/recetas` | `localhost:8082/h2-console` | `jdbc:mysql://mysql-receta:3306/recetadb` | `recetaya_receta` |
| Inventario | `localhost:8083/api/inventarios` | `localhost:8083/h2-console` | `jdbc:mysql://mysql-inventario:3306/inventariodb` | `recetaya_inventario` |
| Dispensación | `localhost:8084/api/dispensaciones` | `localhost:8084/h2-console` | `jdbc:mysql://mysql-dispensacion:3306/dispensaciondb` | `recetaya_dispensacion` |

En H2 Console escribir manualmente **Driver Class** `com.mysql.cj.jdbc.Driver`, URL y usuario de la tabla, y contraseña del servicio. No utilizar `jdbc:h2:mem:...` para consultar MySQL. La consola es una interfaz JDBC, no una segunda base de datos sincronizada. Usar datos ficticios. No exponerla a Internet.

## 2. AWS Academy (configuración inicial)

1. En Learner Lab, usar una VPC con acceso saliente a Internet y dos subredes en distintas zonas para el ALB interno. Crear **una sola EC2** Amazon Linux 2023 x86_64, preferiblemente 8 GB de RAM o más si el presupuesto lo permite, con IPv4 pública para SSH. Asociar el perfil de instancia permitido por el laboratorio (p. ej. `LabInstanceProfile`) que pueda publicar en SQS. Configurar IMDSv2 con hop limit 2 para el SDK dentro del contenedor. No incluir claves AWS en imágenes.
2. Security groups: EC2 TCP 22 solo desde tu IP (el pipeline añade y retira temporalmente la IP del runner); TCP 8081–8084 **solo desde el SG del ALB**. SG del ALB: TCP 80 solo desde el SG del VPC Link. No publicar 3306 ni puertos de Swarm a Internet. El SG del VPC Link debe permitir salida al ALB y el del ALB salida hacia los cuatro puertos EC2. Conservar salida HTTPS para GHCR/SQS.
3. Instalar Docker y activar Swarm en la EC2. Reingresar por SSH después de agregar el usuario al grupo Docker:

```bash
sudo dnf install -y docker
sudo systemctl enable --now docker
sudo usermod -aG docker ec2-user
# Salir y volver a conectar por SSH.
docker swarm init --advertise-addr IP_PRIVADA_EC2
docker node ls
```

4. Crear un **Application Load Balancer interno** en las dos subredes. Crear cuatro target groups tipo Instance, HTTP, puerto 8081/8082/8083/8084, registrar la misma EC2 en cada uno y configurar health check GET con los endpoints de la tabla (HTTP 200). En el listener HTTP:80 crear una regla por recurso (por ejemplo `/api/usuarios` y `/api/usuarios/*` hacia usuario); repetir para recetas, inventarios y dispensaciones. Acción predeterminada: respuesta fija 404. Nunca enrutar `/h2-console`. Guardar el ARN del listener.
5. En Amazon API Gateway crear un **VPC Link para HTTP API**, seleccionar las subredes y SG del VPC Link y esperar estado AVAILABLE. Guardar ID. El pipeline crea la HTTP API, integración privada, stage `$default` y rutas protegidas con `AWS_IAM`. No se necesita Nginx.
6. Identificar el ARN del rol Lambda permitido (p. ej. `LabRole`): necesita confianza para Lambda, `sqs:ReceiveMessage`, `sqs:DeleteMessage`, `sqs:GetQueueAttributes`, `s3:PutObject` y opcionalmente permisos CloudWatch Logs. El usuario de Academy debe poder usar `iam:PassRole`, gestionar S3/SQS/Lambda/API Gateway y reglas SG. Confirmar disponibilidad de ALB/VPC Link e IAM en tu laboratorio antes del despliegue; no todos los permisos están garantizados.

## 3. GitHub Actions

Crear environment `academy` en Settings → Environments. Configurar:

| Variables | Secrets |
|---|---|
| `AWS_REGION`, `LAMBDA_ROLE_ARN` | `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN` |
| `SSH_HOST` (IP/DNS público), `SSH_USER` (`ec2-user`), `EC2_SG_ID` | `SSH_KEY` (PEM privado), `SSH_KNOWN_HOSTS` (línea de host verificada) |
| `VPC_LINK_ID`, `ALB_LISTENER_ARN` | `DB_ROOT_PASSWORD`, `DB_USUARIO_PASSWORD`, `DB_RECETA_PASSWORD`, `DB_INVENTARIO_PASSWORD`, `DB_DISPENSACION_PASSWORD` |

Verificar la huella SSH del servidor por un canal confiable antes de guardar known_hosts. No desactivar la verificación. Renovar las tres credenciales temporales cuando expire la sesión Academy. Mantener contraseñas de BD estables después del primer despliegue (los volúmenes MySQL no cambian usuarios automáticamente).

- Push a `feature/*`, `develop` y PR: compilación, pruebas Maven (incluida Lambda Java) y construcción de las cuatro imágenes.
- Push a `main`: además publica imágenes GHCR por SHA, provisiona SQS/S3/Lambda, despliega Swarm, configura API Gateway y comprueba endpoints con y sin firma AWS. El ALB, VPC, EC2 y VPC Link son prerrequisitos manuales.
- El runner usa SSH temporal /32; revisar y eliminar la regla si una cancelación impide la limpieza. El GITHUB_TOKEN se usa para GHCR; si el registro privado rechaza el pull, revisar permisos del paquete. No compartir credenciales en capturas.

## 4. Pruebas y evidencias

En Postman usar la URL HTTPS que aparece en el resumen del pipeline. Authorization → AWS Signature: AccessKey, SecretKey, Session Token de Academy, región y Service Name `execute-api`. El rol que firma requiere `execute-api:Invoke`. Sin firma debe responder 401/403; con firma válida, probar los cuatro GET.

Flujo de ejemplo (IDs devueltos por cada POST, datos ficticios):

- `POST /api/usuarios`: `{"nombre":"Medico Demo","email":"medico-demo@example.com","rol":"MEDICO","activo":true}`.
- `POST /api/recetas`: `{"medicoId":1,"medicamentoId":1,"sucursal":"Centro"}` (reemplazar ID médico).
- `POST /api/recetas/1/notificar`: devuelve HTTP 202 y `messageId` (reemplazar ID receta). SQS entrega a Lambda, que crea `recetas/1.json` en el bucket privado `recetaya-ACCOUNT-REGION`. Verificar el objeto S3; CloudWatch Logs es evidencia adicional, no dependencia del negocio. SQS puede entregar repetidos; la misma clave de S3 se sobrescribe. No equivale a una notificación clínica real.
- Para consultar H2 en AWS, cerrar Compose local y usar túnel SSH: `ssh -i clave.pem -L 8081:127.0.0.1:8081 -L 8082:127.0.0.1:8082 -L 8083:127.0.0.1:8083 -L 8084:127.0.0.1:8084 ec2-user@IP_EC2`. Abrir las consolas locales de la tabla. No usar el gateway para H2.

```bash
docker node ls
docker stack services recetaya
docker service scale recetaya_msvc-receta=3
docker service ps recetaya_msvc-receta
# Repetir GET concurrentes mediante Postman o curl firmado y comprobar respuestas.
docker service scale recetaya_msvc-receta=1
```

**Rúbrica:** IE1 Dockerfiles; IE2 Compose y endpoints; IE3 stack; IE4–6 Actions; IE7 Swarm; IE8–9 escalado y decisiones; IE10–14 Lambda/SQS/API Gateway/S3; IE15 flujo completo; IE16–17 video de 3–8 minutos con ambas voces. Con una sola EC2 hay un manager que ejecuta tareas, pero no un worker separado: IE7 queda parcialmente cubierto y no existe tolerancia a la caída del host. Para cumplirlo completamente se necesita otro nodo (o autorización explícita del docente para la alternativa). Las bases persisten en volúmenes de esa EC2, no ofrecen HA ni replicación. El escalado no garantiza consistencia transaccional distribuida.

Al terminar, eliminar recursos que no se necesiten (API, VPC Link, ALB, target groups, EC2, Lambda, SQS y S3 tras respaldar/vaciar sus objetos) para evitar consumir crédito. No borrar volúmenes con datos sin respaldo. El encargo pide varios enlaces de GitHub; confirmar si el profesor acepta el monorepo.

Proyecto académico · Duoc UC · JVY0101

### Lambda Java

`recetaya-lambda` es un módulo Maven independiente (sin servidor Spring Boot). Consume SQS con `RequestHandler<SQSEvent, Void>` y escribe el comprobante JSON en S3.

```powershell
cd recetaya-lambda
.\mvnw.cmd clean verify
```

Artefacto: `target/recetaya-lambda.jar`. Runtime AWS: `java21`; handler: `cl.recetaya.lambda.RecetaHandler::handleRequest`; variable `BUCKET`; memoria 512 MB; timeout 30 s. El pipeline publica el JAR y configura el trigger SQS. No requiere contenedor Compose ni puerto. Si falla el procesamiento, Lambda devuelve un error para que SQS reintente.
