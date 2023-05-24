# Ameyalli Huerta Mendoza

## CU-03 Cerrar sesión
### Descripción de caso de uso
<html>
    <table>
        <tbody>
            <tr>
                <td><strong>Nombre</strong></td>
                <td>CU-03 Cerrar sesión</td>
            </tr>
            <tr>
                <td><strong>Descripción</strong></td>
                <td>El usuario puede cerrar su sesión de usuario con la finalidad de mantener su privacidad </td>
            </tr>
            <tr>
                <td><strong>Actores</strong></td>
                <td>Usuario</td>
            </tr>
            <tr>
                <td><strong>Precondición</strong></td>
                <td>El usuario debe estar dentro de la aplicación </td>
            </tr>
            <tr>
                <td><strong>Flujo normal</strong></td>
                <td>
                    <p>1. El usuario <u>da clic</u> en el botón de “Perfil” identificado por un ícono </p>
                    <p>2. El sistema <u>muestra</u> un menú desplegable con las opciones de interacción del perfil de usuario</p>
                    <p>3. El usuario <u>da clic</u> en la opción “Cerrar Sesión” </p>
                    <p>4. El sistema <u>muestra</u> al usuario un mensaje de advertencia para confirmar la acción</p>
                    <p>5. El usuario <u>da clic</u> en el botón “Aceptar”  (FA-01)</p>
                    <p>6. El sistema <u>redirecciona</u> al usuario a la ventana “Catálogo” y cierra la sesión del usuario</p>
                </td>
            </tr>
            <tr>
                <td><strong>Flujo alternativo</strong></td>
                <td>
                    <p>FA-01 “Cancelar”:</p>
                    <p>4. El usuario <u>da clic</u> en el botón “Cancelar”</p>
                    <p>5. El sistema <u>redirecciona</u> al usuario a la ventana “Catálogo”</p>
                </td>
            </tr>
            <tr>
                <td><strong>Excepciones</strong></td>
                <td>N/A</td>
            </tr>
            <tr>
                <td><strong>Postcondiciones</strong></td>
                <td>El usuario únicamente no podrá realizar compras ni agregar videojuegos a su WishList </td>
            </tr>
        </tbody>
    </table>
</html>

