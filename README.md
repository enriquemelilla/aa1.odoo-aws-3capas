# AA1 — Despliegue de Odoo 19 en AWS Academy

**Repositorio de GitHub de la AA1**  
[https://github.com/enriquemelilla/aa1.odoo-aws-3capas](https://github.com/enriquemelilla/aa1.odoo-aws-3capas)

## Fase 1. Análisis, diseño y documentación

### 2. Comparación de arquitecturas

| Arquitectura | Cómo se organiza | Ventajas | Inconvenientes |
|---|---|---|---|
| Monolito en un único servidor | Odoo, PostgreSQL y el almacenamiento de los archivos se alojan en la misma máquina. | Es sencillo de desplegar y requiere menos recursos de infraestructura. | Si falla esa máquina, se pierde el acceso a la aplicación. Odoo y PostgreSQL también comparten CPU y memoria, lo que dificulta ampliar cada parte por separado. |
| Dos capas | La aplicación Odoo se ejecuta en una capa y PostgreSQL se aloja en otra. | Permite administrar y dimensionar la aplicación y la base de datos por separado. También permite restringir el acceso a PostgreSQL desde la red. | Si solo hay un servidor de aplicación, su caída deja Odoo inaccesible. Separar la base de datos añade configuración de red y otro recurso que administrar. |
| Tres capas | Un ALB público recibe las peticiones. Las EC2 privadas ejecutan Odoo y una capa de datos privada aloja PostgreSQL en RDS Multi-AZ. EFS proporciona almacenamiento compartido a las EC2. | El ALB reparte el tráfico entre las instancias sanas. El Auto Scaling Group puede reemplazar instancias y aumentar la capacidad. RDS puede conmutar a la instancia en espera si falla la principal. | Hay más recursos que configurar y mantener, con un coste superior. En este diseño, las dos subredes de aplicación dependen del NAT Gateway de la zona A para salir a Internet. |

La arquitectura de tres capas permite publicar Odoo a través del balanceador y mantener la aplicación y la base de datos en redes privadas. Si una EC2 de Odoo falla, el balanceador puede seguir enviando peticiones a otra instancia sana mientras el Auto Scaling Group lanza un reemplazo.

### 3. Componentes de la arquitectura

| Componente | Función en el despliegue |
|---|---|
| VPC | Es la red virtual del proyecto. Usa el bloque `10.100.0.0/16` y contiene las seis subredes. |
| Zonas de disponibilidad | Permiten distribuir la infraestructura entre dos zonas de la misma región. Cada zona tiene una subred pública, una de aplicación y una de datos. |
| Subredes públicas | Alojan el ALB público. La subred pública de la zona A también aloja el bastion y el NAT Gateway. Sus tablas de rutas tienen salida hacia el Internet Gateway. |
| Subredes privadas de aplicación | Alojan las EC2 de Odoo sin IP pública y los puntos de montaje de EFS. Las EC2 usan el NAT Gateway cuando necesitan salir a Internet. |
| Subredes privadas de datos | Alojan RDS PostgreSQL. Su tabla de rutas contiene únicamente la ruta local de la VPC. |
| Internet Gateway (IGW) | Conecta la VPC con Internet. La tabla de rutas pública lo usa como destino de la ruta por defecto. |
| NAT Gateway | Permite que las EC2 privadas inicien conexiones hacia Internet para instalar paquetes o descargar la imagen de Odoo. En este diseño hay uno en la subred pública de la zona A. |
| Bastion | Es una instancia EC2 pública desde la que el administrador puede acceder por SSH a las EC2 privadas de Odoo usando sus direcciones IP privadas. |
| Application Load Balancer (ALB) | Recibe las peticiones web de los usuarios por HTTP en el puerto `80` y las reenvía a los destinos sanos. |
| Target Group | Registra las instancias a las que el ALB puede enviar tráfico. Comprueba su estado mediante peticiones HTTP a `/web/login`. |
| Launch Template | Define cómo se crea cada EC2 del grupo, incluyendo la imagen de Ubuntu, el tipo de instancia, el grupo de seguridad y el script de arranque. |
| Auto Scaling Group (ASG) | Mantiene la capacidad deseada, reemplaza instancias que fallan y ajusta la capacidad según la política de escalado. Abarca las dos subredes privadas de aplicación. |
| EC2 con Docker | Ejecuta el contenedor de Odoo 19. Cada instancia se conecta a PostgreSQL en RDS y monta el almacenamiento compartido de EFS. |
| Amazon EFS | Guarda los archivos compartidos de Odoo, como los adjuntos y las sesiones. Tiene un punto de montaje en cada zona de aplicación. |
| Amazon RDS PostgreSQL Multi-AZ | Aloja la base de datos en una instancia principal y mantiene otra en espera en una zona distinta. Si se produce una conmutación, Odoo sigue utilizando el mismo endpoint de RDS. |
| Grupos de seguridad | Controlan qué conexiones acepta cada recurso. Por ejemplo, las EC2 aceptan HTTP desde el grupo del ALB y RDS acepta PostgreSQL desde el grupo de las EC2 de Odoo. |


### 4. Diagrama de la arquitectura

El diagrama muestra el despliegue de Odoo 19 en AWS, distribuido en tres capas y dos zonas de disponibilidad. Representa el acceso web a través del ALB, el acceso SSH mediante el bastion y la salida a Internet de las instancias privadas a través del NAT Gateway. También muestra la conexión de Odoo con EFS y RDS PostgreSQL Multi-AZ.

![Diagrama de la arquitectura de Odoo 19 en AWS][def]

[Ver el diagrama en tamaño completo (PNG)][def]




### 5. Plan de direccionamiento y rutas

La red del proyecto se organiza en una VPC llamada `odoo-vpc` con el bloque IPv4 `10.100.0.0/16`. En cada zona de disponibilidad hay una subred pública, una subred privada de aplicación y una subred privada de datos. Las etiquetas AZ A y AZ B representan las dos zonas que se seleccionarán en el laboratorio de AWS Academy.

| Subred | Zona | CIDR | Recursos previstos |
|---|---|---|---|
| `odoo-public-a` | AZ A | `10.100.1.0/24` | ALB público, bastion y NAT Gateway con IP elástica |
| `odoo-public-b` | AZ B | `10.100.2.0/24` | ALB público |
| `odoo-app-a` | AZ A | `10.100.3.0/24` | EC2 de Odoo y punto de montaje de EFS |
| `odoo-app-b` | AZ B | `10.100.4.0/24` | EC2 de Odoo y punto de montaje de EFS |
| `odoo-data-a` | AZ A | `10.100.5.0/24` | RDS PostgreSQL, instancia principal en el esquema inicial |
| `odoo-data-b` | AZ B | `10.100.6.0/24` | RDS PostgreSQL, instancia en espera en el esquema inicial |

El mismo balanceador usa las dos subredes públicas. Las EC2 de las dos subredes de aplicación pertenecen al mismo Auto Scaling Group y montan el mismo sistema de archivos EFS.

| Tabla de rutas | Subredes asociadas | Ruta local | Ruta por defecto |
|---|---|---|---|
| `odoo-rt-public` | `odoo-public-a` y `odoo-public-b` | `10.100.0.0/16 → local` | `0.0.0.0/0 → Internet Gateway` |
| `odoo-rt-app` | `odoo-app-a` y `odoo-app-b` | `10.100.0.0/16 → local` | `0.0.0.0/0 → NAT Gateway de la AZ A` |
| `odoo-rt-data` | `odoo-data-a` y `odoo-data-b` | `10.100.0.0/16 → local` | Sin ruta por defecto |

- **Acceso web.** Los usuarios abren el DNS del ALB público por HTTP. El ALB reenvía las peticiones a las EC2 de Odoo que pasan la comprobación de salud.
- **Administración.** El administrador entra por SSH al bastion. Desde ahí se conecta a la IP privada de una EC2 de Odoo mediante la ruta local de la VPC.
- **Salida a Internet.** Las EC2 de Odoo de ambas zonas usan el NAT Gateway de la AZ A para instalar paquetes y descargar la imagen Docker. El NAT Gateway sale a Internet a través del Internet Gateway.
- **Capa de datos.** Las subredes de PostgreSQL tienen únicamente la ruta local de la VPC.

### Grupos de seguridad

La tabla indica las reglas de entrada de cada recurso. En las conexiones internas se usa como origen el grupo de seguridad del recurso que inicia la conexión.

| Grupo de seguridad | Recurso | Protocolo y puerto | Origen | Justificación |
|---|---|---|---|---|
| `SG-ALB` | ALB público | TCP `80` | `0.0.0.0/0` | Permite el acceso HTTP de los usuarios desde Internet. |
| `SG-Bastion` | EC2 bastion | TCP `22` | IP pública del administrador con máscara `/32` | Limita el acceso SSH al bastion a la dirección del administrador. |
| `SG-EC2` | EC2 privadas de Odoo | TCP `80` | `SG-ALB` | Permite que el ALB reenvíe peticiones a Odoo y compruebe su salud en `/web/login`. |
| `SG-EC2` | EC2 privadas de Odoo | TCP `22` | `SG-Bastion` | Permite administrar por SSH las instancias privadas a través del bastion. |
| `SG-EFS` | Puntos de montaje de EFS | TCP `2049` | `SG-EC2` | Permite que las EC2 de Odoo monten el almacenamiento compartido mediante NFS. |
| `SG-Postgres` | RDS PostgreSQL | TCP `5432` | `SG-EC2` | Permite que las EC2 de Odoo se conecten a PostgreSQL. |

El Launch Template asigna `SG-EC2` a las instancias nuevas del Auto Scaling Group. Si una instancia se sustituye y cambia su IP privada, la nueva instancia hereda los mismos permisos de red.

### 6. Persistencia de los datos de Odoo

Las instancias EC2 de Odoo pueden ser reemplazadas por el Auto Scaling Group. Por ejemplo, si una instancia falla, el grupo lanza otra en su lugar. La nueva instancia arranca el contenedor de Odoo y se conecta a los mismos servicios de datos que utilizaba la anterior.

| Servicio | Qué guarda | Qué pasa si se reemplaza una EC2 |
|---|---|---|
| RDS PostgreSQL | Los registros de Odoo, como usuarios, clientes, facturas y configuración. | La nueva instancia se conecta al mismo endpoint de RDS y sigue trabajando con la misma base de datos. |
| Amazon EFS | Los archivos del directorio de datos de Odoo, como los adjuntos del filestore y las sesiones. | La nueva instancia monta el mismo EFS y puede acceder a los archivos que utilizaba la anterior. |

Un archivo guardado únicamente en el contenedor puede perderse al sustituir ese contenedor. Un archivo guardado únicamente en el disco local de una EC2 queda ligado a esa instancia y las otras EC2 tampoco pueden compartirlo mediante ese disco.

Por ejemplo, al adjuntar un PDF a una factura, PostgreSQL guarda la factura y la referencia al adjunto, mientras que EFS guarda el archivo. Si el balanceador envía después la petición a otra EC2, esa instancia puede consultar la factura en RDS y recuperar el PDF desde EFS.

### 7. Estimación del coste mensual

La estimación se ha realizado con AWS Pricing Calculator para la región **[región]**. El escenario considera **730 horas al mes**, dos instancias Odoo, un bastion, RDS PostgreSQL Multi-AZ, un EFS regional, un ALB y un NAT Gateway.

Para el dimensionamiento se han supuesto **[GB de EBS]**, **[GB de RDS]**, **[GB en EFS]** y **[tráfico mensual previsto]**.

| Servicio | Coste mensual estimado |
|---|---:|
| EC2 y volúmenes EBS | 33,57 USD |
| EC2 y volúmenes EBS (Bastión) | 33,57 USD |
| RDS PostgreSQL Multi-AZ | 71,03 USD |
| EFS | 1,5 USD |
| Application Load Balancer | 17,60 USD |
| NAT Gateway y direcciones IPv4 públicas | 162,47 USD |
| **Total mensual** | **294,40 USD** |
![Diagrama de la arquitectura de Odoo 19 en AWS][def3]
[Consultar la estimación en AWS Pricing Calculator][def2]

## Fase 2. Red y seguridad

### 1. Creación de la VPC

Creé la VPC `odoo-vpc` con el bloque IPv4 `10.100.0.0/16`. En la configuración de la VPC activé la resolución DNS y los nombres de host DNS para poder usar el nombre DNS de EFS más adelante.

![VPC odoo-vpc y mapa de recursos](evidencias/fase2/F2_01_redes.jpg)

[Ver evidencia 1 · VPC y mapa de recursos](evidencias/fase2/F2_01_redes.jpg)

### 2. Creación de las seis subredes

Distribuí las seis subredes en dos zonas de disponibilidad. Cada zona tiene una subred pública, una privada de aplicación y una privada de datos. Activé la asignación automática de IPv4 pública en las dos subredes públicas.

| Capa | Zona A | Zona B |
|---|---|---|
| Pública | `odoo-public-a` · `10.100.1.0/24` | `odoo-public-b` · `10.100.2.0/24` |
| Aplicación | `odoo-app-a` · `10.100.3.0/24` | `odoo-app-b` · `10.100.4.0/24` |
| Datos | `odoo-data-a` · `10.100.5.0/24` | `odoo-data-b` · `10.100.6.0/24` |

![Listado de las seis subredes con sus CIDR y zonas](evidencias/fase2/F2_02_subredes.jpg)

[Ver evidencia 2 · Subredes](evidencias/fase2/F2_02_subredes.jpg)

### 3. Creación y asociación del Internet Gateway

Creé el Internet Gateway `odoo-igw` y lo asocié a `odoo-vpc`. Después lo utilicé como destino de la ruta por defecto en la tabla de las subredes públicas.

![Internet Gateway asociado a odoo-vpc](evidencias/fase2/F2_03_internet_gateway.jpg)

[Ver evidencia 3 · Internet Gateway](evidencias/fase2/F2_03_internet_gateway.jpg)

### 4. Creación del NAT Gateway

Creé un NAT Gateway público, `odoo-nat-a`, en `odoo-public-a` y le asigné una IP elástica. Las dos subredes privadas de aplicación usan este NAT para que las instancias de Odoo puedan descargar paquetes y la imagen Docker.

![NAT Gateway público en la subred odoo-public-a](evidencias/fase2/F2_04_nat_gateway.jpg)

[Ver evidencia 4 · NAT Gateway](evidencias/fase2/F2_04_nat_gateway.jpg)

### 5. Configuración de las tablas de rutas

Asocié explícitamente cada pareja de subredes a su tabla de rutas. Las tres tablas conservan la ruta local `10.100.0.0/16`.

| Tabla | Subredes asociadas | Ruta por defecto |
|---|---|---|
| `odoo-rt-public` | `odoo-public-a` y `odoo-public-b` | `0.0.0.0/0` hacia `odoo-igw` |
| `odoo-rt-app` | `odoo-app-a` y `odoo-app-b` | `0.0.0.0/0` hacia `odoo-nat-a` |
| `odoo-rt-data` | `odoo-data-a` y `odoo-data-b` | Sin ruta por defecto. Solo la ruta local. |

![Tablas de rutas de la VPC](evidencias/fase2/F2_05_router_tables.jpg)

[Ver evidencia 5 · Tablas de rutas](evidencias/fase2/F2_05_router_tables.jpg)

### 6. Creación de los grupos de seguridad

Creé cinco grupos en `odoo-vpc`. La tabla recoge las **reglas de entrada** y el origen permitido para cada conexión.

| Grupo | Puerto TCP | Origen | Uso |
|---|---:|---|---|
| `SG-ALB` | `80` | `0.0.0.0/0` | Acceso web de los usuarios al balanceador. |
| `SG-Bastion` | `22` | Mi IPv4 pública `/32` | Acceso SSH desde mi equipo al bastion. |
| `SG-EC2` | `80` | `SG-ALB` | Peticiones web y comprobaciones de salud del balanceador. |
| `SG-EC2` | `22` | `SG-Bastion` | Acceso SSH desde el bastion a las EC2 privadas. |
| `SG-EFS` | `2049` | `SG-EC2` | Montaje del almacenamiento compartido mediante NFS. |
| `SG-Postgres` | `5432` | `SG-EC2` | Conexión de Odoo a PostgreSQL. |

#### 6.1. SG-ALB

![Regla HTTP del grupo SG-ALB](evidencias/fase2/F2_6_SG-ALB.jpg)

[Ver evidencia 6.1 · SG-ALB](evidencias/fase2/F2_6_SG-ALB.jpg)

#### 6.2. SG-Bastion

![Regla SSH del grupo SG-Bastion](evidencias/fase2/f2_6_SG-BASTION.jpg)

[Ver evidencia 6.2 · SG-Bastion](evidencias/fase2/f2_6_SG-BASTION.jpg)

#### 6.3. SG-EC2

![Reglas HTTP y SSH del grupo SG-EC2](evidencias/fase2/F2_6_SG-EC2.jpg)

[Ver evidencia 6.3 · SG-EC2](evidencias/fase2/F2_6_SG-EC2.jpg)

#### 6.4. SG-EFS

![Regla NFS del grupo SG-EFS](evidencias/fase2/F2_6_SG-EFS.jpg)

[Ver evidencia 6.4 · SG-EFS](evidencias/fase2/F2_6_SG-EFS.jpg)

#### 6.5. SG-Postgres

![Regla PostgreSQL del grupo SG-Postgres](evidencias/fase2/F2_6_SG-Postgres.jpg)

[Ver evidencia 6.5 · SG-Postgres](evidencias/fase2/F2_6_SG-Postgres.jpg)

### 7. Lanzamiento del bastion y prueba de acceso SSH

Lancé `odoo-bastion` en `odoo-public-a` con una IPv4 pública y el grupo `SG-Bastion`. Me conecté por SSH desde mi equipo con el usuario `ec2-user` y comprobé la sesión con `whoami` y `hostname`.

![Sesión SSH abierta en el bastion](evidencias/fase2/F2_6_Ssh-Bastion.jpg)

[Ver evidencia 7 · Conexión SSH al bastion](evidencias/fase2/F2_6_Ssh-Bastion.jpg)

## Fase 3. Capa de datos y primera instancia de Odoo

### 1. Grupo de subredes de RDS

Creé `odoo-db-subnet-group` en `odoo-vpc` con las dos subredes privadas de datos, `odoo-data-a` y `odoo-data-b`, una en cada zona de disponibilidad.

[![Grupo de subredes de RDS](evidencias/fase3/F3_01_db_subnet_group.jpg)](evidencias/fase3/F3_01_db_subnet_group.jpg)

### 2. Instancia RDS PostgreSQL

Creé la instancia `odoo-postgres` en el grupo de subredes de datos. Configuré el acceso privado mediante `SG-Postgres` y el puerto `5432`. La primera captura muestra el estado de la instancia y su configuración Multi-AZ. La segunda recoge la configuración de red y seguridad.

[![Estado y configuración Multi-AZ de RDS](evidencias/fase3/F3_02_rds_multi_az.jpg)](evidencias/fase3/F3_02_rds_multi_az.jpg)

[![Configuración de red privada de RDS](evidencias/fase3/F3_02_rds_red_privada.jpg)](evidencias/fase3/F3_02_rds_red_privada.jpg)

### 3. Sistema de archivos EFS

Creé un EFS regional para compartir los datos de Odoo entre las instancias. Los puntos de montaje quedaron disponibles en `odoo-app-a` (`10.100.3.0/24`) y `odoo-app-b` (`10.100.4.0/24`), ambos con `SG-EFS`.

[![Puntos de montaje de EFS en las subredes de aplicación](evidencias/fase3/F3_03_efs_puntos_montaje.jpg)](evidencias/fase3/F3_03_efs_puntos_montaje.jpg)

### 4. Preparación del script de inicialización

Adapté el script 01 del profesor con el endpoint de RDS, el nombre DNS de EFS y los datos de conexión a PostgreSQL. El script monta EFS e instala las tablas de Odoo 19 en la base `odoo`. Guardé la copia con los valores reales fuera del repositorio.

### 5. Lanzamiento de la primera instancia privada de Odoo

Lancé `odoo-app-01` con Ubuntu Server 24.04 LTS en `odoo-app-a`, con `SG-EC2` y sin IPv4 pública. Cargué el script 01 como `User data` para inicializar Odoo.

[![Primera instancia EC2 privada de Odoo](evidencias/fase3/F3_05_ec2_odoo_privada.jpg)](evidencias/fase3/F3_05_ec2_odoo_privada.jpg)

### 6. Acceso por bastion y comprobaciones

Accedí por SSH a `odoo-app-01` a través del bastion. Durante la primera ejecución, el script se detuvo porque faltaba la base inicial `odoo`. Creé la base con `psql` desde la EC2 y retomé la instalación con EFS ya montado. La extracción de la imagen Docker también falló en el primer intento y se completó al repetir la descarga.

[![Conexión SSH a la instancia privada a través del bastion](evidencias/fase3/F3_6_coneccion_ssh_odoo1_bastion.jpg)](evidencias/fase3/F3_6_coneccion_ssh_odoo1_bastion.jpg)

[![Comprobaciones finales de Odoo y EFS, parte 1](evidencias/fase3/F3_6_comprobaciones_ejercicio_punto6_1.jpg)](evidencias/fase3/F3_6_comprobaciones_ejercicio_punto6_1.jpg)

[![Comprobaciones finales de Odoo y EFS, parte 2](evidencias/fase3/F3_6_comprobaciones_ejercicio_punto6_2.jpg)](evidencias/fase3/F3_6_comprobaciones_ejercicio_punto6_2.jpg)

**Evidencias de la resolución de incidencias**

- [Captura 1](evidencias/fase3/F3_lio_solucionado_1.jpg)
- [Captura 2](evidencias/fase3/F3_lio_solucionado_2.jpg)
- [Captura 3](evidencias/fase3/F3_lio_solucionado_3.jpg)

## Fase 4. Balanceo, escalado y pruebas de alta disponibilidad

### 1. Plantilla de lanzamiento

Creé `odoo-launch-template` para lanzar las instancias privadas de Odoo. La plantilla usa Ubuntu Server 24.04 LTS y el script 02 como `User data`. El script monta el EFS compartido y arranca Odoo con la base PostgreSQL inicializada en la fase 3.

[![Plantilla de lanzamiento de las instancias de Odoo](evidencias/fase4/F4_01_launch_template.jpg)](evidencias/fase4/F4_01_launch_template.jpg)

### 2. Grupo de destinos y comprobación de salud

Creé `odoo-tg` en `odoo-vpc` para recibir las instancias EC2 de Odoo. Configuré HTTP en el puerto `80` y la comprobación de salud en `/web/login`, con códigos válidos entre `200` y `399`.

[![Configuración del grupo de destinos de Odoo](evidencias/fase4/F4_02_target_group.jpg)](evidencias/fase4/F4_02_target_group.jpg)

### 3. Balanceador de carga

Creé el Application Load Balancer público `odoo-alb` en `odoo-public-a` y `odoo-public-b`, con el grupo de seguridad `SG-ALB`. Su listener HTTP en el puerto `80` reenvía las peticiones a `odoo-tg`.

[![Listener HTTP del balanceador y grupo de destinos asociado](evidencias/fase4/F4_03_alb_listener.jpg)](evidencias/fase4/F4_03_alb_listener.jpg)

### 4. Grupo de Auto Scaling

Creé `odoo-asg` con la plantilla de lanzamiento y las subredes privadas `odoo-app-a` y `odoo-app-b`. Lo asocié a `odoo-tg` para que registrara las instancias automáticamente. Configuré una capacidad mínima de `2`, deseada de `2` y máxima de `4`, con un objetivo de CPU del `50 %`. Activé las comprobaciones de salud de ELB con un periodo de gracia de `600` segundos.

[![Configuración del grupo de Auto Scaling](evidencias/fase4/F4_04_auto_scaling_group.jpg)](evidencias/fase4/F4_04_auto_scaling_group.jpg)

### 5. Detención de la instancia de inicialización

Detuve `odoo-app-01`, la instancia que había utilizado para inicializar Odoo en la fase 3. La prueba de acceso del punto siguiente comprueba que Odoo responde a través del balanceador con las instancias del grupo de Auto Scaling.

[![Estado de la instancia de inicialización tras detenerla](evidencias/fase4/F4_05_instancia_inicial_parada.jpg)](evidencias/fase4/F4_05_instancia_inicial_detenida.jpg)

### 6. Acceso externo a Odoo

Abrí `/web/login` desde el navegador usando el nombre DNS público de `odoo-alb`. La captura muestra la página de inicio de sesión de Odoo y la dirección del balanceador.

[![Página de inicio de sesión de Odoo a través del ALB](evidencias/fase4/F4_06_acceso_odoo_alb.jpg)](evidencias/fase4/F4_06_acceso_odoo_alb.jpg)


[def]: diagrama/arquitectura-odoo.png
[def2]: evidencias/fase1/presupuesto%20aws.pdf
[def3]: evidencias/fase1/estimacion_precios_Aws.jpg