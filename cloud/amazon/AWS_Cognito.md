# Amazon Cognito

Plataforma de identidad de AWS para aplicaciones web, móviles y APIs. Funciona como directorio de usuarios, servidor de autenticación (OIDC y OAuth 2.0) y servicio de autorización que entrega tokens JWT y credenciales temporales de AWS. Un mismo servicio permite iniciar sesión con usuarios propios, redes sociales (Google, Apple, Facebook, Amazon) y directorios empresariales (SAML 2.0 y OIDC). Es un servicio de identidad de clientes (CIAM) que también sirve para identidades de empleados mediante federación.

**Fecha de corte de precios y datos: 2026-12-07.** La lista oficial de precios de AWS usada fue publicada el 2026-11-19. Los precios cambian y varían por región; validar siempre antes de presupuestar.

Fuentes:
- Documentación: https://docs.aws.amazon.com/cognito/latest/developerguide/what-is-amazon-cognito.html
- Planes de funciones (feature plans): https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-sign-in-feature-plans.html
- Cuotas: https://docs.aws.amazon.com/cognito/latest/developerguide/quotas.html
- Precios (página): https://aws.amazon.com/cognito/pricing/
- Precios (lista oficial JSON, usada para las cifras de este documento): https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonCognito/current/index.json

---

## 1. Características

Cognito tiene dos componentes que funcionan por separado o en conjunto.

| Componente | Responde a | Qué hace |
|---|---|---|
| **User pool** (grupo de usuarios) | ¿Quién es este usuario? (autenticación) | Directorio de usuarios, registro e inicio de sesión, MFA, federación con proveedores externos, emisión de tokens JWT (ID, access y refresh) |
| **Identity pool** (grupo de identidades) | ¿A qué recursos de AWS puede acceder? (autorización) | Intercambia un token de confianza por credenciales temporales de AWS (AWS STS), con control por rol o por atributos. Admite invitados sin autenticar |

Un user pool puede emitir tokens a tu propio backend sin identity pool. Un identity pool puede trabajar con un proveedor que ya tienes sin user pool.

### User pools

| Capacidad | Qué ofrece |
|---|---|
| Proveedor OIDC y servidor de autorización | Emite ID tokens y access tokens con scopes personalizados (resource servers) |
| Federación | Proveedor de servicio SAML 2.0, relying party OIDC, y proveedores sociales (Google, Apple, Facebook, Amazon). Unifica todo en un solo conjunto de tokens |
| Interfaz de inicio de sesión | **Managed login** (editor visual de marca, planes Essentials y Plus) o **hosted UI clásica** (todos los planes). También se puede usar una interfaz propia con las API de los SDK |
| Métodos de autenticación | Usuario y contraseña (SRP), passkeys FIDO2, códigos de un solo uso por correo o SMS (sin contraseña), flujos personalizados y selección de método en el inicio de sesión |
| MFA | TOTP y SMS en todos los planes. MFA por correo desde Essentials |
| Seguridad adaptativa (Plus) | Detección de contraseñas comprometidas, detección de inicios de sesión sospechosos, registros de actividad y de riesgo exportables |
| Grupos | Agrupación lógica de usuarios y jerarquía de roles IAM para identity pools |
| Personalización | Triggers Lambda en el registro, la autenticación y la emisión de tokens. Atributos personalizados. Personalización de claims y scopes de tokens (access token desde Essentials) |
| Migración de usuarios | Importación por CSV y migración just-in-time al iniciar sesión |
| Machine-to-machine (M2M) | Tokens de acceso con el flujo `client_credentials` para aplicaciones y servicios sin usuario |
| Sesiones y tokens | Gestión y revocación de sesiones activas, límite de sesiones por usuario, rotación de refresh tokens, token exchange, step-up authentication, resource binding |
| Agentes de IA y MCP | Registro dinámico de clientes y client ID metadata documents para que clientes MCP y agentes de IA inicien sesión sin un app client por cada uno |
| Recuperación y cifrado | Point-in-time recovery (1 día en Essentials, 14 días en Plus), cifrado con clave propia de KMS (customer managed keys) |
| Alta disponibilidad | Replicación multi-región del user pool como complemento de pago (Essentials y Plus) |
| Protección de la interfaz | AWS WAF sobre el frontend de autenticación |

