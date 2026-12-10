# Control de asistencias

Aplicación de escritorio en Python para registrar y consultar la asistencia del personal, gestionar equipos y usuarios, y generar reportes estadísticos en PDF. Pensada para una sede con varios módulos de trabajo.

## Funcionalidades

- Inicio de sesión (`Views/ventana_login.py`).
- Carga de asistencia por día y por estudiante/personal.
- Consulta de asistencias y de fallas por equipo.
- Gestión de equipos, sedes y usuarios.
- Módulo estadístico con reportes.
- Eliminación controlada de registros.
- Exportación de reportes a PDF con plantillas HTML (`Pdf/`, `xhtml2pdf`).

## Stack

- Python 3
- CustomTkinter (interfaz de escritorio)
- TkCalendar (selector de fechas)
- libSQL / Turso (`libsql`) como base de datos
- xhtml2pdf y ReportLab para los PDF
- python-dotenv para la configuración
- PyInstaller para el ejecutable

## Estructura

```
main.py                 # abre la ventana de login
db_manager.py           # acceso a la base de datos
sede.py                 # datos de la sede
Views/                  # pantallas: asistencia, equipos, usuarios, estadísticas
Pdf/                    # plantillas HTML, estilos y generación de PDF
build.spec              # configuración de PyInstaller
requirements.txt
```

## Requisitos

- Python 3.10 o superior.
- Credenciales de la base libSQL/Turso en un archivo `.env`.

## Instalación y ejecución

```bash
python -m venv .venv
.venv\Scripts\activate        # Windows
pip install -r requirements.txt
python main.py
```

Crea el `.env` a partir de las claves que usa `db_manager.py` (URL y token de la base). Ese archivo no debe subirse al repositorio.

## Generar el ejecutable

```bash
pyinstaller build.spec
```

## Notas

- El repositorio incluye una copia local de la base de trabajo (`salu-db.sqbpro`, `db.zip`) para pruebas; no son la fuente de verdad.
- Tkinter no se instala con pip: viene con Python en Windows. En Linux puede requerir `python3-tk`.
