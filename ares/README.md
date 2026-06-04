# ⚙️ ARES — Administrador de Tareas v3.0

Monitor avanzado de procesos y recursos del sistema, construido con **Python** y **PyQt6**.

Diseñado como Trabajo de Campo y Creación (TCC) para la asignatura de Sistemas Operativos.

---

## 📑 Índice

- [Descripción general](#descripción-general)
- [Características principales](#características-principales)
- [Requisitos del sistema](#requisitos-del-sistema)
- [Instalación y ejecución](#instalación-y-ejecución)
- [Arquitectura del proyecto](#arquitectura-del-proyecto)
- [Pestañas de la interfaz](#pestañas-de-la-interfaz)
- [Dependencias](#dependencias)
- [Suite de tests](#suite-de-tests)
- [Soporte multiplataforma](#soporte-multiplataforma)
- [Limitaciones conocidas](#limitaciones-conocidas)
- [Solución de problemas](#solución-de-problemas)
- [Licencia](#licencia)

---

## 📖 Descripción general

**ARES v3.0** es un administrador de tareas de escritorio que expone en tiempo real el estado interno del sistema operativo:

- Procesos activos con detalles de consumo de recursos
- Uso de CPU, RAM, disco y red
- Sensores de hardware (temperatura, velocidad de ventiladores, estado de batería)

El proyecto nació como trabajo académico para demostrar conceptos de Sistemas Operativos (scheduling, manejo de procesos, I/O, memoria virtual) mediante una herramienta funcional y de uso real.

---

## ⚡ Características principales

### Rendimiento optimizado (3–5× respecto a versiones anteriores)

- **MetricsWorker** — Un único hilo de fondo reemplaza múltiples timers de UI. Las pestañas se suscriben a señales de Qt y nunca bloquean el hilo principal.
- **ProcessModel sobre QAbstractTableModel** — Vista virtualizada: solo se renderizan las filas visibles. Sin QTableWidgetItem por celda → 90% menos uso de memoria.
- **Caché con TTL** — En la capa de servicios para evitar llamadas duplicadas a psutil.
- **Intervalos diferenciados** — Métricas de sistema cada 1 s, lista de procesos cada 3 s.

### 🖥️ Monitoreo de procesos detallado

| Campo | Descripción |
|-------|-------------|
| **CPU %** | Uso de procesador por proceso |
| **Mem %** | Porcentaje de RAM consumida |
| **Mem MB** | Uso real de RAM en megabytes (RSS) |
| **Usuario** | Cuenta de usuario propietaria del proceso |
| **I/O Disco** | Megabytes leídos/escritos |
| **Conexiones** | Número de sockets abiertos por proceso |

**Acciones disponibles:** Terminar, terminar con hijos, suspender/reanudar, cambiar prioridad, abrir carpeta, exportar a CSV.

### 🌡️ Sensores de hardware

- Temperaturas de CPU y GPU en tiempo real
- Estado de batería con porcentaje y tiempo restante (portátiles)
- Velocidades de ventiladores en RPM
- Visible desde la pestaña Sistema

### 🌐 Red en tiempo real

- Gráfico de envío/recepción con área rellena
- Tabla de interfaces de red con estado, velocidad y tasas por adaptador
- Contador de conexiones TCP/UDP activas
- Etiquetas de velocidad instantánea en KB/s o MB/s

### 🔔 Sistema de alertas con deduplicación

- Umbrales configurables (advertencia/crítico) para CPU, memoria, disco y GPU
- Alertas deduplicadas durante 60 segundos para evitar spam
- Historial de alertas y opciones de descarte individual o masivo

### 🎨 Tema claro y oscuro

La preferencia del tema persiste entre sesiones usando QSettings nativo del SO.

---

## 🖥️ Requisitos del sistema

| Requisito | Especificación |
|-----------|---|
| **Python** | 3.10 o superior |
| **Sistema Operativo** | Windows 10+ · macOS 10.14 (Mojave)+ |
| **RAM** | ~80 MB en reposo |
| **Permisos** | Usuario estándar* |

*Administrador solo para la pestaña Servicios en Windows.

> **Nota:** ARES puede ejecutarse en Linux, pero no está oficialmente soportado. Algunas funciones (GPU en AMD/Intel, servicios del sistema) pueden no estar disponibles.

---

## 💾 Instalación y ejecución

### Opción 1 — Lanzadores automáticos (recomendado)

Los scripts `run.sh` y `run.bat` crean el entorno virtual e instalan todas las dependencias automáticamente en la primera ejecución.

#### macOS / Linux

```bash
git clone https://github.com/J797-tech/ARES-V3_TCC_SISTEMAS-OPERATIVOS.git
cd ARES-V3_TCC_SISTEMAS-OPERATIVOS/ares
chmod +x run.sh
./run.sh
```

#### Windows (PowerShell o símbolo del sistema)

```batch
git clone https://github.com/J797-tech/ARES-V3_TCC_SISTEMAS-OPERATIVOS.git
cd ARES-V3_TCC_SISTEMAS-OPERATIVOS\ares
.\run.bat
```

O simplemente hacer doble clic en `run.bat` desde el Explorador de archivos.

### Opción 2 — Instalación manual

```bash
# 1. Clonar el repositorio
git clone https://github.com/J797-tech/ARES-V3_TCC_SISTEMAS-OPERATIVOS.git
cd ARES-V3_TCC_SISTEMAS-OPERATIVOS/ares

# 2. Crear y activar entorno virtual
python3 -m venv venv

# macOS / Linux
source venv/bin/activate

# Windows
venv\Scripts\activate

# 3. Instalar dependencias
pip install -r requirements.txt

# 4. Ejecutar la aplicación
python main.py
```

---

## 🏗️ Arquitectura del proyecto

```
ARES-V3/
└── ares/
    ├── main.py                        # Punto de entrada
    ├── requirements.txt               # Dependencias de producción
    ├── requirements-dev.txt           # Dependencias de desarrollo
    ├── run.sh                         # Lanzador para macOS/Linux
    ├── run.bat                        # Lanzador para Windows
    ├── pytest.ini                     # Configuración de la suite de tests
    ├── resources/
    │   ├── style.qss                  # Hoja de estilos — tema claro
    │   └── style_dark.qss             # Hoja de estilos — tema oscuro
    ├── core/
    │   ├── data/                      # Capa de repositorios (acceso a SO)
    │   │   ├── system_repository.py   # CPU, RAM, disco, red, sensores, batería
    │   │   ├── process_repository.py  # Procesos: memoria, usuario, I/O
    │   │   ├── gpu_repository.py      # Detección GPU (NVIDIA/AMD/Intel)
    │   │   ├── alerts_repository.py   # Almacén de alertas en memoria
    │   │   └── services_repository.py # Servicios del SO (solo Windows)
    │   ├── services/                  # Capa de servicios (lógica de negocio)
    │   │   ├── data_worker.py         # Hilo único MetricsWorker
    │   │   ├── system_service.py      # CPU, RAM, disco, red, salud global
    │   │   ├── process_service.py     # Kill, suspend, prioridad, I/O, CSV
    │   │   ├── alerts_service.py      # Umbrales y deduplicación de alertas
    │   │   ├── gpu_service.py         # Encapsulado de información de GPU
    │   │   └── services_service.py    # Servicios del sistema (solo Windows)
    │   └── utils/
    │       └── formatters.py          # Formateadores de datos y colores
    ├── ui/
    │   ├── main_window.py             # Ventana principal + MetricsWorker
    │   ├── tabs/                      # Una pestaña por vista
    │   │   ├── processes_tab.py
    │   │   ├── performance_tab.py
    │   │   ├── network_tab.py
    │   │   ├── system_tab.py
    │   │   ├── alerts_tab.py
    │   │   └── services_tab.py
    │   ├── models/
    │   │   └── process_model.py       # QAbstractTableModel + proxy de filtrado
    │   ├── widgets/
    │   │   ├── process_icon.py        # Ícono del ejecutable del proceso
    │   │   └── resource_card.py       # Tarjeta de métrica reutilizable
    │   └── styles/
    │       ├── theme.py               # Aplicación y persistencia del tema
    │       └── performance_palette.py # Paleta de colores para gráficos
    └── tests/
        ├── test_system_service.py
        ├── test_process_service.py
        ├── test_alerts_service.py
        └── test_formatters.py
```

### Patrón arquitectónico: Tres capas

```
┌──────────────────────────────────────────────┐
│  PRESENTACIÓN  (ui/)                         │
│  Pestañas suscritas a señales Qt             │
├──────────────────────────────────────────────┤
│  SERVICIOS  (core/services/)                 │
│  Lógica de negocio, caché, alertas           │
├──────────────────────────────────────────────┤
│  DATOS  (core/data/)                         │
│  psutil · nvidia-smi · typeperf · profiler   │
└──────────────────────────────────────────────┘
```

---

## 📊 Pestañas de la interfaz

| Pestaña | Contenido |
|---------|----------|
| **⚡ Procesos** | Tabla virtualizada con CPU, Mem %, Mem MB, usuario, estado. Filtros combinados por nombre, usuario y estado. Menú contextual con acciones sobre el proceso. |
| **📈 Rendimiento** | Gráficos en tiempo real de CPU (total y por núcleo), RAM, disco y red. Gráfico de GPU si hay hardware compatible. |
| **🌐 Red** | Gráfico de tráfico de entrada/salida. Tabla de interfaces activas. Contador de conexiones TCP/UDP. |
| **🖥️ Sistema** | Información del equipo (SO y procesador). RAM con desglose (usada, libre, swap, caché). Discos con barra de uso. Sensores de temperatura, batería y ventiladores. Usuarios activos. |
| **🔔 Alertas** | Configuración de umbrales por recurso. Listado de alertas activas con nivel (advertencia/crítico). Historial y opciones de descarte. |
| **⚙️ Servicios** | Lista de servicios del sistema con estado y tipo de inicio. Iniciar y detener servicios. Solo disponible en Windows con permisos de administrador. |

---

## 📦 Dependencias

### Producción (`requirements.txt`)

| Paquete | Versión mínima | Uso |
|---------|---|---|
| **PyQt6** | 6.4.0 | Framework de interfaz gráfica |
| **psutil** | 5.9.0 | Acceso a métricas del SO (CPU, RAM, procesos, red, discos) |
| **pyqtgraph** | 0.13.0 | Gráficos en tiempo real integrados con Qt |

### Desarrollo (`requirements-dev.txt`)

| Paquete | Versión | Uso |
|---------|---|---|
| **pytest** | 8.3.4 | Framework de pruebas |
| **ruff** | 0.9.1 | Linter de código Python |
| **black** | 24.1.1 | Formateador de código |
| **mypy** | 1.8.0 | Verificación de tipos estática |

> **Nota:** ARES no requiere clave de API ni acceso a internet. Toda la información proviene del sistema operativo local.

---

## 🧪 Suite de tests

Los tests cubren las capas de servicios y utilidades (no requieren entorno gráfico).

### Instalación y ejecución

```bash
# Instalar dependencias de desarrollo
pip install -r requirements-dev.txt

# Ejecutar toda la suite
pytest

# Salida detallada
pytest -v

# Filtrar por nombre
pytest -k cpu          # solo tests relacionados con CPU
pytest -k alerts       # solo tests de alertas
pytest -k formatters   # solo tests de formateadores
```

### Cobertura

Los tests están ubicados en el directorio `tests/` y cubren:

- `test_system_service.py` — Métricas de CPU, RAM, disco y red
- `test_process_service.py` — Obtención y manipulación de procesos
- `test_alerts_service.py` — Lógica de umbrales y deduplicación
- `test_formatters.py` — Formateadores de datos y helpers de color

---

## 🌍 Soporte multiplataforma

| Característica | Windows | macOS | Linux |
|---|:---:|:---:|:---:|
| Procesos (CPU, RAM, usuario) | ✅ | ✅ | ✅ |
| Gráficos de rendimiento | ✅ | ✅ | ✅ |
| Red (interfaces y tráfico) | ✅ | ✅ | ✅ |
| Temperatura de CPU | ⚠️* | ⚠️† | ✅ |
| Temperatura de GPU NVIDIA | ✅ | ✅ | ✅ |
| Temperatura de GPU AMD/Intel | ⚠️‡ | ⚠️§ | ❌ |
| Velocidad de ventiladores | ⚠️ | ⚠️ | ✅ |
| Estado de batería | ✅ | ✅ | ✅ |
| Gestión de servicios | ✅ | ❌ | ❌ |
| Íconos de procesos | ✅ | ✅ | ❌ |
| Tema claro/oscuro persistente | ✅ | ✅ | ✅ |

**Leyenda:**
- ✅ Soportado
- ⚠️ Parcial o con limitaciones
- ❌ No disponible

*Requiere drivers  
†Parcial  
‡Requiere typeperf  
§Solo nombre

---

## ⚠️ Limitaciones conocidas

Las siguientes funcionalidades están identificadas como incompletas o con soporte limitado en la versión actual:

### 🔹 Soporte de GPU no-NVIDIA en macOS

La detección en macOS solo obtiene el nombre del chip gráfico mediante `system_profiler`. El porcentaje de uso de GPU no está disponible en macOS sin herramientas de terceros integradas.

### 🔹 Temperatura de CPU en Windows

`psutil` no expone temperaturas de CPU en Windows. Para obtenerlas se requieren drivers de terceros como **Open Hardware Monitor** o **LibreHardwareMonitor**, que no están integrados.

### 🔹 Velocidad de ventiladores en Windows

La API de ventiladores no está implementada para Windows. El campo aparece vacío en la pestaña Sistema cuando se ejecuta en ese SO.

### 🔹 Pestaña Servicios — solo Windows

La gestión de servicios del sistema (iniciar, detener, consultar estado) está implementada únicamente para Windows mediante `psutil.win_service_iter`.

### 🔹 Soporte de Linux no oficial

El código puede ejecutarse en Linux (y algunas métricas como temperaturas y ventiladores funcionan mejor que en Windows), pero no es un objetivo declarado del proyecto.

### 🔹 Íconos de procesos en Linux

La extracción del ícono del ejecutable está implementada para Windows y macOS (.app bundles). En Linux los procesos se muestran sin ícono.

### 🔹 Exportación de procesos

La función de exportar la lista de procesos a CSV está implementada en el servicio (`export_processes_csv`), pero la integración completa en la UI (selector de ruta, notificación) está pendiente.

---

## 🔧 Solución de problemas

| Síntoma | Causa probable | Solución |
|--------|---|---|
| GPU no aparece | Drivers desactualizados o no instalados | Instalar drivers oficiales NVIDIA / AMD |
| Access Denied en procesos | Permisos insuficientes en Windows | Ejecutar como Administrador |
| Temperaturas no disponibles | Normal en macOS y Windows sin drivers especiales | Instalar LibreHardwareMonitor (Windows) |
| Servicios no aparecen | Plataforma no soportada o sin permisos | Solo disponible en Windows como Administrador |
| Ventiladores no aparecen | No implementado en Windows | Funcionalidad pendiente |
| Error al importar PyQt6 | Entorno virtual no activado o pip desactualizado | `pip install --upgrade pip && pip install -r requirements.txt` |

---

## 📄 Licencia

Distribuido bajo la licencia **MIT**. Consulta el archivo `LICENSE` para más detalles.

---

**Proyecto desarrollado como Trabajo de Campo y Creación (TCC) para la asignatura de Sistemas Operativos.**
