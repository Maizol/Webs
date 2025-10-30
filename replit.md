# Car Wash El Profe - Sistema CRM

## Descripción General
Sistema de gestión de clientes (CRM) completo diseñado específicamente para Car Wash El Profe. La aplicación optimiza la gestión de reservas, historial de servicios, facturación, inventario y soporte postventa, integrando el modelo de negocio basado en tipología vehicular (Auto, Camioneta, SUV) y servicios premium de detailing.

## Estado del Proyecto
- **Fecha de Última Actualización**: Octubre 2025
- **Versión**: 1.0.0
- **Estado**: MVP completo con todas las características principales implementadas

## Arquitectura

### Stack Tecnológico
**Frontend:**
- React 18 con TypeScript
- Wouter para routing
- TanStack Query (React Query) para gestión de estado
- Shadcn UI + Tailwind CSS para componentes
- Recharts para visualización de datos
- date-fns para manejo de fechas
- Framer Motion para animaciones

**Backend:**
- Express.js con TypeScript
- PostgreSQL (Neon) para base de datos
- Drizzle ORM para consultas y migraciones
- Zod para validación de datos

### Estructura de Datos

**Entidades Principales:**
1. **Customers (Clientes)**: Información de clientes con historial completo
2. **Vehicles (Vehículos)**: Registro de vehículos por cliente con tipología
3. **Services (Servicios)**: Catálogo de servicios con precios por tipo de vehículo
4. **Bookings (Reservas)**: Sistema de agendamiento con estados de seguimiento
5. **Inventory (Inventario)**: Control de stock con alertas automáticas
6. **Invoices (Facturas)**: Facturación con soporte para múltiples métodos de pago
7. **Memberships (Membresías)**: Sistema de suscripciones y beneficios
8. **Messages (Mensajes)**: Comunicación interna del equipo

### Características Implementadas

#### Gestión de Clientes
- CRUD completo de clientes
- Perfiles detallados con información de contacto
- Asociación de múltiples vehículos por cliente
- Búsqueda y filtrado en tiempo real

#### Gestión de Vehículos
- Registro por tipología (Auto, Camioneta, SUV)
- Vinculación con clientes
- Historial de servicios por vehículo
- Información detallada (marca, modelo, placa, año, color)

#### Catálogo de Servicios
- Servicios categorizados (Básico, Premium, Detailing)
- Precios diferenciados por tipo de vehículo
- Duración estimada por servicio
- Activación/desactivación de servicios

#### Sistema de Reservas
- Calendario interactivo para agendar citas
- Estados de reserva (Pendiente, Confirmada, En Proceso, Completada, Cancelada)
- Asignación de empleados
- Vista detallada con información de cliente, vehículo y servicio

#### Control de Inventario
- Gestión de productos e insumos
- Alertas automáticas de stock bajo
- Seguimiento de proveedores
- Organización por categorías
- Indicadores visuales de nivel de stock

#### Facturación
- Generación de facturas con numeración automática
- Soporte para múltiples métodos de pago (Efectivo, Yape, Plin, Tarjeta, Transferencia)
- Cálculo automático de IGV (18%)
- Sistema de descuentos
- Estados de pago (Pendiente, Pagado, Parcial, Vencido)

#### Membresías
- Planes de suscripción personalizables
- Seguimiento de servicios incluidos y usados
- Descuentos por membresía
- Control de vigencia

#### Mensajería Interna
- Sistema de comunicación entre empleados
- Notificaciones de mensajes no leídos
- Historial de mensajes

#### Dashboard y Reportes
- Métricas clave del negocio
- Gráficos de ingresos mensuales
- Análisis de servicios más solicitados
- Distribución de reservas
- KPIs principales (ingresos, clientes, reservas, stock)

### Sistema de Diseño

**Colores Principales:**
- Primary: `205 85% 50%` (Azul profesional)
- Estados:
  - Pendiente: `35 90% 55%` (Naranja)
  - Confirmada: `205 85% 50%` (Azul)
  - En Proceso: `265 75% 60%` (Púrpura)
  - Completada: `145 65% 45%` (Verde)
  - Cancelada: `0 0% 50%` (Gris)

**Tipografía:**
- Familia principal: Inter
- Familia monoespaciada: JetBrains Mono (para códigos, placas, IDs)

**Características de Diseño:**
- Modo oscuro completo
- Diseño responsivo (Desktop, Tablet, Mobile)
- Sidebar colapsable
- Estados de carga con animaciones sutiles
- Estados vacíos informativos
- Feedback visual para todas las acciones

### APIs Implementadas