### Planes de funciones de user pools

Cada user pool tiene un plan. Se puede cambiar en cualquier momento, aunque algunos cambios exigen desactivar funciones. El plan por defecto de un pool nuevo es **Essentials**.

| Plan | Para qué sirve | Incluye |
|---|---|---|
| **Lite** | Directorios con pocos usuarios y autenticación básica | Registro e inicio de sesión, federación social, SAML y OIDC, servidor OAuth 2.0/OIDC, hosted UI clásica, MFA con TOTP y SMS, M2M, resource servers, grupos, importación de usuarios, triggers Lambda |
| **Essentials** | Plan general con las funciones más recientes | Todo Lite más managed login con editor visual, passkeys, códigos de un solo uso sin contraseña, MFA por correo, personalización del access token, gestión de sesiones, step-up, token exchange, registro dinámico de clientes, rotación de refresh token, claves KMS propias, point-in-time recovery de 1 día |
| **Plus** | Seguridad avanzada | Todo Essentials más protección contra contraseñas comprometidas, detección de inicios de sesión maliciosos, registros de actividad y riesgo (exportables), point-in-time recovery de 14 días |

Antes de noviembre de 2024 la seguridad avanzada (ASF) se cobraba como complemento. Esas funciones están ahora en los planes Essentials y Plus. Los pools antiguos con ASF pueden ahorrar hasta un 60 % al pasar a Plus, según AWS.

### Identity pools

| Capacidad | Qué ofrece |
|---|---|
| Intercambio de tokens | Un token de un user pool, de un proveedor social, de SAML o de OIDC se cambia por credenciales temporales de STS |
| Control por rol | Elige el rol IAM según reglas sobre los claims o según el grupo del usuario en el user pool |
| Control por atributos | Convierte claims en principal tags de la sesión de STS para usarlos en políticas IAM (por ejemplo `Department = marketing`) |
| Acceso de invitados | Credenciales limitadas sin autenticación |
| Developer-authenticated identities | Identidades autenticadas por tu propio backend |

### Otros elementos

- **Amazon Bedrock AgentCore Identity**: la lista de precios de Cognito incluye medidores de solicitudes de autenticación `Bedrock-Agent-Core` (OAuth2 y API keys). Indica que ese servicio se factura en la lista de Cognito. No se verificó la relación técnica exacta. Ver `AWS_Bedrock.md`.
- **Cognito Sync**: servicio heredado de sincronización de datos de dispositivos. Aparece en la página de cuotas. Para proyectos nuevos conviene evaluar alternativas como AWS AppSync y verificar su estado vigente.

---

## 2. Conceptos

| Término | Significado |
|---|---|
| User pool | Directorio de usuarios y emisor de tokens |
| Identity pool | Intermediario de credenciales de AWS |
| App client | Aplicación registrada en un user pool. Define flujos OAuth permitidos, URLs de retorno, secret y vigencia de tokens. Hasta 1000 por pool |
| Managed login / hosted UI | Páginas de inicio de sesión alojadas por Cognito |
| Dominio | Prefijo de Cognito o dominio propio (hasta 4 dominios personalizados por región) |
| Resource server | API protegida con scopes personalizados |
| Scope | Permiso que se solicita en el access token |
| Grupo | Conjunto de usuarios, con rol IAM y precedencia opcionales |
| Atributo | Dato del perfil, estándar o personalizado (hasta 50 personalizados por pool) |
| Trigger Lambda | Función que modifica el flujo (pre sign-up, pre token generation, custom auth, user migration, entre otros) |
| ID token | JWT que identifica al usuario |
| Access token | JWT con scopes para autorizar llamadas a APIs |
| Refresh token | Permite obtener nuevos tokens sin volver a autenticar |
| MAU (monthly active user) | Usuario con actividad de autenticación, actualización o consulta en un mes calendario. Unidad de cobro |
| Proveedor de identidad (IdP) | Fuente externa de identidad: Google, Apple, Okta, ADFS, Entra ID, entre otros |
| Principal tag | Etiqueta de la sesión de STS derivada de claims, para control de acceso por atributos |

