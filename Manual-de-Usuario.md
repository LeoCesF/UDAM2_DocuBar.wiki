# 📖 Manual de Usuario

Bienvenido a la guía oficial de la aplicación. Este documento está diseñado para ayudarle a comprender el flujo de trabajo, resolver dudas y sacar el máximo provecho a todas las funcionalidades del sistema de gestión de pedidos.

## 🗺️ Índice de Contenidos

El recorrido de la aplicación se estructura en las siguientes secciones:

1.  **[Pantalla Principal](#1-pantalla-principal)**
    * Descripción de la Interfaz
    * Funcionalidad y Flujo
2.  **[Pantalla de Nuevo Pedido](#2-pantalla-creación-de-pedido)**
    * Descripción de la Interfaz
    * Flujo de Trabajo
3.  **[Pantalla de Selección de Productos](#3-pantalla-de-selección-de-productos)**
    * Descripción de la Interfaz
    * Interacción y Selección
4.  **[Pantalla de Vista Resumen](#4-pantalla-de-vista-de-resumen)**
    * Descripción de la Interfaz
    * Verificación de Datos

---

## 1. Pantalla Principal

<img width="407" height="858" alt="app_home" src="https://github.com/user-attachments/assets/b7e2de6b-2498-4051-88da-e424f2b83889" />

Esta es la vista de inicio (Landing Screen) que aparece inmediatamente al abrir la aplicación. Su objetivo es ofrecer un panorama general del estado del restaurante.

### 📱 Explicación de la UI (Interfaz de Usuario)
* **Listado de Mesas:** Muestra una lista dinámica de las mesas que tienen actividad actual.
* **Detalles de Mesa:** Cada elemento de la lista indica el número de productos pedidos y el precio final acumulado hasta el momento.
* **Botón de Acción:** Elemento principal para iniciar nuevas operaciones.

### ⚙️ Funcionalidad
La función principal de esta pantalla es actuar como un **Dashboard o Tablero de Control**. Permite visualizar rápidamente qué mesas están ocupadas y el volumen de venta actual. Además, sirve como punto de acceso para navegar hacia la vista de **Creación de pedido**.

---

## 2. Pantalla Creación de Pedido

<img width="406" height="861" alt="app_nuevoPedidoVacio" src="https://github.com/user-attachments/assets/415b4e69-8fd3-4c35-8222-03849d7e0592" />

Esta pantalla es el núcleo operativo para registrar nuevas comandas. Cuenta con estados dinámicos dependiendo de si se han seleccionado productos o no.

### 📱 Explicación de la UI
La interfaz se divide en tres bloques jerárquicos:
1.  **Cabecera:** Campo de texto para introducir el número de mesa.
2.  **Cuerpo:**
    * *Estado Inicial:* Muestra una caja vacía con el mensaje *"No hay productos seleccionados"*.
    * *Con Productos:* Muestra el listado de ítems añadidos.
3.  **Pie de página:**
    * Contenedor con el **Precio Total** estimado.
    * **Botonera de Acción:**
        * `Añadir Producto` y `Cancelar`: Siempre activos.
        * `Ver Resumen` y `Guardar`: Deshabilitados por defecto (se activan al añadir productos).

### ⚙️ Funcionalidad
El flujo de trabajo es lineal e intuitivo:
1.  **Identificación:** El usuario ingresa el número de mesa a registrar.
2.  **Navegación:** Al pulsar **Añadir Producto**, la app redirige a la *Pantalla de Selección*.
3.  **Actualización:** Al regresar con productos seleccionados, el mensaje de "vacío" desaparece y se listan los ítems. El precio total se recalcula automáticamente.
4.  **Finalización:** Los botones `Ver Resumen` y `Guardar` se habilitan, permitiendo revisar la orden o guardarla directamente para volver al menú principal.

> **Vista con productos cargados:**
>
> <img width="404" height="862" alt="app_nuevoPedidoHecho" src="https://github.com/user-attachments/assets/837fa03b-c423-46f3-be47-37adc5364c74" />

---

## 3. Pantalla de Selección de Productos

<img width="405" height="862" alt="app_seleccionProductos" src="https://github.com/user-attachments/assets/41b4bbae-b9d7-4f8d-88cc-668b62b0772d" />

Aquí se encuentra el catálogo completo disponible para añadir a la comanda.

### 📱 Explicación de la UI
* **Lista de Catálogo:** Scroll vertical con todos los productos disponibles.
* **Indicadores Visuales:** Los productos seleccionados se resaltan con un cambio de color en el texto y un **borde verde** distintivo.
* **Controles de Navegación:** Botones para `Cancelar` (descartar cambios) o `Guardar` (confirmar selección).

### ⚙️ Funcionalidad
El sistema utiliza interacciones táctiles simples:
* **Selección:** Tocar un producto activa su contador.
* **Modificación:** Se puede aumentar o disminuir la cantidad de cada ítem.
* **Confirmación:** Al pulsar `Guardar`, los datos se transfieren a la pantalla anterior (*Creación de Pedido*), actualizando el total y la lista de ítems.

---

## 4. Pantalla de Vista de Resumen

<img width="406" height="861" alt="app_resumenPedido" src="https://github.com/user-attachments/assets/3de7509b-0a73-4fbc-80e5-ecbfda34263e" />

Esta vista actúa como el paso final de verificación antes de comprometer el pedido en el sistema.

### 📱 Explicación de la UI
La información se presenta de forma desglosada para facilitar la lectura:
* **Encabezado:** Nombre/Número de la mesa y cantidad total de ítems.
* **Detalle de Línea:** Cada fila especifica: *Nombre del producto | Cantidad | Precio Unitario | Subtotal*.
* **Totalizador:** Suma final del pedido en la parte inferior.
* **Navegación:** Botón de `Volver` para realizar correcciones si fuera necesario.

### ⚙️ Funcionalidad
El objetivo único de esta pantalla es la **auditoría del pedido**. Permite al usuario corroborar que no existen erratas, productos faltantes o cantidades incorrectas antes de guardar definitivamente. Si todo es correcto, el usuario confirma; de lo contrario, puede regresar para editar.

> **Ejemplo de confirmación exitosa:**
>
> <img width="403" height="860" alt="app_confirmado" src="https://github.com/user-attachments/assets/35a82f6f-d611-472e-b08e-55b9e31aee5c" />