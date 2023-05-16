# CU-05 Agregar videojuego a la WishList
## Descripción de Caso de Uso
<html>
    <table>
        <tbody>
            <tr>
                <td><strong>Nombre</strong></td>
                <td>CU-05 Agregar videojuego a la WishList</td>
            </tr>
            <tr>
                <td><strong>Descripción</strong></td>
                <td>El usuario puede agregar a su apartado “WishList” los videojuegos que le gusten o que desee comprar más tarde.</td>
            </tr>
            <tr>
                <td><strong>Actores</strong></td>
                <td>Usuario</td>
            </tr>
            <tr>
                <td><strong>Precondición</strong></td>
                <td>El usuario debe haber iniciado sesión y colocarse en la “Interfaz de Inicio” o de cualquier plataforma.</td>
            </tr>
            <tr>
                <td><strong>Flujo normal</strong></td>
                <td>
                    <p>1. El usuario <u>da clic</u> en el botón “Agregar a la WishList” en forma de corazón en el área del videojuego.</p>
                    <p>2. El sistema <u>verifica</u> que tenga conexión con la Base de Datos, <u>recupera</u> la WishList del usuario y <u>agrega</u> el videojuego, finalmente <u>verifica</u> la agregación y <u>muestra</u> un mensaje de “Videojuego agregado exitosamente a su WishList” <strong>(FA-01) (Ex-01)</strong>.</p>
                </td>
            </tr>
            <tr>
                <td><strong>Flujo alternativo</strong></td>
                <td>
                    <p>FA-01 “No se agregó el videojuego a la WishList”:</p>
                    <p>4. El sistema <u>verifica</u> que el videojuego no se agregó a la lista y <u>muestra</u> un mensaje de "No se pudo agregar el Videojuego a su WishList. Por favor, intente más tarde" y vuelve al paso 1 del flujo normal.</p>
                </td>
            </tr>
            <tr>
                <td><strong>Excepciones</strong></td>
                <td>
                    <p>Ex-01 “Pérdida de conexión a la Base de Datos”:</p>
                    <p>4. El sistema <u>verifica</u> la conexión con la Base de Datos, al no tener comunicación <u>establece</u> una conexión perdida, y <u>muestra</u> un mensaje de "Se perdió la conexión con la Base de Datos. Por favor, intente más tarde".</p>
                </td>
            </tr>
            <tr>
                <td><strong>Postcondiciones</strong></td>
                <td>El usuario podrá guardar los videojuegos de su gusto para mantenerlos o para comprarlos posteriormente sin necesidad de buscarlos a profundidad sino con un acceso directo.</td>
            </tr>
        </tbody>
    </table>
</html>

***

## Diagrama de Robustez
![Diagrama de Robustez CU-05](https://github.com/LiamPSxd/Respawn/assets/112488911/b4bb61d3-c5c4-4185-b2f8-e4e9f08b8476)

***

## Diagrama de Secuencia
![Diagrama de Secuencia CU-05](https://github.com/LiamPSxd/Respawn/assets/112488911/6e197660-fb6f-456f-86b1-24c9f040042e)

***

## Diagrama de Clases
![Diagrama de Clase CU-05](https://github.com/LiamPSxd/Respawn/assets/112488911/809413b7-d7a4-43d0-a1a9-5a48bd916046)

***

## Descripción de Casos de Prueba
<html>
    <table>
        <tbody>
            <tr>
                <td><strong>No.</strong></td>
                <td><strong>Condiciones de Entrada</strong></td>
                <td><strong>Entradas</strong></td>
                <td><strong>Salidas Esperadas</strong></td>
                <td><strong>Condiciones de Salida</strong></td>
                <td><strong>Observaciones</strong></td>
            </tr>
            <tr>
                <td>C1</td>
                <td>El usuario quiere guardar algún videojuego en su WishList</td>
                <td>Da clic en "Agregar a la WishList"</td>
                <td>El sistema muestra un mensaje de confirmación: "Videojuego agregado exitosamente a su WishList"</td>
                <td>El Videojuego es agregado a la lista de WishList del usuario, donde podrá ser visualizado en su respectivo apartado "WishList"</td>
                <td>Salida esperada</td>
            </tr>
            <tr>
                <td>C2</td>
                <td>El usuario quiere guardar algún videojuego en su WishList</td>
                <td>Da clic en "Agregar a la WishList"</td>
                <td>El sistema muestra un mensaje de confirmación: "Videojuego agregado exitosamente a su WishList"</td>
                <td>El sistema muestra un mensaje de error: "No se pudo agregar el Videojuego a su WishList. Por favor, intente más tarde"</td>
                <td>Se obtuvo el error debido a que el sistema verificó que no se añadió el Videojuego a la lista</td>
            </tr>
            <tr>
                <td>C3</td>
                <td>El usuario quiere guardar algún videojuego en su WishList</td>
                <td>Da clic en "Agregar a la WishList"</td>
                <td>El sistema muestra un mensaje de confirmación: "Videojuego agregado exitosamente a su WishList"</td>
                <td>El sistema muestra un mensaje de error: "Se perdió la conexión con la Base de Datos. Por favor, intente más tarde"</td>
                <td>Se obtuvo el error debido a que no se tuvó conexión con la Base de Datos</td>
            </tr>
        </tbody>
    </table>
</html>