---

## 3. Arquitectura

### Vista general

```
Usuario (navegador / app móvil)
        │  Authorization Code + PKCE
        ▼
  Managed login / hosted UI (dominio Cognito o propio)  ◄── AWS WAF
        │
        ▼
      User pool ──── IdP externos (Google, Apple, SAML, OIDC: Entra ID, Okta, ADFS)
        │   │
        │   └─ Triggers Lambda (pre sign-up, pre token generation, migración)
        │
        ├─ JWT (ID / access / refresh) ──► App / API
        │                                    ├─ API Gateway (authorizer Cognito o JWT)
        │                                    ├─ ALB (acción authenticate-cognito)
        │                                    └─ Backend propio (valida con JWKS)
        │
        └─ ID token ──► Identity pool ──► AWS STS ──► credenciales temporales ──► S3, DynamoDB, etc.
```

### Patrón: inicio de sesión de una aplicación
1. La app redirige a managed login con el flujo Authorization Code y PKCE.
2. El usuario se autentica (contraseña, passkey, código o proveedor externo).
3. Cognito devuelve un código que la app cambia por ID, access y refresh token.
4. La app o la API validan el token con las claves públicas (JWKS) del user pool.

### Patrón: proteger una API
- Las APIs REST o HTTP de **API Gateway** validan el token con un authorizer de Cognito o un authorizer JWT.
- Un **ALB** puede autenticar usuarios con Cognito antes de enrutar la solicitud (ver `AWS_ALB.md`).
- Un backend propio valida la firma, el emisor (`iss`), el destinatario (`aud` o `client_id`), la vigencia y los scopes.

### Patrón: acceso directo a servicios de AWS
El usuario inicia sesión en un user pool y la app cambia el ID token con un identity pool por credenciales temporales. El rol IAM asignado limita lo que se puede hacer en S3 o DynamoDB. Para archivos de usuario suele preferirse una API propia o URLs prefirmadas, porque da más control que credenciales directas en el cliente.

### Patrón: machine-to-machine
Un servicio obtiene un access token con `client_credentials` y scopes de un resource server, y lo presenta a otra API. Es el reemplazo de claves de API estáticas entre servicios.

### Patrón: federación empresarial
Un user pool se conecta a Entra ID, Okta o ADFS por SAML u OIDC. Los empleados usan su cuenta corporativa y la aplicación recibe siempre los mismos tokens de Cognito. Ver `../../server/Identity_IAM/Microsoft-Entra-ID.md` y `../../architecture/guias-conceptuales/ilustracciones/sso-oauth-oidc-saml.md`.

### Seguridad y cumplimiento
- Cognito está en el alcance de SOC 1 a 3, PCI DSS e ISO 27001, y es elegible para HIPAA BAA. La aplicación que lo usa puede cumplir SOC, ISO y HIPAA, pero según la documentación **no PCI DSS** como responsabilidad del cliente.
- Cifrado en reposo con claves de AWS o con clave propia de KMS (Essentials y Plus).
- AWS WAF protege el frontend de autenticación.
- Las funciones de seguridad avanzada (Plus) no están disponibles en AWS GovCloud (US-West).
- Revisar las consideraciones de datos regionales: los datos del user pool residen en la región donde se crea.

---

## 4. Casos de uso

