# 🛡️ Detección de amenazas en AWS con CloudTrail y Wazuh

![Estado](https://img.shields.io/badge/estado-terminado-brightgreen)
![Wazuh](https://img.shields.io/badge/Wazuh-4.7.5-blue)
![AWS](https://img.shields.io/badge/AWS-CloudTrail%20%7C%20S3%20%7C%20IAM-orange)
![MITRE](https://img.shields.io/badge/MITRE-ATT%26CK-red)

Laboratorio personal en el que llevo los registros de una cuenta de AWS a un SIEM (Wazuh) para detectar tres señales de riesgo:

- 👑 **Uso de la cuenta root**, que debería ser excepcional.
- 🔓 **Accesos a la consola sin MFA**, protegidos solo por una contraseña.
- 🔑 **Creación de claves de acceso**, una vía habitual para mantener el acceso a una cuenta comprometida.

![Alertas de AWS en el panel de Wazuh](capturas/12-panel-aws.png)

## 📑 Índice

1. [Estado del proyecto](#estado-del-proyecto)
2. [Arquitectura](#arquitectura)
3. [Entorno](#entorno)
4. [Paso a paso](#paso-a-paso)
5. [Reglas de detección](#reglas-de-detección)
6. [Pruebas y resultados](#pruebas-y-resultados)
7. [Problemas y soluciones](#problemas-y-soluciones)
8. [Decisiones](#decisiones)
9. [Qué he aprendido](#qué-he-aprendido)
10. [Próximos pasos](#próximos-pasos)

## Estado del proyecto

- [x] Comprobar que el servidor llega a AWS
- [x] Instalar las reglas en Wazuh
- [x] Crear el trail y el bucket
- [x] Crear la política y el usuario IAM para Wazuh
- [x] Conectar Wazuh con el bucket
- [x] Generar eventos reales y comprobar las alertas

> [!NOTE]
> El laboratorio terminó el 30/12/2026. Después eliminé el trail, los buckets, el usuario IAM y su política, y desactivé la conexión en Wazuh, para no dejar recursos ni claves sin uso.

## Arquitectura

```mermaid
flowchart LR
    A[Actividad en AWS] --> B[CloudTrail]
    B --> C[(Bucket S3)]
    C -->|Lectura cada 10 min| D[Wazuh 4.7.5]
    E[Usuario IAM de solo lectura] -.-> D
    D --> F[Reglas propias]
    F --> G[Alertas en el panel]
```

CloudTrail guarda en S3 lo que ocurre en la cuenta. Wazuh lee ese bucket con un usuario que solo tiene permiso de lectura y compara cada evento con las reglas.

## Entorno

| Componente | Detalle |
|---|---|
| SIEM | Wazuh 4.7.5 (manager, indexer y dashboard en la misma máquina) |
| Servidor | `wazuh-servidor`, dedicado a pruebas, con 8 GB de RAM |
| AWS | CloudTrail, S3 e IAM |

![Versión de Wazuh](capturas/05-version-wazuh.png)

## Paso a paso

### 1. Crear el trail y el bucket

En CloudTrail, un trail llamado `wazuh-trail` con un bucket S3 nuevo, los eventos de gestión de lectura y escritura activados, y SSE-KMS desactivado. Es multirregión, porque los accesos a la consola y los eventos de IAM pueden registrarse en otras regiones.

![Trail de CloudTrail](capturas/01-trail.png)
![Bucket S3](capturas/02-bucket.png)

### 2. Crear la política de solo lectura

La política `wazuh-lectura` solo permite listar el bucket y leer sus archivos: [`config/politica-wazuh-lectura.json`](config/politica-wazuh-lectura.json).

![Política IAM](capturas/03-politica-iam.png)

### 3. Crear el usuario para Wazuh

El usuario `wazuh-cloudtrail` no tiene acceso a la consola y su único permiso es `wazuh-lectura`. Si su clave se filtrase, solo serviría para leer estos registros.

![Usuario IAM](capturas/04-usuario-iam.png)

> [!WARNING]
> Las claves de acceso no se publican ni se capturan. En el servidor se guardan en `/root/.aws/credentials`, con permisos `600`.

### 4. Instalar las reglas

El archivo [`reglas/aws_cloudtrail_rules.xml`](reglas/aws_cloudtrail_rules.xml) va en `/var/ossec/etc/rules/`:

```bash
sudo chown wazuh:wazuh /var/ossec/etc/rules/aws_cloudtrail_rules.xml
sudo chmod 660 /var/ossec/etc/rules/aws_cloudtrail_rules.xml
sudo /var/ossec/bin/wazuh-analysisd -t && sudo systemctl restart wazuh-manager
```

El último comando solo reinicia Wazuh si la configuración no tiene errores.

![Reglas instaladas](capturas/06-reglas-wazuh.png)

### 5. Conectar Wazuh con el bucket

Como el bucket está en `eu-south-2`, primero se indica la región en `/root/.aws/config`: [`config/aws-config`](config/aws-config).

Se añade el bloque de [`config/ossec-aws-s3.xml`](config/ossec-aws-s3.xml) al final de `/var/ossec/etc/ossec.conf`, con el nombre del bucket. Después se reinicia Wazuh como en el paso anterior y se revisa el registro:

```bash
sudo grep aws-s3 /var/ossec/logs/ossec.log | tail
```

![Configuración del bucket](capturas/07-config-bucket.png)
![Registro de la conexión](capturas/08-conexion-aws.png)

## Reglas de detección

| ID | Qué detecta | Nivel | MITRE ATT&CK |
|---|---|:---:|---|
| 100203 | Root entra sin MFA | 14 | T1078.004 |
| 100222 | Root crea una clave de acceso | 14 | T1098.001 |
| 100202 | Root entra en la consola | 12 | T1078.004 |
| 100204 | Intento fallido de entrar como root | 10 | T1110 |
| 100210 | Un usuario IAM entra sin MFA | 10 | T1078.004 |
| 100220 | Clave de acceso nueva | 10 | T1098.001 |
| 100223 | Intento fallido de root de crear una clave | 10 | - |
| 100200 | Cualquier otra acción de root | 8 | T1078.004 |
| 100221 | Intento fallido de crear una clave | 6 | - |

**Reducción de falsos positivos**

- La regla `100201` ignora lo que hacen los servicios de AWS en nombre de root.
- La regla `100210` solo mira usuarios IAM, porque los accesos federados pueden figurar como "sin MFA" aunque el proveedor de identidad sí lo pida.

## Pruebas y resultados

**Prueba previa:** las reglas dieron el resultado esperado con 14 eventos simulados en otro Wazuh 4.7.5 de prueba. Después comprobé las tres detecciones principales con eventos reales de esta cuenta.

La regla 100203 (root sin MFA) solo está probada con eventos simulados: no quité el MFA de root para no debilitar la cuenta.

| Prueba con eventos reales | Regla esperada | Resultado |
|---|:---:|:---:|
| Crear una clave de acceso | 100220 (100222 si la crea root) | ✅ Detectada (100220, nivel 10) |
| Entrar con un usuario IAM sin MFA | 100210 | ✅ Detectada (100210, nivel 10) |
| Entrar con root (con MFA) | 100202 | ✅ Detectada (100202, nivel 12) |

![Alerta de clave nueva](capturas/09-alerta-clave-nueva.png)
![Alerta de acceso sin MFA](capturas/10-alerta-sin-mfa.png)
![Alerta de uso de root](capturas/11-alerta-root.png)

## Problemas y soluciones

| Problema | Causa | Solución |
|---|---|---|
| `curl -sI https://s3.amazonaws.com` devolvía `405 Method Not Allowed` | S3 respondía, pero no acepta ese tipo de petición en esa dirección | No había nada que arreglar: el 405 confirmaba que el servidor llega a AWS |
| Mi otro Wazuh vigila una NAS y lo comparto con otra persona | Esa persona podría ver también los datos de mi cuenta de AWS | Usar un servidor de pruebas separado |
| El servidor tenía 3,8 GB de RAM y unos 730 MB disponibles | Los tres componentes de Wazuh comparten la misma máquina | Ampliar la máquina a 8 GB: ahora quedan unos 4,5 GB disponibles |
| Borré un primer trail y dudaba si otro bucket tendría coste | Al borrar un trail no se borra su bucket ni, si se creó, su clave KMS | S3 cobra por uso, no por crear el bucket. Hay que revisar si quedaron el bucket antiguo o una clave KMS |
| La política de lectura no daba acceso al bucket | En `Resource`, la política tenía el nombre de la propia política en lugar del nombre del bucket | Corregir los dos ARN de la política |
| Wazuh no podía leer el bucket (`Returned exit code 1`) y, con la política ya corregida, seguía saliendo `ERROR: Unknown` | El bucket está en `eu-south-2`, una región que se habilita a mano, y Wazuh no tenía ninguna región configurada. Wazuh ocultaba el error real: `IllegalLocationConstraintException` | Probar la conexión con `boto3` para ver el error e indicar la región en `/root/.aws/config` |

<!-- Plantilla para añadir más:
| Qué falló (con el error) | Por qué | Cómo lo resolví |
-->

## Decisiones

- **Servidor separado:** los datos de AWS no se mezclan con la NAS, y un fallo en las pruebas no afecta a su vigilancia.
- **Wazuh 4.7.5 en lugar de la 5:** la versión 5 exige una instalación nueva y reescribir las reglas personalizadas. A cambio, trabajo con una versión más antigua.
- **Permisos mínimos:** Wazuh solo puede leer un bucket.
- **Cifrado SSE-S3 en lugar de SSE-KMS:** los registros siguen cifrados, sin permisos extra ni el coste de una clave propia.

## Qué he aprendido

- **Un error genérico no siempre señala la causa.** Lo más difícil fue conectar Wazuh con el bucket, porque solo mostraba `Unknown error`. Al probar la conexión por partes (clave, permisos y región) vi que había dos problemas distintos: la política apuntaba a un recurso equivocado y faltaba indicar la región.
- **El mínimo privilegio limita los daños.** Wazuh solo necesita leer los registros. Si alguien robara su clave, no podría borrarlos ni cambiar nada en la cuenta.
- **Una alerta es el principio de la investigación.** Ante un acceso sin MFA, primero comprobaría si la persona reconoce el acceso y si la IP y la hora son habituales. Después revisaría qué hizo en CloudTrail, sobre todo si creó claves o cambió permisos. Si no lo reconoce, desactivaría su acceso y sus claves.
- **La detección no es inmediata.** Entre que CloudTrail entrega los registros y Wazuh los consulta, una alerta puede tardar unos 15 minutos.
- **Detectar también genera ruido.** Un solo acceso de root produjo varias alertas 100200, porque la consola hace consultas al abrirse.

## Próximos pasos

- [ ] Reducir el ruido de la regla 100200, agrupando las consultas automáticas de la consola
- [ ] Crear un panel en Wazuh con las tres detecciones
- [ ] Rehacer el laboratorio en Wazuh 5

## Referencias

- [Crear un trail en CloudTrail (AWS)](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/tutorial-trail.html)
- [CloudTrail en Wazuh](https://documentation.wazuh.com/current/cloud-security/amazon/services/supported-services/cloudtrail.html)
- [MITRE ATT&CK](https://attack.mitre.org/)

---

Proyecto de aprendizaje de **Julia**. Guía, reglas y documentación preparadas con ayuda de Claude (IA).
