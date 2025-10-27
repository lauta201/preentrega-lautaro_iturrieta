🤖 Automatización QA – Preentrega Lautaro Iturrieta
📘 Descripción General

Este proyecto corresponde a la Pre-Entrega del curso de Automatización QA con Python y Selenium, desarrollado por Lautaro Iturrieta.
El objetivo es aplicar los conocimientos adquiridos mediante la automatización de flujos clave en el sitio de pruebas SauceDemo.com

El trabajo se enfoca en construir una base sólida de testing automatizado, utilizando buenas prácticas y una estructura escalable.

🧪 Casos de Prueba Automatizados

Los siguientes escenarios fueron implementados:

Módulo	Escenario	Objetivo
Login	Acceso al sistema	Verificar el inicio de sesión exitoso con credenciales válidas.
Inventario	Validación de interfaz	Comprobar el título de la página, listado de productos y presencia de elementos clave.
Carrito	Interacción con productos	Añadir productos al carrito, validar el contador y confirmar su presencia en la vista del carrito.

⚙️ Tecnologías y Herramientas Utilizadas

Herramienta	Descripción
Python	Lenguaje base del proyecto.
Selenium WebDriver	Automatización e interacción con el navegador.
Pytest	Framework para la ejecución y organización de pruebas.
WebDriver Manager	Gestión automática del driver de Chrome.
Pytest-HTML	Generación de reportes visuales en HTML.
Git & GitHub	Control de versiones y repositorio remoto.

🗂️ Estructura del Proyecto

preentrega-lautaro_iturrieta/
├── test/
│   ├── test_login.py        # Pruebas de inicio de sesión
│   ├── test_inventory.py    # Validaciones de interfaz e inventario
│   └── test_productos.py    # Flujo de carrito y productos
│
├── utils.py                 # Funciones auxiliares (login, inicialización del driver)
├── conftest.py              # Configuraciones y fixtures de Pytest
├── run_tests.py             # Script principal de ejecución
├── report.html              # Reporte HTML generado por Pytest
├── requirements.txt         # Dependencias del proyecto
└── README.md                # Descripción general del proyecto

📊 Reporte de Ejecución

El archivo report.html incluye:

Resumen de los casos de prueba ejecutados

Resultados (passed / failed)

Duración total de la ejecución

Detalles de fallos y trazas de error