- Registro e inicio de sesión de clientes en aplicaciones web y móviles (CIAM).
- Inicio de sesión social con Google, Apple o Facebook.
- SSO de empleados mediante SAML u OIDC con Entra ID, Okta o ADFS en aplicaciones propias.
- Protección de APIs con API Gateway, ALB o un backend propio.
- Acceso temporal de apps móviles a S3, DynamoDB u otros servicios con control por usuario.
- Autorización entre servicios (M2M) con `client_credentials`.
- Autenticación sin contraseña con passkeys o códigos de un solo uso.
- Migración gradual desde otro directorio con migración just-in-time.
- Autorización de clientes MCP y agentes de IA que acceden a APIs en nombre de un usuario.
- Aplicaciones SaaS multi-inquilino que separan usuarios por pool, por app client o por grupos y claims.

---

## 5. Precios (corte 2026-12-07)

Precios en USD. Región de referencia: **us-east-1**. Fuente: lista oficial de precios de AWS (`AmazonCognito`, publicada 2026-11-19) y la página de precios. La facturación depende del plan del user pool, de los usuarios activos del mes (MAU), de las solicitudes por segundo adquiridas y de las funciones M2M.

### 5.1 User pools: costo por MAU de inicio de sesión directo o social

| Plan | Capa gratuita | Precio por MAU |
|---|---|---|
| **Lite** | 10 000 MAU | 0.0055 hasta 100 000 MAU. 0.0046 de 100 000 a 1 000 000. 0.00325 de 1 000 000 a 10 000 000. 0.0025 sobre 10 000 000 |
| **Essentials** | 10 000 MAU | 0.015 |
| **Plus** | Ninguna | 0.020 |

Notas:
- Los pools de Lite existentes antes del 22 de noviembre de 2024 (y las cuentas con al menos 1 MAU en los 12 meses previos a esa fecha) mantienen una capa gratuita de 50 000 MAU.
- El plan se aplica por user pool, no por app client.
- Un usuario cuenta como MAU de Essentials si estuvo activo con ese plan y nunca estuvo activo con Plus.

### 5.2 Federación SAML y OIDC

Los usuarios que inician sesión mediante un IdP SAML u OIDC se cobran aparte: **0.015 por MAU** sobre una capa gratuita de **50 MAU**, en los tres planes.

### 5.3 Seguridad avanzada heredada (ASF)

Los pools en Lite con ASF activada (modo auditoría incluido) pagan un cargo adicional por MAU, sin capa gratuita: 0.05 los primeros 50 000, 0.035 de 50 000 a 100 000, 0.02 de 100 000 a 1 000 000, 0.015 de 1 000 000 a 10 000 000 y 0.01 sobre 10 000 000. El plan Plus reemplaza este esquema. ASF no está disponible en GovCloud (US-West).

### 5.4 Complementos

| Concepto | Precio |
|---|---|
| Replicación multi-región (complemento por MAU) | Essentials 0.0045. Plus 0.006 |
| Machine-to-machine: solicitudes de token | 0.00225 por solicitud hasta 250 000. 0.0015 de 250 000 a 5 000 000. 0.001125 sobre 5 000 000 |
| M2M con replicación multi-región | 0.002925 / 0.00195 / 0.0014625 por solicitud en los mismos tramos |
| M2M: app clients | Sin costo en la lista consultada (0 en todos los tramos) |
| Solicitudes por segundo adicionales (RPS) | 20.00 por RPS-mes por categoría de operación (mes completo). 45.00 si es mes parcial. El consumo dentro de la cuota por defecto no se cobra |
| AgentCore Identity (solicitudes de autenticación OAuth2 y API keys) | 0.00001 por solicitud |
| Mensajes SMS (MFA, registro, recuperación) | Se cobran por separado a tarifa de Amazon SNS |
| Mensajes de correo (verificación, recuperación) | Se cobran por separado a tarifa de Amazon SES. El remitente por defecto de Cognito tiene límites bajos |
| Identity pools | La lista oficial consultada no muestra un medidor propio. Se paga el uso de los servicios de AWS a los que se accede. Confirmar en la página de precios |

El precio del M2M corresponde a los medidores `Full`. Los medidores `Free` figuran en 0. La condición exacta para aplicar cada uno no se pudo confirmar en la página de precios. Verificar antes de presupuestar.

