# Supermercado ERP

Sistema de gestión para supermercados: ventas, cajas, stock, compras, proveedores, clientes con cuenta corriente y reportes.

## Tecnologías

- .NET 11
- API en ASP.NET Core con autenticación JWT
- App de escritorio en Avalonia
- PostgreSQL, con acceso a datos mediante Npgsql

## Estructura

| Carpeta | Contenido |
| --- | --- |
| `SupermercadoERP.Domain` | Entidades |
| `SupermercadoERP.Application` | DTOs e interfaces de los repositorios |
| `SupermercadoERP.Infrastructure` | Repositorios y consultas SQL |
| `SupermercadoERP.Api` | API, autenticación y migraciones |
| `SupermercadoERP.Desktop` | App de escritorio |
| `installer` | Esquema inicial de la base y script de Inno Setup |
| `scripts` | Backup de la base y armado del instalador |

## Cómo correrlo en desarrollo

Requisitos: SDK de .NET 11 y PostgreSQL.

1. Crear la base y cargar el esquema inicial:

   ```
   createdb -U postgres supermercado_erp
   psql -U postgres -d supermercado_erp -f installer/schema.sql
   ```

2. Configurar la conexión `ConnectionStrings:DefaultConnection` para tu PostgreSQL. Se puede hacer con la variable de entorno `ConnectionStrings__DefaultConnection`, sin modificar `appsettings.Development.json`. En PowerShell:

   ```powershell
   $env:ConnectionStrings__DefaultConnection = "Host=localhost;Port=5432;Database=supermercado_erp;Username=USUARIO;Password=CLAVE"
   ```

3. Desde esa misma terminal, levantar la API, que queda en `http://localhost:5254`:

   ```
   dotnet run --project SupermercadoERP.Api --launch-profile http
   ```

   Al arrancar aplica las migraciones pendientes. Para comprobar que se conecta a la base: `http://localhost:5254/api/v1/health`.

4. En otra terminal, abrir la app de escritorio:

   ```
   dotnet run --project SupermercadoERP.Desktop
   ```

   Si la base no tiene usuarios, hay que crear primero el administrador inicial.

## Migraciones

Los cambios de esquema van en `SupermercadoERP.Api/Migrations`, en un archivo `.sql` nuevo con el número siguiente (por ejemplo, `007_descripcion.sql`). La API los aplica en orden al arrancar y registra cada uno en la tabla `schema_migrations`. No hay que modificar una migración que ya se aplicó.

## Instalador de Windows

`scripts/build-installer.sh` publica la API y la app, descarga PostgreSQL portable y arma el instalador. Está pensado para Linux, con Wine e Inno Setup.
