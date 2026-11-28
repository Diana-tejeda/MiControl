# 💚 MiControl – Control de Finanzas Personales

Aplicación web para administrar ingresos y gastos personales de manera sencilla, organizada y práctica. Permite registrar movimientos, clasificarlos por categorías, consultar un resumen financiero y exportar el historial a CSV.

## 📌 Descripción

MiControl es un proyecto desarrollado como parte de la asignatura **Programación III**. Su objetivo es facilitar el seguimiento de las finanzas personales mediante una interfaz intuitiva y funcionalidades para gestionar los movimientos económicos.

La aplicación utiliza `localStorage` para guardar los registros en el navegador, por lo que no necesita una base de datos externa.

## ✨ Funcionalidades

- **Registro de movimientos:** agregar ingresos y gastos.
- **Edición y eliminación:** modificar o eliminar movimientos registrados.
- **Categorías dinámicas:** mostrar categorías según el tipo de movimiento.
- **Validaciones:** comprobar los datos antes de guardar.
- **Filtro por categoría:** consultar movimientos de una categoría específica.
- **Resumen financiero:** visualizar ingresos, gastos y balance.
- **Tasa de ahorro:** calcular el porcentaje de ahorro respecto a los ingresos.
- **Exportación CSV:** descargar los movimientos registrados para consultarlos en hojas de cálculo.
- **Almacenamiento local:** conservar los registros mediante `localStorage`.

## 🛠️ Tecnologías utilizadas

| Tecnología | Uso |
|---|---|
| HTML5 | Estructura de la aplicación |
| CSS3 | Diseño y estilos |
| JavaScript | Funcionalidad y lógica |
| localStorage | Almacenamiento local |
| Git | Control de versiones |
| GitHub | Repositorio y colaboración mediante Pull Requests |

## 📁 Estructura del proyecto

```text
MiControl/
├── index.html
├── styles.css
├── app.js
├── README.md
├── .gitignore
└── LICENSE
```

## 🚀 Cómo ejecutar el proyecto

1. Clonar el repositorio:

   ```bash
   git clone https://github.com/Diana-tejeda/MiControl.git
   ```

2. Entrar en la carpeta:

   ```bash
   cd MiControl
   ```

3. Abrir el archivo `index.html` en un navegador web.

También puedes abrir la carpeta del proyecto con Visual Studio Code y ejecutar `index.html` utilizando una extensión como Live Server.

## 🌿 Organización del trabajo con Git Flow

Para organizar el desarrollo se utilizaron las siguientes ramas principales:

- `main`: versión principal del proyecto.
- `dev`: rama de integración del desarrollo.
- `qa`: rama de integración y revisión.
- `feature/transaction-form`: categorías dinámicas.
- `feature/transaction-validation`: validaciones del formulario.
- `feature/category-filter`: filtro por categoría.
- `feature/dashboard-summary`: indicador de tasa de ahorro.
- `feature/transaction-export`: exportación de movimientos a CSV.

Se realizaron **15 Pull Requests**, distribuidos en tres solicitudes por cada una de las cinco ramas de funcionalidades, con destinos `dev`, `qa` y `main`.

## ⚠️ Consideraciones

- Los movimientos se almacenan localmente en el navegador.
- Los datos no se sincronizan automáticamente entre dispositivos.
- Si se elimina el almacenamiento del navegador, los registros podrían perderse.
- No se requiere conexión a una base de datos externa.

## 👩‍💻 Autora

**Diana Tejeda**  
Proyecto académico – Programación III.

## 📄 Licencia

Este proyecto utiliza la licencia MIT. Consulta el archivo [LICENSE](LICENSE) para conocer sus condiciones.

## 🔗 Repositorio

[MiControl en GitHub](https://github.com/Diana-tejeda/MiControl)