### 5.5 Ejemplos de cálculo (solo inicio de sesión directo o social, mes completo)

| MAU | Lite | Essentials | Plus |
|---|---|---|---|
| 10 000 | 0 | 0 | 200 |
| 100 000 | 495 | 1 350 | 2 000 |
| 950 000 | 4 405 | 14 100 | 19 000 |
| 1 000 000 | 4 635 | 14 850 | 20 000 |

Cálculo de Essentials con 100 000 MAU: (100 000 − 10 000) × 0.015 = 1 350 USD. Cálculo de Lite con 950 000 MAU: 90 000 × 0.0055 + 850 000 × 0.0046 = 4 405 USD. Los valores de 950 000 MAU de Lite, Essentials y Plus coinciden con los ejemplos de la página oficial.

Ejemplo con federación: 950 000 MAU en Essentials, de los cuales 5 000 entran por SAML u OIDC. Directos: (945 000 − 10 000) × 0.015 = 14 025. Federados: (5 000 − 50) × 0.015 = 74.25. Total: 14 099.25 USD.

Ejemplo M2M: 10 millones de solicitudes de token al mes. 250 000 × 0.00225 = 562.50. 4 750 000 × 0.0015 = 7 125. 5 000 000 × 0.001125 = 5 625. Total: 13 312.50 USD.

---

## 6. Recomendaciones

**Elección de plan**
- Usar **Essentials** como punto de partida. Es el plan por defecto e incluye managed login, passkeys y MFA por correo.
- Elegir **Lite** cuando el pool es grande y solo necesita autenticación básica. El costo por MAU es menor, pero no incluye passkeys, personalización del access token ni managed login.
- Elegir **Plus** donde el riesgo de fraude o de credenciales robadas lo justifique (banca, pagos, cuentas de alto valor).
- Medir los MAU reales antes de comparar. Los usuarios federados por SAML u OIDC se cobran aparte de este cálculo.

**Diseño**
- Un user pool por entorno (desarrollo, pruebas, producción) y, en general, uno por producto. Un user pool no se puede dividir ni fusionar con facilidad después.
- Definir el esquema de atributos desde el inicio. Los atributos del esquema son difíciles de cambiar una vez creados. Verificar las reglas vigentes antes de producción.
- Usar el flujo **Authorization Code con PKCE** para web y móvil. Evitar flujos implícitos y el envío de contraseñas desde clientes públicos cuando no sea necesario.
- Guardar atributos de negocio en una base de datos propia. Cognito no es un almacén de perfiles. Las lecturas frecuentes de atributos consumen cuota de operaciones.
- Para multi-inquilino, decidir temprano entre un pool por inquilino (mejor aislamiento, más administración y cuotas por pool) o un pool compartido con grupos y claims. Verificar los límites de app clients e IdPs por pool.
- Dominio propio para managed login (hasta 4 por región) para marca y confianza.

**Seguridad**
- Validar siempre en el backend la firma, `iss`, `aud` o `client_id`, `exp` y `token_use`. No aceptar un ID token donde se espera un access token.
- Exigir MFA o passkeys para cuentas sensibles. Preferir TOTP o passkeys sobre SMS.
- Vigencias cortas de access token. Activar rotación de refresh token.
- Usar AWS WAF sobre el frontend de autenticación.
- Cifrar con clave propia de KMS si hay requisitos regulatorios.
- Mínimo privilegio en los roles de identity pool. Preferir control por atributos para aislar datos por usuario.
- Limitar el rol de los triggers Lambda y no registrar tokens ni contraseñas.
- Las funciones de seguridad avanzada y de MFA no aplican a usuarios federados. La seguridad de esos usuarios depende de su IdP.

