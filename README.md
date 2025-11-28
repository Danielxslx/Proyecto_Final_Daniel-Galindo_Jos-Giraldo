[README.md](https://github.com/user-attachments/files/23811934/README.md)
# 🚚 Sistema de Gestión de Encomiendas

Sistema completo de gestión de encomiendas que implementa **6 patrones de diseño** para demostrar buenas prácticas de programación orientada a objetos.

## 📋 Casos de Uso Implementados

### 1. 📦 Registro de Encomiendas
- **Patrones:** DAO + Observer + Decorador
- Registra encomiendas en el sistema
- Aplica servicios adicionales (urgente, frágil, asegurada)
- Notifica automáticamente a observadores

### 2. 🔔 Notificación al Usuario
- **Patrones:** DAO + Observer + Plantilla (Template Method)
- Consulta encomiendas desde la BD
- Cambia estados (EN_TRANSITO, ENTREGADO)
- Envía notificaciones por múltiples canales

### 3. ✏️ Modificar Pedido
- **Patrones:** DAO + Observer + Proxy
- Modifica datos de encomiendas en estado REGISTRADO
- Control de acceso con validación de usuarios
- Auditoría completa de modificaciones

### 4. ❌ Cancelar Pedido
- **Patrones:** DAO + Observer + Singleton
- Cancela encomiendas (excepto las ya entregadas)
- Usa instancia única del sistema
- Notifica cancelación a todos los interesados

---

## 🎨 Patrones de Diseño Implementados

| Patrón | Descripción | Ubicación |
|--------|-------------|-----------|
| **DAO** | Separación de lógica de acceso a datos | `dao/` |
| **Observer** | Notificaciones automáticas a múltiples observadores | `observer/` |
| **Decorador** | Agregar funcionalidades dinámicamente (costos) | `decorador/` |
| **Singleton** | Instancia única del sistema | `singleton/` |
| **Proxy** | Control de acceso y auditoría | `proxy/` |
| **Template Method** | Algoritmo de notificación reutilizable | `plantilla/` |

---

## 📁 Estructura del Proyecto

```
gestion-encomiendas/
├── src/
│   ├── modelos/
│   │   ├── Encomienda.java          # Entidad principal
│   │   └── Cliente.java             # Datos del cliente
│   │
│   ├── dao/                          # PATRÓN DAO
│   │   ├── IEncomiendaDAO.java
│   │   └── EncomiendaDAOImpl.java
│   │
│   ├── observer/                     # PATRÓN OBSERVER
│   │   ├── IObservador.java
│   │   ├── ObservadorEmail.java
│   │   ├── ObservadorSMS.java
│   │   ├── ObservadorApp.java
│   │   └── SujetoEncomienda.java
│   │
│   ├── decorador/                    # PATRÓN DECORADOR
│   │   ├── IEncomienda.java
│   │   ├── EncomiendaBase.java
│   │   ├── DecoradorEncomienda.java
│   │   ├── EncomiendaUrgente.java
│   │   ├── EncomiendaFragil.java
│   │   └── EncomiendaAsegurada.java
│   │
│   ├── singleton/                    # PATRÓN SINGLETON
│   │   └── SistemaEncomiendas.java
│   │
│   ├── proxy/                        # PATRÓN PROXY
│   │   ├── IServicioEncomienda.java
│   │   ├── ServicioEncomiendaReal.java
│   │   └── ProxyServicioEncomienda.java
│   │
│   ├── plantilla/                    # PATRÓN TEMPLATE METHOD
│   │   ├── NotificadorBase.java
│   │   ├── NotificadorEmailImpl.java
│   │   └── NotificadorSMSImpl.java
│   │
│   └── Main.java                     # Aplicación principal
│
├── build/                            # Archivos compilados (.class)
├── build.xml                         # Configuración Ant
└── README.md                         # Este archivo
```

---

## 🛠️ Requisitos

- **Java JDK 8 o superior**
- **Apache Ant** (para compilación)

### Verificar instalación:

```powershell
java -version
javac -version
ant -version
```

---

## 🚀 Compilación y Ejecución

### Opción 1: Usando Apache Ant (Recomendado)

#### Compilar el proyecto:
```powershell
ant compile
```

#### Ejecutar el sistema:
```powershell
ant run
```

#### Limpiar archivos compilados:
```powershell
ant clean
```

#### Recompilar desde cero:
```powershell
ant rebuild
```

#### Ver información del proyecto:
```powershell
ant info
```

### Opción 2: Usando comandos Java directamente

#### Compilar:
```powershell
javac -d build -encoding UTF-8 src/**/*.java
```

#### Ejecutar:
```powershell
java -cp build Main
```

---

## 📖 Guía de Uso

### 1️⃣ Configurar Notificaciones (Recomendado iniciar aquí)

Antes de registrar encomiendas, configure los observadores:
- Opción 5 del menú
- Seleccione "4. Agregar todos" para activar Email, SMS y App

### 2️⃣ Registrar una Encomienda

1. Seleccione opción **1** del menú
2. Ingrese los datos solicitados:
   - ID del cliente (ej: CLI001)
   - Descripción (ej: Documentos importantes)
   - Peso en kg (ej: 2.5)
   - Dirección de destino (ej: Av. Principal #123)
3. Seleccione servicios adicionales:
   - **Urgente:** +$15.00
   - **Frágil:** +20%
   - **Asegurada:** +10%
4. El sistema calculará el costo total y enviará notificaciones

### 3️⃣ Notificar Cambio de Estado

1. Seleccione opción **2** del menú
2. Ingrese el ID de la encomienda
3. Seleccione el nuevo estado:
   - `1` = EN_TRANSITO
   - `2` = ENTREGADO
4. Elija el canal de notificación (Email, SMS, Ambos)

### 4️⃣ Modificar una Encomienda

1. Seleccione opción **3** del menú
2. Ingrese el ID de la encomienda a modificar
3. Ingrese los nuevos datos (o Enter para mantener)
4. Ingrese su usuario para autorización:
   - Usuarios válidos: `admin`, `operador`, `supervisor`
5. El sistema validará permisos y registrará la auditoría

### 5️⃣ Cancelar una Encomienda

1. Seleccione opción **4** del menú
2. Ingrese el ID de la encomienda
3. Confirme la cancelación (`s` o `n`)
4. El sistema notificará a todos los observadores

### 6️⃣ Ver Auditoría

Seleccione opción **7** para ver el registro completo de modificaciones con:
- Fecha y hora
- Usuario que realizó la acción
- ID de encomienda afectada
- Resultado de la operación

---

## 🧪 Ejemplo de Flujo Completo

```
1. Configurar notificaciones → Opción 5 → Agregar todos

2. Registrar encomienda:
   - Cliente: CLI001
   - Descripción: Laptop
   - Peso: 3 kg
   - Destino: Calle 10 de Agosto
   - Urgente: Sí
   - Frágil: Sí
   - Costo: $50.40

3. Modificar encomienda #1:
   - Usuario: admin
   - Nueva descripción: Laptop + Accesorios
   - Nuevo peso: 3.5 kg

4. Notificar cambio de estado:
   - Encomienda #1
   - Nuevo estado: EN_TRANSITO
   - Canal: Email + SMS

5. Ver auditoría:
   - Revisar log de modificaciones

6. Cancelar encomienda #1:
   - Confirmar cancelación
   - Ver notificaciones enviadas
```

---

## 🎯 Ventajas de los Patrones Implementados

### ✅ Patrón DAO
- Fácil cambiar de lista en memoria a BD real (MySQL, PostgreSQL)
- Lógica de negocio independiente de persistencia

### ✅ Patrón Observer
- Notificaciones automáticas sin acoplamiento
- Fácil agregar nuevos canales de notificación

### ✅ Patrón Decorador
- Costos adicionales sin modificar clase base
- Combinaciones flexibles de servicios

### ✅ Patrón Singleton
- Una sola instancia del sistema
- Control centralizado y consistente

### ✅ Patrón Proxy
- Control de acceso con validación de usuarios
- Auditoría transparente de operaciones

### ✅ Patrón Template Method
- Algoritmo de notificación reutilizable
- Fácil agregar nuevos canales manteniendo estructura

---

## 🐛 Solución de Problemas

### Error: "No se encuentra javac"
```powershell
# Verificar que JAVA_HOME esté configurado
echo $env:JAVA_HOME

# Agregar Java al PATH si es necesario
$env:PATH += ";C:\Program Files\Java\jdk-XX\bin"
```

### Error: "No se encuentra ant"
```powershell
# Instalar Apache Ant
# Descargar desde: https://ant.apache.org/bindownload.cgi
# Configurar ANT_HOME y agregarlo al PATH
```

### Error de compilación: "encoding UTF-8"
El proyecto usa UTF-8 para caracteres especiales (tildes, ñ).
El build.xml ya incluye: `encoding="UTF-8"`

---

## 📊 Análisis de Patrones por Caso de Uso

| Caso de Uso | DAO | Observer | Patrón Extra |
|-------------|-----|----------|--------------|
| **Registro** | ✅ registrar() | ✅ Notifica "REGISTRADO" | Decorador (costos) |
| **Notificación** | ✅ obtenerPorId() + actualizar() | ✅ Sistema completo | Plantilla (proceso) |
| **Modificar** | ✅ modificar() | ✅ Notifica "MODIFICADO" | Proxy (control) |
| **Cancelar** | ✅ cancelar() | ✅ Notifica "CANCELADO" | Singleton (instancia) |

---

## 👥 Usuarios Autorizados (Patrón Proxy)

Para modificar encomiendas, use estos usuarios:
- `admin`
- `operador`
- `supervisor`

Cualquier otro usuario será rechazado y registrado en auditoría.

---

## 📝 Notas Importantes

1. **Persistencia:** Los datos se almacenan en memoria (lista). Al cerrar, se pierden.
2. **Estados válidos:** REGISTRADO, EN_TRANSITO, ENTREGADO, CANCELADO
3. **Modificación:** Solo encomiendas en estado REGISTRADO
4. **Cancelación:** No se pueden cancelar encomiendas ENTREGADAS
5. **Observadores:** Configure antes de realizar operaciones para ver notificaciones

---

## 🎓 Patrones de Diseño - Referencias

- **DAO:** [Data Access Object Pattern](https://www.oracle.com/java/technologies/dataaccessobject.html)
- **Observer:** Gang of Four - Design Patterns
- **Decorator:** Gang of Four - Design Patterns
- **Singleton:** Gang of Four - Design Patterns
- **Proxy:** Gang of Four - Design Patterns
- **Template Method:** Gang of Four - Design Patterns

---

## 📧 Soporte

Para dudas sobre la implementación, revisar los comentarios en el código fuente.
Cada clase incluye documentación detallada sobre su propósito y uso.

---

**✨ ¡Sistema listo para usar! ✨**

Ejecute: `ant run` y explore todas las funcionalidades.
