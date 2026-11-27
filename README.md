# Examen-Final-
# SISTEMA AULALOGIC
## Examen Práctico Integrador – Fundamentos de Algoritmos y Programación

### 1. Información general

- **Proyecto:** SISTEMA AULALOGIC
- **Variante:** E
- **Lenguaje de programación:** Java
- **Entorno de desarrollo:** Visual Studio Code
- **Promedio mínimo de aprobación:** 15 puntos
- **Autor:** [Escribe tu nombre]
- **Fecha:** [Escribe la fecha]

---

### 2. Descripción del proyecto

En esta sección se describe el propósito del sistema AULALOGIC, sus funcionalidades principales y la manera en que permite administrar la información académica de los estudiantes.

[Escribe aquí tu descripción.]

### 3. Objetivo general

[Redacta el objetivo general del proyecto.]

### 4. Objetivos específicos

- Implementar el registro de estudiantes.
- Aplicar validaciones para los datos ingresados.
- Administrar la información académica.
- Calcular indicadores académicos.
- Implementar el almacenamiento de información mediante archivos.

### 5. Estructura del proyecto

```text
Examen-ALP-Apellido-Nombre/
│
├── README.md
│
├── src/
│   ├── Main.java
│   ├── Estudiante.java
│   ├── GestionAcademica.java
│   └── GestorArchivos.java
│
├── datos/
│   └── estudiantes.txt
│
├── docs/
│   └── Analisis.md
│
└── evidencias/
```

### 6. Descripción de las clases

#### 6.1 Estudiante.java

Responsabilidad: representar la información de cada estudiante.

Atributos:
- codigo
- nombre
- notas

Métodos:
- calcularPromedio()
- obtenerNotaMaxima()
- obtenerNotaMinima()
- obtenerEstado()

#### 6.2 GestionAcademica.java

Responsabilidad: administrar los registros académicos.

Documentar aquí los métodos implementados para:
- Registrar estudiantes.
- Listar estudiantes.
- Buscar estudiantes.
- Generar reportes académicos.

#### 6.3 GestorArchivos.java

Responsabilidad: gestionar el almacenamiento de información.

Documentar los métodos utilizados para:
- Guardar registros.
- Leer registros.
- Recuperar información.

#### 6.4 Main.java

Responsabilidad: ejecutar el programa y mostrar el menú principal.

### 7. Funcionamiento del sistema

Documentar las seis opciones del menú:

1. Registrar estudiante.
2. Listar estudiantes.
3. Buscar estudiante.
4. Generar reporte académico.
5. Guardar registros.
6. Salir.

### 8. Reglas de validación

Documentar las validaciones implementadas:

- Control de códigos duplicados.
- Validación de calificaciones.
- Validación de datos ingresados.
- Control de estudiantes registrados.
- Validación del promedio mínimo de aprobación para la variante E.

### 9. Manejo de archivos

Archivo utilizado: `estudiantes.txt`.

Documentar:
- Proceso de escritura.
- Proceso de lectura.
- Recuperación de registros.
- Manejo de excepciones.

### 10. Casos de prueba

| Código | Descripción | Resultado obtenido |
|---|---|---|
| CP01 | Registro de estudiante | [Completar] |
| CP02 | Código duplicado | [Completar] |
| CP03 | Nota fuera de rango | [Completar] |
| CP04 | Promedio mínimo de aprobación | [Completar] |
| CP05 | Búsqueda existente | [Completar] |
| CP06 | Búsqueda inexistente | [Completar] |
| CP07 | Reporte académico | [Completar] |
| CP08 | Guardado y recuperación | [Completar] |

### 11. Evidencias de ejecución

Agregar