**Costos**
- Revisar el efecto de los MAU de SAML y OIDC, que tienen capa gratuita de solo 50 usuarios.
- Controlar el consumo de SMS (SNS). Es frecuente que supere al costo de MAU. Preferir TOTP, passkeys o correo.
- Usar tokens de acceso con vigencia razonable para reducir llamadas de renovación y solicitudes M2M. Cachear el token M2M hasta que expire.
- Monitorear las cuotas de RPS por categoría en Service Quotas antes de campañas o picos. Comprar RPS solo si hace falta.

**Operación**
- Infraestructura como código (CloudFormation, CDK o Terraform) para pools, app clients y dominios.
- Habilitar el point-in-time recovery y definir un plan de recuperación. Considerar replicación multi-región si hay requisito de disponibilidad entre regiones.
- Registros en CloudWatch y CloudTrail. Con Plus, exportar los registros de actividad y riesgo.
- Para migrar desde otro sistema, usar migración just-in-time por trigger Lambda, para no forzar el restablecimiento de contraseñas.

---

## 7. Limitaciones

- **Funciones según el plan**: Lite no incluye managed login, passkeys, personalización del access token, MFA por correo ni la mayoría de las funciones nuevas. Bajar de plan puede exigir desactivar funciones.
- **Usuarios federados**: las funciones de MFA, monitoreo de seguridad y flujos de autenticación personalizados no están disponibles para ellos. Tampoco se pueden personalizar flujos de usuarios de managed login.
- **Cuotas**: 1000 app clients por pool (ajustable a 10 000), 300 proveedores de identidad (ajustable a 1000), 100 resource servers (ajustable a 300), 50 atributos personalizados (fijo), 10 000 grupos por pool (fijo), 40 millones de usuarios por pool (ajustable) y 1000 identity pools por cuenta.
- **Límites de solicitudes por segundo** por categoría de operación, región y cuenta (por ejemplo, 120 RPS en `UserToken` por defecto). Se pueden aumentar y comprar RPS adicionales. Los aumentos de cuota pueden tardar hasta 10 días.
- **Personalización limitada** de la interfaz y de los flujos frente a una solución propia. La hosted UI clásica es menos personalizable que managed login.
- **Correo por defecto** con límite diario bajo. En producción se debe configurar Amazon SES.
- **SMS** requiere configurar Amazon SNS y, en muchos países, salir del modo de pruebas (sandbox) y registrar identificadores de remitente.
- **Esquema de atributos**: es rígido una vez creado. Los atributos personalizados no se pueden eliminar ni renombrar con facilidad. Verificar las reglas vigentes.
- **Modelo de autorización básico**: grupos, scopes y claims. No hay un motor de políticas de autorización fino. Para eso se usa Amazon Verified Permissions u otra solución.
- **Multi-región**: la replicación entre regiones es un complemento de pago.
- **Cumplimiento PCI DSS**: la aplicación del cliente no puede alcanzar PCI DSS apoyándose solo en Cognito, según la documentación.
- **Dependencia de AWS (vendor lock-in)**: los tokens son estándar (OIDC), pero los triggers, el esquema de usuarios y los identity pools son específicos de AWS. Migrar a otro IdP requiere un plan, aunque la importación por CSV y la migración just-in-time ayudan a entrar a Cognito, no tanto a salir.
- **Disponibilidad por región**: no todas las funciones están en todas las regiones. Revisar AWS Services by Region.

---

## 8. Ejemplos de código

### AWS CLI

```bash
# Crear un user pool (plan Essentials por defecto; indicar el plan explícitamente)
aws cognito-idp create-user-pool --pool-name mi-app --user-pool-tier ESSENTIALS --region us-east-1

# Crear un app client público para web o móvil (sin secret, con Authorization Code)
aws cognito-idp create-user-pool-client \
  --user-pool-id <user-pool-id> --client-name web \
  --no-generate-secret \
  --allowed-o-auth-flows code --allowed-o-auth-flows-user-pool-client \
  --allowed-o-auth-scopes openid email profile \
  --callback-urls https://app.example.com/callback \
  --supported-identity-providers COGNITO
```

Verificar los parámetros vigentes con `aws cognito-idp create-user-pool-client help`.