**Clientes:**
- `GET /api/customers` - Listar todos los clientes
- `GET /api/customers/:id` - Obtener cliente por ID
- `POST /api/customers` - Crear nuevo cliente
- `PATCH /api/customers/:id` - Actualizar cliente
- `DELETE /api/customers/:id` - Eliminar cliente

**Vehículos:**
- `GET /api/vehicles` - Listar todos los vehículos
- `POST /api/vehicles` - Registrar nuevo vehículo
- `PATCH /api/vehicles/:id` - Actualizar vehículo
- `DELETE /api/vehicles/:id` - Eliminar vehículo

**Servicios:**
- `GET /api/services` - Listar servicios
- `POST /api/services` - Crear servicio
- `PATCH /api/services/:id` - Actualizar servicio
- `DELETE /api/services/:id` - Eliminar servicio

**Reservas:**
- `GET /api/bookings` - Listar reservas (con detalles completos)
- `POST /api/bookings` - Crear nueva reserva
- `PATCH /api/bookings/:id/status` - Actualizar estado
- `DELETE /api/bookings/:id` - Eliminar reserva

**Inventario:**
- `GET /api/inventory` - Listar productos
- `POST /api/inventory` - Agregar producto
- `PATCH /api/inventory/:id` - Actualizar stock
- `DELETE /api/inventory/:id` - Eliminar producto

**Facturas:**
- `GET /api/invoices` - Listar facturas (con items)
- `POST /api/invoices` - Crear factura

**Membresías:**
- `GET /api/memberships` - Listar membresías
- `POST /api/memberships` - Crear membresía

**Mensajes:**
- `GET /api/messages` - Listar mensajes
- `POST /api/messages` - Enviar mensaje
- `PATCH /api/messages/:id/read` - Marcar como leído

### Configuración del Proyecto

**Variables de Entorno Requeridas:**
- `DATABASE_URL` - URL de conexión a PostgreSQL (configurada automáticamente)
- `PGHOST`, `PGPORT`, `PGUSER`, `PGPASSWORD`, `PGDATABASE` - Credenciales de BD

**Variables de Entorno Opcionales (Próximas Fases):**
- `STRIPE_SECRET_KEY` - Para integración de pagos con Stripe
- `VITE_STRIPE_PUBLIC_KEY` - Clave pública de Stripe para el frontend

### Scripts Disponibles
- `npm run dev` - Iniciar servidor de desarrollo (frontend + backend)
- `npm run db:push` - Sincronizar schema de BD
- `npm run db:push --force` - Forzar sincronización de schema

### Flujos de Usuario Principales

1. **Registro de Cliente y Vehículo:**
   - Crear cliente con información completa
   - Registrar vehículo(s) asociado(s)
   - Visualizar en dashboard

2. **Creación de Reserva:**
   - Seleccionar cliente
   - Elegir vehículo del cliente
   - Seleccionar servicio
   - Definir fecha y hora
   - Asignar empleado (opcional)

3. **Gestión de Inventario:**
   - Agregar productos con stock
   - Definir niveles mínimos
   - Recibir alertas automáticas
   - Actualizar cantidades

4. **Facturación:**
   - Generar factura desde reserva completada
   - Seleccionar método de pago
   - Calcular total con IGV
   - Aplicar descuentos si corresponde

### Próximas Fases (Roadmap)

**Fase 2 - Integraciones de Pago:**
- Integración completa con Yape API
- Integración con Plin API
- Procesamiento de pagos en tiempo real
- Conciliación automática

**Fase 3 - Marketing y Redes Sociales:**
- Publicación automática en redes sociales
- Gestión de campañas promocionales
- Reservas online desde redes sociales
- Sistema de cupones y descuentos

**Fase 4 - Fidelización:**
- Programa de puntos
- Recompensas por frecuencia
- Recomendaciones personalizadas
- Email marketing automatizado

**Fase 5 - Analytics Avanzado:**
- Predicción de demanda
- Análisis de rentabilidad por servicio
- Segmentación de clientes
- Optimización de horarios

### Notas Técnicas

- La aplicación usa PostgreSQL para persistencia completa
- Todas las fechas se manejan con date-fns y locale español
- Los precios se almacenan como `decimal(10,2)` para precisión
- Las relaciones entre entidades están modeladas con Drizzle ORM
- El frontend usa React Query para cache y sincronización
- Todas las mutaciones invalidan cache automáticamente

### Convenciones de Código

- TypeScript estricto en todo el proyecto
- Validación con Zod en backend y frontend
- Nombres de variables y funciones en español para dominio de negocio
- Componentes React funcionales con hooks
- Manejo de errores consistente con try/catch
- Respuestas de API estandarizadas

### Testing

- data-testid en todos los elementos interactivos
- Cobertura de flujos principales de usuario
- Validaciones de formularios
- Manejo de estados de error
