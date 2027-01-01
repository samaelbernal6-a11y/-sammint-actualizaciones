# 💰 SamMint Family Finance

![Versión](https://img.shields.io/badge/Versión-2.1.5-blue)
![Java](https://img.shields.io/badge/Java-21-orange)
![JavaFX](https://img.shields.io/badge/JavaFX-21.0.2-green)
![Licencia](https://img.shields.io/badge/Licencia-MIT-yellow)
![Plataforma](https://img.shields.io/badge/Plataforma-Windows%2010%2B-lightgrey)

> **Sistema de Gestión Financiera Familiar** — Controla ingresos, gastos, metas de ahorro y servicios profesionales desde una sola aplicación de escritorio.

---

## 📖 Descripción

**SamMint Family Finance** es una aplicación de escritorio desarrollada en Java con JavaFX, diseñada para ayudar a las familias a gestionar sus finanzas personales de manera sencilla y profesional. Permite registrar movimientos, establecer metas de ahorro, generar reportes en PDF/Excel, y sincronizar información entre múltiples dispositivos mediante la nube.

---

## ✨ Características Principales

### 🏠 Dashboard Principal
- Saludo personalizado según la hora del día
- Tarjetas de resumen: Ingresos, Gastos, Balance y Movimientos Totales
- Accesos rápidos a las funciones más usadas
- Metas de ahorro en progreso con barras de progreso
- Últimos movimientos registrados

### ➕ Registro de Movimientos
- Registro de **ingresos** y **gastos**
- Categorías predefinidas y personalizables
- Método de pago (efectivo, tarjeta, transferencia, etc.)
- Asociación con metas de ahorro
- Fecha configurable

### 📋 Historial
- Filtros por año, tipo, categoría y texto
- Edición y eliminación de movimientos
- Generación de comprobantes en PDF
- Búsqueda avanzada

### 📊 Reportes
- Reportes mensuales detallados
- Exportación a **PDF** y **Excel**
- Desglose por categorías
- Gráficos visuales

### 🎯 Metas y Retos de Ahorro
- Metas normales con monto objetivo
- **Retos de ahorro** (desafíos divertidos con montos pequeños)
- Botón "⚡ Cumplir Reto" para sumar rápidamente
- Barras de progreso visuales en el inicio

### 💼 Servicios Profesionales
- Gestión de clientes
- Registro de servicios prestados
- Estados: Pendiente / Pagado
- Generación de **cuentas de cobro en PDF**

### 📥 Importación y Exportación
- Importación desde **Excel** (.xlsx)
- Importación de **recibos recurrentes**
- Exportación completa a Excel
- Respaldo automático de la base de datos

### 🔒 Seguridad
- **Bloqueo con PIN** al iniciar la aplicación
- Cada dispositivo tiene su propio PIN
- **Panel de Administrador** protegido con contraseña privada
- Acceso al Panel Admin mediante triple clic en el logo

### ☁️ Sincronización en la Nube (Supabase)
- Sincronización automática de movimientos entre dispositivos
- Cada computador se identifica con un ID único
- Panel Admin muestra datos de todos los dispositivos en tiempo real

### 🎨 Personalización
- **Modo Oscuro / Claro** manual o automático (sincronizado con Windows)
- Foto de perfil personalizable
- Configuración de moneda (COP, USD, EUR, etc.)
- Interfaz moderna y responsive

### 📚 Manual de Usuario Integrado
- 12 secciones con pasos numerados
- Tips visuales de colores
- Índice navegable
- Preguntas frecuentes (FAQ)

---

## 🖥️ Capturas de Pantalla

> *(Agrega aquí las capturas de tu aplicación cuando las tengas disponibles)*

---

## 🚀 Instalación

### Requisitos del Sistema
- **Sistema operativo:** Windows 10 o superior (64 bits)
- **Espacio en disco:** ~200 MB
- **Conexión a internet:** Solo para sincronización en la nube (opcional)

### Pasos de Instalación

1. Ve a la sección [Releases](https://github.com/samaelbernal6-a11y/-sammint-actualizaciones/releases)
2. Descarga el archivo `SamMint_Family_Finance_2.1.5.exe`
3. Ejecuta el instalador (doble clic)
4. Sigue los pasos del asistente
5. ¡Listo! La aplicación se abrirá automáticamente

> 💡 **Nota:** Si ya tienes una versión anterior, el instalador la actualizará manteniendo tus datos.

---

## 🛠️ Desarrollo

### Tecnologías Utilizadas

| Tecnología | Versión | Uso |
|------------|---------|-----|
| Java | 21 | Lenguaje principal |
| JavaFX | 21.0.2 | Interfaz gráfica |
| SQLite | 3.45.1.0 | Base de datos local |
| Apache POI | 5.2.5 | Exportación a Excel |
| iTextPDF | 5.5.13.3 | Generación de PDF |
| Supabase | REST API | Sincronización en la nube |
| Maven | 3.x | Gestión de dependencias |

### Estructura del Proyecto
