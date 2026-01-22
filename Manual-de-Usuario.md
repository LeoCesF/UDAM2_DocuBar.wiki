# Bienvenido al manual de usuario
## Está es su guía para entender y desentrañar todas las dudas sobre está aplicación

El recorrido de la aplicación será el Siguiente
1. Pantalla principal
 1.1 Explicación de la UI
 1.2 Funcionalidad
 1.3 Ejemplos de usos
2. Pantalla nuevo pedido
 2.1 Explicación de la UI
 2.2 Funcionalidad
 2.3 Ejemplos de usos
1. Pantalla selector de ingredientes
 1.1 Explicación de la UI
 1.2 Funcionalidad
 1.3 Ejemplos de usos
1. Pantalla vista resumen 
 1.1 Explicación de la UI
 1.2 Funcionalidad
 1.3 Ejemplos de usos

*** 
## 1 Pantalla principal
<img width="407" height="858" alt="app_home" src="https://github.com/user-attachments/assets/b7e2de6b-2498-4051-88da-e424f2b83889" />

La pantalla principal es lo primero que veremos nada más abrir la aplicación
En esta se muestra una lista con las mesas existentes y con el número de productos pedidos, además de el precio final

La funcionalidad principal de esta pantalla es hacer un resumen de las mesas ocupadas, además que es la que te permite acceder a la vista
de creación de pedido

## 2 Pantalla Creación de pedido
<img width="406" height="861" alt="app_nuevoPedidoVacio" src="https://github.com/user-attachments/assets/415b4e69-8fd3-4c35-8222-03849d7e0592" />

En esta pantalla lo primero que saldrá es un cuadro de texto, debajo de este encontraremos una caja vacía con el texto " No hay productos selecionados", debajo sale un contenedor con el precio total. Debajo de este salen 4 botones, 2 de ellos están activos que son el de añadir producto y el de cancelar, los otros dos, el de ver resumen y guardar estarán deshabilitados

El funcionamiento es sencilo, nada más entrar habrá que insertar el número de la mesa del cual queremos registrar un producto, a continuación navegaremos a la pantalla de Selección de productos, una vez seleccionados los productos serán visibles dónde antes estaba el texto de "No hay productos seleccionados", además el total estimado se modificará mostrando el total actual.
Los 2 botones que estaban desactivados, ahora pasarán a estar activados. Si selecciones el botón "Ver Resumen", nos llevará a una nueva pantalla. Si le damos a guardar, por el contrario guardará el pedido y nos llevará de nuevo a la vista principal
<img width="404" height="862" alt="app_nuevoPedidoHecho" src="https://github.com/user-attachments/assets/837fa03b-c423-46f3-be47-37adc5364c74" />

## 3 Pantalla de Selección de productos
<img width="405" height="862" alt="app_seleccionProductos" src="https://github.com/user-attachments/assets/41b4bbae-b9d7-4f8d-88cc-668b62b0772d" />

En esta pantalla, nada más entrar veremos una lista con todos los productos con los que contamos, además contamos con 2 botones, el botón de cancelar que nos devuelve a la pantalla anterior o el de Guardar, que guardará los productos seleccionados y nos devolverá a la vista de Creación del nuevo pedido

Su funcionamiento es sencillo bastará con tocar encima de uno de los productos para que podamos aumentar o disminuir el contador de un producto, además sabemos que estaremos seleccionando dicho producto por el cambio del color del texto y el reborde verde que se mostrará, haciéndolo fácil de distinguir por el usuario. Una vez seleccionado los productos, volveremos a la vista de Creación de pedido a terminar de gestionar el pedido

## 4 Pantalla de Vista de resumen
<img width="406" height="861" alt="app_resumenPedido" src="https://github.com/user-attachments/assets/3de7509b-0a73-4fbc-80e5-ecbfda34263e" />

En esta pantalla lo primero que se ve es nombre de la mesa y la cantidad de productos que contiene, en la sección de abajo se especifican los productos, la cantidad y el precio del producto y a la derecha el precio total de ese producto. Abajo se verá el total de todo el pedido de la mesa. Por último esta el botón de volver que te permitirá volver a la Creación del pedido

El único funcionamiento de esta vista es ver un resumen de la selección de productos para corroborar que todo este en orden y no falte nada antes de guardar el pedido, así en caso de que haya alguna errata o falte algo, es posible modificar el pedido

<img width="403" height="860" alt="app_confirmado" src="https://github.com/user-attachments/assets/35a82f6f-d611-472e-b08e-55b9e31aee5c" />
