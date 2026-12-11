# Plataforma de sistemas internos Offal — caso de estudio

> Cómo un solo desarrollador reemplazó formularios en papel y planillas en un frigorífico con más de 20 aplicaciones web internas que comparten un login, una base de datos y un pipeline de deploy.

<p align="right"><a href="README.en.md">🇬🇧 English version</a></p>

**Rol:** único desarrollador y responsable (diseño, desarrollo, deploy y soporte). **Empresa:** Offal Exp S.A., Buenos Aires, Argentina. **Período:** 2025 – actualidad.

Este repositorio contiene **solo documentación**. El código de las aplicaciones está en repositorios privados de la empresa.

---

## El problema

Los controles diarios de la planta corrían sobre Microsoft Forms, planillas de Excel, PowerApps y papel: aprobación de etiquetas, ingreso de proveedores, lavado de camiones, registro de choferes, recorridas de mantenimiento, contratos de compras, controles de calidad en expedición. Cada uno tenía su propia lista de usuarios, su propia copia de los datos, y nada se podía cruzar con nada. Los indicadores de gerencia se tipeaban a mano todas las semanas.

## El enfoque

En vez de un monolito o de veinte aplicaciones sin relación, cada sistema sigue **el mismo patrón**. Así un módulo nuevo se arma en días en lugar de semanas, y quien aprende uno puede mantener todos.

```
Usuario ──▶ Portal (una sola página de entrada, tarjetas según permisos)
              │
              ├──▶ App Service del módulo  (inicio de sesión único con Entra ID vía Easy Auth)
              │         ├──▶ acceso.Usuarios / acceso.Permisos   quién es esta persona, qué rol tiene acá
              │         └──▶ esquema propio del módulo            los datos del módulo
              │
              └──▶ Integraciones por módulo:
                     Calidad ───────hybrid connection──▶ SQL del ERP on-premise (maestro de artículos)
                     Logística ───────────────────────▶ SQL del control de accesos, API de GPS
                     Proveedores ─────────────────────▶ APIs REST de terceros (visitas, RRHH)
                     KPI ─────────────────────────────▶ Microsoft Graph (presupuestos en SharePoint)
                     Etiquetas ───────────────────────▶ Azure Blob Storage (adjuntos)
```

### El módulo estándar

| Capa | Elección | Por qué |
|---|---|---|
| Backend | Node.js + Express, un servidor por módulo | Chico, aburrido, fácil de transferir |
| Frontend | React + Vite, servido como archivos estáticos por el mismo Express | Un proceso, un deploy, sin CORS |
| Base de datos | **Una sola base Azure SQL compartida, un esquema por módulo** | Permite consultas entre módulos, el costo se mantiene bajo, ningún módulo toca las tablas de otro |
| Identidad | Azure App Service Authentication (Easy Auth) contra Entra ID | Cero manejo de contraseñas en el código; una sesión para todos los módulos |
| Autorización | Esquema central `acceso`: usuarios, permisos por app, catálogo de apps | Dar de alta a alguien es una fila; el portal y todas las barras leen la misma fuente |
| Hosting | Un App Service Linux por módulo sobre un plan compartido | Aislamiento por módulo, costo compartido |
| Deploy | GitHub Actions al pushear a `main`; `develop` → ambiente de test | Reproducible; el bloque `concurrency` evita los 409 por deploys simultáneos |
| Móvil | PWA donde el usuario está en planta (recorridas de mantenimiento, lavadero) | Sin tienda de aplicaciones, funciona en los celulares de la planta |

Las piezas comunes viven en un repo `plataforma`: plantillas para un módulo nuevo, la barra de dos renglones que usan todos, componente de ayuda contextual, valores seguros por defecto (helmet, rate limiting detrás de proxy), plantilla de PR y configuración de ESLint.

## Los módulos

