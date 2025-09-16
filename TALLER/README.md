EADME: Aplicaciones de Escritorio con Tkinter 

Este repositorio contiene dos aplicaciones de escritorio desarrolladas en Python utilizando la librería Tkinter. Ambas aplicaciones son proyectos independientes que demuestran diferentes funcionalidades de interfaces gráficas. 
📋 Contenido 

     Gestor de Recetas 
     Juego de Adivinanza 
     Requisitos del Sistema 
     Instalación y Ejecución 
     Características Técnicas 
     Licencia 
     

🍕 Gestor de Recetas 
Descripción 

Aplicación de escritorio para gestionar recetas de cocina. Permite agregar, visualizar y eliminar recetas junto con sus ingredientes. 
Características 

     Gestión de recetas: Agregar nuevas recetas con nombre e ingredientes
     Visualización: Consultar ingredientes de cada receta
     Eliminación: Quitar recetas del sistema
     Interfaz intuitiva: Diseño simple con menú desplegable
     Validación de datos: Verifica que los campos estén completos antes de guardar
     

Cómo usar 

     Ingrese el nombre de la receta en el campo correspondiente
     Añada los ingredientes separados por comas
     Presione "Agregar receta" para guardar
     Seleccione una receta de la lista para ver sus ingredientes o eliminarla
     

🎯 Juego de Adivinanza 
Descripción 

Juego interactivo donde el usuario debe adivinar un número secreto entre 1 y 100 en un máximo de 10 intentos. 
Características 

     Generación aleatoria: Número secreto diferente en cada partida
     Sistema de intentos: Límite de 10 oportunidades
     Pistas de juego: Indica si el número es mayor o menor
     Control de flujo: Deshabilita controles al finalizar el juego
     Menú de juego: Opciones para iniciar nuevo juego y salir
     Validación de entrada: Verifica que el número esté en el rango válido
     

Cómo usar 

     Inicie un nuevo juego desde el menú "Juego > Nuevo Juego"
     Ingrese un número entre 1 y 100 en el campo de texto
     Presione "Adivinar" para enviar su intento
     Reciba pistas sobre si el número es mayor o menor
     Gane si adivina el número antes de agotar los 10 intentos
     

💻 Requisitos del Sistema 

     Python 3.x (recomendado Python 3.6 o superior)
     Tkinter: Generalmente incluido en la instalación estándar de Python
     Sistema Operativo: Windows, macOS o Linux
     

🚀 Instalación y Ejecución 

     

    Clonar el repositorio (si aplica): 
    bash
     
     

 
1
2
git clone <URL-del-repositorio>
cd <nombre-del-directorio>
 
 
 
 

Ejecutar las aplicaciones: 

     Para el Gestor de Recetas:
    bash
     
     

 
1
python gestor_recetas.py
 
 
 
 Para el Juego de Adivinanza:
bash
 
 

     
    1
    python juego_adivinanza.py
     
     
     
     

 

Dependencias: 

     No se requieren instalaciones adicionales más allá de Python y Tkinter
     Si Tkinter no está instalado (poco común):
    bash
     
     

         
        1
        2
        3
        4
        5
        6
        7
        8
        # En Ubuntu/Debian:
        sudo apt-get install python3-tk

        # En Fedora:
        sudo dnf install python3-tkinter

        # En macOS (generalmente incluido):
        brew install python-tk
         
         
         
         
     

⚙️ Características Técnicas 
Gestor de Recetas 

     Arquitectura: POO con clases Receta y GestorRecetas
     Manejo de datos: Listas para almacenamiento en memoria
     Interfaz: Componentes Tkinter estándar (Entry, Listbox, Button)
     Validación: Verificación de campos vacíos antes de guardar
     Iconos: Soporte para archivos .ico (pizza.ico)
     

Juego de Adivinanza 

     Lógica del juego: Números aleatorios con random.randint()
     Control de estado: Variables globales para seguimiento del juego
     Interfaz dinámica: Habilitación/deshabilitación de controles según estado
     Manejo de errores: Captura de excepciones para entradas no numéricas
     Iconos: Soporte para archivos .ico (icon.ico)
     

Comunes a ambas aplicaciones 

     Menús desplegables: Implementación de menús con opciones
     Diálogos modales: Uso de messagebox para notificaciones
     Manejo de eventos: Binding de funciones a eventos de widgets
     Código limpio: Separación de lógica e interfaz
     Comentarios: Documentación en español para funciones clave
     

📄 Licencia 

Este proyecto está bajo la Licencia MIT. Para más detalles, consulte el archivo LICENSE  (si está incluido). 

Desarrollado por: Juan Jose Restrepo Alvarez
Versión de Python: Compatible con Python 3.6+
Última actualización: [Fecha de la última modificación] 