### Validación de tokens

- Emisor (`iss`): `https://cognito-idp.<región>.amazonaws.com/<user-pool-id>`
- Claves públicas: `https://cognito-idp.<región>.amazonaws.com/<user-pool-id>/.well-known/jwks.json`

### Python (boto3, flujo con usuario y contraseña desde un backend de confianza)

```python
import boto3

client = boto3.client("cognito-idp", region_name="us-east-1")

resp = client.initiate_auth(
    ClientId="<app-client-id>",
    AuthFlow="USER_PASSWORD_AUTH",   # debe estar habilitado en el app client
    AuthParameters={"USERNAME": "usuario@example.com", "PASSWORD": "<contraseña>"},
)
tokens = resp["AuthenticationResult"]  # IdToken, AccessToken, RefreshToken, ExpiresIn
```

Si el app client tiene secret, se añade `SECRET_HASH` a `AuthParameters`. Para aplicaciones nuevas se recomienda managed login con Authorization Code y PKCE en lugar de manejar contraseñas en la aplicación.

### .NET

Paquete NuGet `AWSSDK.CognitoIdentityProvider` para administrar usuarios. Para proteger una API ASP.NET Core, usar `AddJwtBearer` con `Authority = https://cognito-idp.<región>.amazonaws.com/<user-pool-id>` y validar el `client_id` o el `aud` según el tipo de token.

---

## 9. Comparación con otros productos del repositorio

| Producto | Tipo | Comparación con Cognito |
|---|---|---|
| [Microsoft Entra ID](../../server/Identity_IAM/Microsoft-Entra-ID.md) | Servicio cloud de identidad (workforce y clientes) | Mejor para identidad corporativa y Microsoft 365. Cognito es más simple para CIAM de aplicaciones propias en AWS. Se pueden combinar: Entra ID como IdP federado en un user pool |
| [Firebase Authentication](../../backend_as_service/firebase.md) | BaaS de Google | Equivalente más directo para apps móviles y web. Fuera del ecosistema AWS es la opción natural en Google |
| [Supabase Auth](../../node/supabase.md) | BaaS abierto | Alternativa de código abierto con base de datos PostgreSQL integrada |
| [Keycloak](../../server/Identity_IAM/Keycloak.md) | Servidor autoalojado | Más control y personalización, pero con operación propia. Cognito no requiere administrar servidores |
| [authentik](../../server/Identity_IAM/authentik.md) | Servidor autoalojado | Orientado a SSO y acceso integrado, con flujos configurables |
| [WSO2 Identity Server](../../server/Identity_IAM/WSO2-Identity-Server.md) | IAM/CIAM extensible | Más funciones empresariales, mayor complejidad |
| [IdentityServer](../../dotnet/net/web/autenticacion/IdentityServer.md) | Framework .NET | Se aloja en la propia aplicación |
| [Better Auth](../../javascript/authentication/better-auth.md) | Biblioteca TypeScript | Se integra al servidor de la aplicación. No es un servicio gestionado |

Otros servicios del mercado que no están en el repositorio: Auth0 (Okta), Okta Customer Identity, Google Identity Platform, Ping Identity.

---

## 10. Documentos relacionados

- `cloud/amazon/AWS.md`: conceptos generales de AWS e IAM.
- `cloud/amazon/AWS_ALB.md`: autenticación con Cognito en un Application Load Balancer.
- `cloud/amazon/AWS-Lambda.md`: triggers Lambda de Cognito.
- `cloud/amazon/AWS_Bedrock.md`: AgentCore, cuyas solicitudes de autenticación aparecen en la lista de precios de Cognito.
- `server/Identity_IAM/Identity_Access_Management.md`: conceptos de IAM.
- `architecture/guias-conceptuales/ilustracciones/sso-oauth-oidc-saml.md`: SSO, OAuth, OIDC y SAML.
- `architecture/seguridad/seguridad-aplicativa/authentication.md` y `authorization.md`: autenticación y autorización en aplicaciones.