### Diagrama de secuencia
![image](https://github.com/LiamPSxd/Respawn/assets/112489966/f19990ba-0da0-491d-8413-3b7da48bddd3)
### Diagrama de robustez
![image](https://github.com/LiamPSxd/Respawn/assets/112489966/090e997e-c1eb-46be-9449-a91e525fa59e)
### Diagrama de clases
![clases03](https://github.com/LiamPSxd/Respawn/assets/112489966/1615b675-15d0-4c86-ade5-b6c4acb9e029)
## CU-09 Generar ticket
### Descripción de caso de uso
<html>
<table>
        <tbody>
            <tr>
                <td><strong>Nombre</strong></td>
                <td>CU-9 Generar ticket</td>
            </tr>
            <tr>
                <td><strong>Descripción</strong></td>
                <td>El sistema hará un ticket después de realizar la compra </td>
            </tr>
            <tr>
                <td><strong>Actores</strong></td>
                <td>Usuario</td>
            </tr>
            <tr>
                <td><strong>Precondición</strong></td>
                <td>
                    <p>El usuario debe tener una sesión activa</p>
                    <p>El usuario debe haber realizado una compra y estar en la pantalla de “Compra realizada”</p>
                </td>
            </tr>
            <tr>
                <td><strong>Flujo normal</strong></td>
                <td>
                    <p>1. El usuario <u>da click</u> en “Ver ticket”</p>
                    <p>2. El sistema <u>redirecciona</u> y muestra el ticket con los datos de la compra (Ex–01)</p>
                </td>
            </tr>
            <tr>
                <td><strong>Flujo alternativo</strong></td>
                <td>N/A</td>
            </tr>
            <tr>
                <td><strong>Excepciones</strong></td>
                <td>
                    <p>Ex-01: “Error al recuperar los datos”</p>
                    <p>2. El sistema no puede recuperar los datos y muestra el mensaje “Error en los datos” y regresa a la pantalla de “Compra realizada”</p>
                </td>
            </tr>
            <tr>
                <td><strong>Postcondiciones</strong></td>
                <td>El usuario podrá ver que toda la información sea correcta</td>
            </tr>
        </tbody>
    </table>
</html>

### Diagrama de secuencia
![image](https://github.com/LiamPSxd/Respawn/assets/112489966/d650bdcb-249e-409b-ac28-d3fb6906e5ab)
### Diagrama de robustez
![image](https://github.com/LiamPSxd/Respawn/assets/112489966/c6c07afa-8fa2-42ab-bb7d-f58805f66c64)
### Diagrama de clases
![clases09](https://github.com/LiamPSxd/Respawn/assets/112489966/ae10e335-144f-4b00-b657-f69be8ef1ed9)
## CU-15 Realizar búsqueda
### Descripción de caso de uso
<html>
    <table>
        <tbody>
            <tr>
                <td><strong>Nombre</strong></td>
                <td>CU-15 Realizar búsqueda </td>
            </tr>
            <tr>
                <td><strong>Descripción</strong></td>
                <td>El usuario puede realizar búsquedas de videojuegos </td>
            </tr>
            <tr>
                <td><strong>Actores</strong></td>
                <td>Usuario</td>
            </tr>
            <tr>
                <td><strong>Precondición</strong></td>
                <td>
                    El usuario debe estar en alguna pantalla que tengan una barra de búsqueda
                </td>
            </tr>
            <tr>
                <td><strong>Flujo normal</strong></td>
                <td>
                    <p>1. El usuario <u>ingresa</u> el nombre del videojuego en la barra de búsqueda y da clic en botón
                        de “Buscar” identificado por una lupa</p>
                    <p> 2. El sistema <u>muestra</u> los videojuegos que coincidan o sean similares al nombre ingresado
                        por el usuario (FA-01) (EX-01)</p>
                </td>
            </tr>
            <tr>
                <td><strong>Flujo alternativo</strong></td>
                <td>
                    <p>FA-01: “Búsqueda vacía”</p>
                    <p>2. El sistema muestra un mensaje “Búsqueda vacía”</p>
                    <p>3. El usuario da click en “Aceptar”</p>
                    <p>4. El sistema vuelve al paso 1 del flujo normal</p>
                </td>
            </tr>
            <tr>
                <td><strong>Excepciones</strong></td>
                <td>
                    <p>EX-01: “Error al cargar datos” </p>
                    <p>2. El sistema muestra un mensaje “Error al realizar la búsqueda, por favor inténtalo más tarde”
                    </p>
                    <p>3. El usuario da clic en el botón “Aceptar” </p>
                    <p>4. El sistema vuelve al paso 1 del flujo normal </p>
                </td>
            </tr>
            <tr>
                <td><strong>Postcondiciones</strong></td>
                <td>El usuario podrá visualizar los juegos relacionados con el nombre colocado en la barra de búsqueda
                </td>
            </tr>
        </tbody>
    </table>
</html>

### Diagrama de secuencia
![image](https://github.com/LiamPSxd/Respawn/assets/112489966/c3eba65d-f340-4dfb-bdb8-460ac1afa02d)
### Diagrama de robustez
![image](https://github.com/LiamPSxd/Respawn/assets/112489966/904ea1a6-7d7f-4c20-b896-698b0bc01a39)
### Diagrama de clases
![clases15](https://github.com/LiamPSxd/Respawn/assets/112489966/21e60774-53b8-46c6-869e-752b22271f16)
## CU-21 Calificar videojuego
### Descripción de caso de uso
<html>
<table>
        <tbody>
            <tr>
                <td><strong>Nombre</strong></td>
                <td>CU-21 Calificar videojuego </td>
            </tr>
            <tr>
                <td><strong>Descripción</strong></td>
                <td>El usuario puede calificar un videojuego </td>
            </tr>
            <tr>
                <td><strong>Actores</strong></td>
                <td>Usuario</td>
            </tr>
            <tr>
                <td><strong>Precondición</strong></td>
                <td>
                    El usuario debe estar dentro de la aplicación, haber seleccionado un videojuego del catálogo y haber
                    iniciado sesión previamente
                </td>
            </tr>
            <tr>
                <td><strong>Flujo normal</strong></td>
                <td>
                    <p>1. El usuario da clic en el botón de “Calificar” </p>
                    <p>2. El sistema muestra una pantalla de “Califica este juego” (FA-01)</p>
                    <p>3. El usuario selecciona la calificación mediante un rango de estrellas y selecciona el botón
                        “Guardar calificación” </p>
                    <p>4. El sistema procesa la calificación y la guarda en la base de datos (Ex-01)</p>
                    <p>5. El usuario da click en “Cerrar”</p>
                    <p>6. El sistema redirecciona al usuario a la pantalla anterior donde está el videojuego </p>
                </td>
            </tr>
            <tr>
                <td><strong>Flujo alternativo</strong></td>
                <td>
                    <p>FA-01: Salir sin calificar</p>
                    <p>3. El usuario da click en “Cerrar”</p>
                    <p>4. El sistema redirecciona al usuario a la pantalla anterior donde está el videojuego </p>
                </td>
            </tr>
            <tr>
                <td><strong>Excepciones</strong></td>
                <td>
                    <p>Ex–01: “Error al calificar” </p>
                    <p>4.El sistema valida y muestra un mensaje de “Error al calificar el videojuego” y redirige a la
                        misma página anterior donde está el videojuego </p>
                </td>
            </tr>
            <tr>
                <td><strong>Postcondiciones</strong></td>
                <td>Otros usuarios pueden visualizar la calificación del videojuego para ver si reservarlo o no </td>
            </tr>
        </tbody>
    </table>
</html>

### Diagrama de secuencia
![image](https://github.com/LiamPSxd/Respawn/assets/112489966/d5a6cc1f-6525-45d6-9d01-5428041cc479)
### Diagrama de robustez
![image](https://github.com/LiamPSxd/Respawn/assets/112489966/e9afa0c2-c0fc-4df5-812c-b66c2ba174e7)
### Diagrama de clases
![clases21](https://github.com/LiamPSxd/Respawn/assets/112489966/83605273-6f64-4ebe-84c3-7bc5c55f3dfc)
## CU-27 Solicitar reembolso
### Descripción de caso de uso
<html>
    <table>
        <tbody>
            <tr>
                <td><strong>Nombre</strong></td>
                <td>CU-27 Solicitar reembolso</td>
            </tr>
            <tr>
                <td><strong>Descripción</strong></td>
                <td>El usuario puede reembolsar un videojuego comprado</td>
            </tr>
            <tr>
                <td><strong>Actores</strong></td>
                <td>Usuario</td>
            </tr>
            <tr>
                <td><strong>Precondición</strong></td>
                <td>El usuario debe haber comprado el videojuego que desea reembolsar y estar situado en su pantalla de detalles</td>
            </tr>
            <tr>
                <td><strong>Flujo normal</strong></td>
                <td>
                    <p>1. El usuario <u>da clic</u> en el botón de "Reembolsar"”</p>
                    <p>2. El sistema <u>redirecciona</u> a un formulario con los datos a comprobar de reembolso</p>
                    <p>3. El usuario <u>rellena</u>el formulario y da clic en "Confirmar"</p>
                    <p>4. El sistema <u>comprueba</u> los datos en la base de datos y autoriza el reembolso (EX-01) (FA-01)</p>
                </td>
            </tr>
            <tr>
                <td><strong>Flujo alternativo</strong></td>
                <td>
                    <p>FA-01 "Datos incorrectos":</p>
                    <p>4. El sistema <u>rechaza</u> el reembolso por datos incorrectos y muestra un mensaje "Datos no coincidentes"</p>
                </td>
            </tr>
            <tr>
                <td><strong>Excepciones</strong></td>
                <td>
                  <p>EX-01 "Error en el reembolso":</p>
                  <p>4. El sistema <u>rechaza</u> el reembolso por fallos en la conexión y muestra un mensaje "No se ha podido realizar el reembolso"</p>
              </td>
            </tr>
            <tr>
                <td><strong>Postcondiciones</strong></td>
                <td>El usuario recibe de vuelta el dinero en su cuenta y puede volver a comprar el videojuego</td>
            </tr>
        </tbody>
    </table>
</html>

### Diagrama de secuencia
![27r](https://github.com/LiamPSxd/Respawn/assets/112489966/4f47048c-7baa-4569-a242-66cfbeeb78c0)
### Diagrama de robustez
![27](https://github.com/LiamPSxd/Respawn/assets/112489966/97c09c30-d018-4325-9c12-fd272e2bdf7a)
### Diagrama de clases
![27c](https://github.com/LiamPSxd/Respawn/assets/112489966/cad82204-2c7e-4c2e-a626-8cde64670eb5)