| Módulo | Usuarios | Qué reemplazó |
|---|---|---|
| Portal | Todos | Favoritos y "¿cuál era el link?" |
| Control de etiquetas (formularios digitales) | Calidad, Sistemas | Circuito de aprobación en papel de las etiquetas técnicas, con firmas en varios pasos y trazabilidad completa |
| Ingreso de proveedores y visitas | Vigilancia, RRHH | Cuaderno de portería; se integra con los sistemas de visitas y de RRHH |
| Control de calidad en expedición | Calidad, Expedición | Checklist en tablilla; lee el maestro de artículos del ERP on-premise y guarda un snapshot por registro |
| Hoja de ruta | Transporte | Hojas de ruta impresas |
| Registro de choferes / logística | Logística | Planilla; se integra con control de accesos y GPS |
| Facturación de viajes | Transporte, Administración | Conciliación manual de viajes de camiones contra las hojas de ruta |
| Contratos de compras | Compras | Registro de contratos en Excel |
| Presupuesto | Gerencia, Administración | Excel mensual en SharePoint, ahora leído por Microsoft Graph |
| KPI de gerencia | Gerencia | Tablero semanal tipeado a mano; ahora lee en vivo de los otros módulos |
| Lavado de camiones y fábrica de hielo (.NET / Blazor) | Lavadero | Registro de lavados en papel; tiempo por etapa, asignación de operarios |
| Rutinas de mantenimiento (sala de máquinas) | Mantenimiento | PowerApp con 14 recorridas por código QR; migrada a un motor de formularios configurable |
| Pañol | Mantenimiento | Préstamos de herramientas en papel |
| Verificación de impresoras y lectores | Sistemas | Control semanal manual de impresoras de etiquetas y lectores de código de barras |
| Usuarios y permisos | Sistemas | Inserts en SQL a mano; ahora una pantalla con auditoría |
| Ingreso a túneles, hielo, calidad | Producción, Calidad | En desarrollo |

## Integraciones que vale la pena mencionar

- **ERP (SQL Server on-premise) desde Azure** por hybrid connection, con una estrategia de snapshot para que las pantallas sigan funcionando cuando el túnel se cae.
- **Control de accesos (Hikvision) → RRHH (Humand)**: middleware por webhook que convierte eventos de puerta en fichadas de entrada y salida.
- **EDI con una cadena de supermercados**: archivos ORDERS de ancho fijo que se bajan por SFTP y se importan en el ERP; conversor de Excel a ORDERS para el equipo comercial.
- **Pesaje industrial**: proyecto de balanza dinámica con rechazo junto a un proveedor de PLC; el ERP expone una vista SQL con los límites de peso por artículo y la balanza informa los pesos por RS-232.
- **Microsoft Graph**: presupuestos leídos directo de SharePoint, sin cargas manuales de Excel.

## Decisiones y lecciones

- **Base compartida con un esquema por módulo** le ganó a "una base por app". Los reportes entre módulos se volvieron triviales y el costo se mantuvo plano. La regla "un módulo nunca toca las tablas de otro" se sostiene por revisión de código, no por el motor, y hasta ahora se cumplió.
- **Identidad central primero.** Antes del esquema `acceso`, cada app tenía su propia tabla de usuarios y dar de alta a alguien era un lío. Pasar a un solo padrón más Easy Auth sacó todo el código de contraseñas de la plataforma.
- **Easy Auth + Front Door muerde en los POST.** El anti-CSRF de Easy Auth rechaza POST sin Referer o con un Host distinto del Origin. Solución: `referrerPolicy: same-origin` y fijar el encabezado de host de origen al dominio propio.
- **Nunca deployar código que asume que una migración ya corrió.** Verificar el esquema primero, tolerar que falte, revisar el log después.
- **Preview antes de mergear.** No hay staging hosteado para cada módulo, así que cada PR va con capturas de la app corriendo en local.
- **`concurrency` en todos los workflows.** Dos pushes seguidos producían 409 desde App Service; el bloque que el workflow generado por Azure no trae lo resolvió.
- **Rate limiting detrás de App Service** necesita un generador de clave que saque el puerto de `X-Forwarded-For`, o cada request cuenta como un cliente nuevo.

## En números

| | |
|---|---|
| Módulos en producción | 15+ |
| Esquemas en la Azure SQL compartida | 12+ |
| App Services | uno por módulo, un solo plan |
| Deploys | GitHub Actions, push a `main` |
| Equipo | 1 desarrollador, con la oficina de Sistemas para infraestructura y soporte |

## Stack

Node.js · Express · React · Vite · SQL Server / Azure SQL · Azure App Service · Entra ID / Easy Auth · GitHub Actions · .NET 9 / Blazor · Python · Microsoft Graph · Hybrid Connections · PWA

---

*Escrito por Roberto Sanabria. Las capturas están editadas donde muestran datos de producción.*
