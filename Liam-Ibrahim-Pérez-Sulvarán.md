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
                    <p>2. El sistema <u>verifica</u> que el videojuego no se agregó a la lista y <u>muestra</u> un mensaje de "No se pudo agregar el Videojuego a su WishList. Por favor, intente más tarde" y vuelve al paso 1 del flujo normal.</p>
                </td>
            </tr>
            <tr>
                <td><strong>Excepciones</strong></td>
                <td>
                    <p>Ex-01 “Pérdida de conexión a la Base de Datos”:</p>
                    <p>2. El sistema <u>verifica</u> la conexión con la Base de Datos, al no tener comunicación <u>establece</u> una conexión perdida, y <u>muestra</u> un mensaje de "Se perdió la conexión con la Base de Datos. Por favor, intente más tarde".</p>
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
                <td><strong>Nombre</strong></td>
                <td colspan="5"><strong>Agregar videojuego a la WishList</strong></td>
            </tr>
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
<br><br>

# CU-11 Validar sesión al comprar
## Descripción de Caso de Uso
<html>
    <table>
        <tbody>
            <tr>
                <td><strong>Nombre</strong></td>
                <td>CU-11 Validar sesión al comprar</td>
            </tr>
            <tr>
                <td><strong>Descripción</strong></td>
                <td>Para que el usuario pueda realizar la compra de algún videojuego, primero debe iniciar sesión para su validación.</td>
            </tr>
            <tr>
                <td><strong>Actores</strong></td>
                <td>Usuario</td>
            </tr>
            <tr>
                <td><strong>Precondición</strong></td>
                <td>El usuario debe estar colocado en la “Interfaz del Videojuego” para realizar su respectiva compra.</td>
            </tr>
            <tr>
                <td><strong>Flujo normal</strong></td>
                <td>
                    <p>1. El usuario <u>da clic</u> en el botón de “Comprar”.</p>
                    <p>2. El sistema <u>valida</u> que se tenga una sesión activa con la información de las Cookies almacenadas, <u>recupera</u> la información del videojuego y <u>redirecciona</u> a la “Interfaz de Pago” <strong>(FA-01) (Ex-01)</strong>.</p>
                </td>
            </tr>
            <tr>
                <td><strong>Flujo alternativo</strong></td>
                <td>
                    <p>FA-01 “Inicio de sesión requerido”:</p>
                    <p>2. El sistema <u>valida</u> la sesión del usuario, <u>determina</u> que no tiene una sesión activa y <u>muestra</u> un mensaje de “Necesitas tener una cuenta para continuar, ¿Desea iniciar sesión ahora?”</p>
                    <p>3. El usuario <u>da clic</u> en el botón “Aceptar” sobre el mensaje.</p>
                    <p>4. El sistema <u>redirecciona</u> a la “Interfaz de Inicio de Sesión”.</p>
                </td>
            </tr>
            <tr>
                <td><strong>Excepciones</strong></td>
                <td>
                    <p>Ex-01 “Pérdida de conexión a la Base de Datos”:</p>
                    <p>2. El sistema <u>pierde</u> la conexión con la Base de Datos y <u>no recupera</u> el videojuego, por lo que <u>muestra</u> un mensaje de " Se perdió la conexión con la Base de Datos. Por favor, intente más tarde".</p>
                </td>
            </tr>
            <tr>
                <td><strong>Postcondiciones</strong></td>
                <td>El usuario puede continuar con la compra del videojuego deseado.</td>
            </tr>
        </tbody>
    </table>
</html>

***

## Diagrama de Robustez
![Diagrama de Robustez CU-11](https://github.com/LiamPSxd/Respawn/assets/112488911/cb2c86d8-2dcb-4f08-9444-cfbd736f5713)

***

## Diagrama de Secuencia
![Diagrama de Secuencia CU-11](https://github.com/LiamPSxd/Respawn/assets/112488911/54c12d72-bc6a-44c7-910f-66ec418be3df)

***

## Diagrama de Clases
![Diagrama de Clase CU-11](https://github.com/LiamPSxd/Respawn/assets/112488911/eb52c62b-1b6a-48be-9e49-a395548c4e5b)

***

## Descripción de Casos de Prueba
<html>
    <table>
        <tbody>
            <tr>
                <td><strong>Nombre</strong></td>
                <td colspan="5"><strong>Validar sesión al comprar</strong></td>
            </tr>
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
                <td>El usuario quiere realizar la compra de algún videojuego</td>
                <td>Da clic en "Comprar"</td>
                <td>El sistema redirecciona a la "Interfaz de Pago"</td>
                <td>El sistema redirecciona a la "Interfaz de Pago" para continuar con la compra por medio de la selección del método de pago</td>
                <td>Salida esperada</td>
            </tr>
            <tr>
                <td>C2</td>
                <td>El usuario quiere realizar la compra de algún videojuego</td>
                <td>Da clic en "Comprar"</td>
                <td>El sistema redirecciona a la "Interfaz de Pago"</td>
                <td>El sistema muestra un mensaje de advertencia: "Necesitas tener una cuenta para continuar, ¿Desea iniciar sesión ahora?", y redirecciona a la "Interfaz de Inicio de Sesión"</td>
                <td>Se obtuvo la advertencia debido a que no se tenía una sesión iniciada</td>
            </tr>
            <tr>
                <td>C3</td>
                <td>El usuario quiere realizar la compra de algún videojuego</td>
                <td>Da clic en "Comprar"</td>
                <td>El sistema redirecciona a la "Interfaz de Pago"</td>
                <td>El sistema muestra un mensaje de error: "Se perdió la conexión con la Base de Datos. Por favor, intente más tarde"</td>
                <td>Se obtuvo el error debido a que no se tuvó conexión con la Base de Datos</td>
            </tr>
        </tbody>
    </table>
</html>
<br><br>

# CU-17 Cambiar divisa
## Descripción de Caso de Uso
<html>
    <table>
        <tbody>
            <tr>
                <td><strong>Nombre</strong></td>
                <td>CU-17 Cambiar divisa</td>
            </tr>
            <tr>
                <td><strong>Descripción</strong></td>
                <td>El usuario puede cambiar la moneda o unidad monetaria por la que desee dentro de las opciones disponibles.</td>
            </tr>
            <tr>
                <td><strong>Actores</strong></td>
                <td>Usuario</td>
            </tr>
            <tr>
                <td><strong>Precondición</strong></td>
                <td>El usuario debe haber iniciado sesión y colocarse en la “Interfaz de Inicio”.</td>
            </tr>
            <tr>
                <td><strong>Flujo normal</strong></td>
                <td>
                    <p>1. El usuario <u>da clic</u> en el apartado "Moneda/Peso".</p>
                    <p>2. El sistema <u>muestra</u> las diferentes opciones de divisas disponibles.</p>
                    <p>3. El usuario <u>selecciona</u> la moneda que desee.</p>
                    <p>4. El sistema <u>verifica</u> que tenga conexión con la Base de Datos, <u>recupera</u> y <u>cambia</u> la divisa.
Por último, <u>verifica</u> si se aplicó el cambio por completo y <u>muestra</u> un mensaje de "Moneda aplicada con éxito" <strong>(FA-01) (Ex-01)</strong>.</p>
                </td>
            </tr>
            <tr>
                <td><strong>Flujo alternativo</strong></td>
                <td>
                    <p>FA-01 “No se aplicó la divisa en el sistema”:</p>
                    <p>4. El sistema al <u>verificar</u> que no se aplicó la divisa, <u>muestra</u> un mensaje de "Moneda no aplicada correctamente. Por favor, intente más tarde" y vuelve al paso 3 del flujo normal.</p>
                </td>
            </tr>
            <tr>
                <td><strong>Excepciones</strong></td>
                <td>
                    <p>Ex-01 “Pérdida de conexión a la Base de Datos”:</p>
                    <p>4. El sistema al <u>recuperar</u> la información de las Divisas pierde la conexión con la Base de Datos y <u>muestra</u> un mensaje de "Se perdió la conexión con la Base de Datos. Por favor, intente más tarde".</p>
                </td>
            </tr>
            <tr>
                <td><strong>Postcondiciones</strong></td>
                <td>El usuario podrá cambiar la moneda de la tienda para conocer los precios de los videojuegos, pertenecientes a su país u otro(s).</td>
            </tr>
        </tbody>
    </table>
</html>

***

## Diagrama de Robustez
![Diagrama de Robustez CU-17](https://github.com/LiamPSxd/Respawn/assets/112488911/f2fd6813-1dcb-4ddc-be92-6996464e5971)

***

## Diagrama de Secuencia
![Diagrama de Secuencia CU-17](https://github.com/LiamPSxd/Respawn/assets/112488911/0ac495bf-87d2-4199-afd3-fdded8b79b42)

***

## Diagrama de Clases
![Diagrama de Clase CU-17](https://github.com/LiamPSxd/Respawn/assets/112488911/661d06d6-e4b7-4c96-bb35-d29bf030db83)

***

## Descripción de Casos de Prueba
<html>
    <table>
        <tbody>
            <tr>
                <td><strong>Nombre</strong></td>
                <td colspan="5"><strong>Cambiar divisa</strong></td>
            </tr>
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
                <td>El usuario selecciona una divisa</td>
                <td>Selecciona "Euro"</td>
                <td>El sistema muestra un mensaje de confirmación: "Moneda aplicacada con éxito"</td>
                <td>La divisa se aplica en todo el sistema, cambiando la moneda en los precios, así como la conversión en el mismo</td>
                <td>Salida esperada</td>
            </tr>
            <tr>
                <td>C2</td>
                <td>El usuario selecciona una divisa</td>
                <td>Selecciona "Peso Mexicano"</td>
                <td>El sistema muestra un mensaje de confirmación: "Moneda aplicacada con éxito"</td>
                <td>El sistema muestra un mensaje de error: "Moneda no aplicada correctamente. Por favor, intente más tarde"</td>
                <td>Se obtuvo el error debido a que el sistema no pudo cambiar el precio y simbolo de cada Videojuego</td>
            </tr>
            <tr>
                <td>C3</td>
                <td>El usuario selecciona una divisa</td>
                <td>Selecciona "Dólar Estadounidense"</td>
                <td>El sistema muestra un mensaje de confirmación: "Moneda aplicacada con éxito"</td>
                <td>El sistema muestra un mensaje de error: "Se perdió la conexión con la Base de Datos. Por favor, intente más tarde"</td>
                <td>Se obtuvo el error debido a que no se tuvó conexión con la Base de Datos</td>
            </tr>
        </tbody>
    </table>
</html>
<br><br>

# CU-23 Mostrar videojuegos por categoría
## Descripción de Caso de Uso
<html>
    <table>
        <tbody>
            <tr>
                <td><strong>Nombre</strong></td>
                <td>CU-23 Mostrar videojuegos por categoría</td>
            </tr>
            <tr>
                <td><strong>Descripción</strong></td>
                <td>El usuario puede visualizar los videojuegos de manera categorizada por las diferentes plataformas principales en el área.</td>
            </tr>
            <tr>
                <td><strong>Actores</strong></td>
                <td>Usuario</td>
            </tr>
            <tr>
                <td><strong>Precondición</strong></td>
                <td>El usuario debe haber iniciado sesión y colocarse en la “Interfaz de Inicio”.</td>
            </tr>
            <tr>
                <td><strong>Flujo normal</strong></td>
                <td>
                    <p>1. El usuario <u>da clic</u> a cualquiera de los apartados “Xbox”, “PlayStation”, “Nintendo” o “PC” <strong>(FA-01)</strong>.</p>
                    <p>2. El sistema <u>verifica</u> que tenga conexión con la Base de Datos, <u>recupera</u> y <u>muestra</u> los videojuegos filtrados por su respectivo apartado seleccionado <strong>(Ex-01)</strong>.</p>
                </td>
            </tr>
            <tr>
                <td><strong>Flujo alternativo</strong></td>
                <td>
                    <p>FA-01 “No se seleccionó un apartado”:</p>
                    <p>1. El usuario <u>selecciona</u> un apartado distinto de los anteriores mencionados.</p>
                    <p>2. El sistema <u>redirecciona</u> al respectivo apartado.</p>
                </td>
            </tr>
            <tr>
                <td><strong>Excepciones</strong></td>
                <td>
                    <p>Ex-01 “Pérdida de conexión a la Base de Datos”:</p>
                    <p>2. El sistema al <u>recuperar</u> la información de los Videojuegos pierde la conexión con la Base de Datos y <u>muestra</u> un mensaje de "Se perdió la conexión con la Base de Datos. Por favor, intente más tarde".</p>
                </td>
            </tr>
            <tr>
                <td><strong>Postcondiciones</strong></td>
                <td>El usuario podrá ver los videojuegos de manera filtrada por sus plataformas.</td>
            </tr>
        </tbody>
    </table>
</html>

***

## Diagrama de Robustez
![Diagrama de Robustez CU-23](https://github.com/LiamPSxd/Respawn/assets/112488911/0e893962-5948-44e6-bdc9-f0a114cce60d)

***

## Diagrama de Secuencia
![Diagrama de Secuencia CU-23](https://github.com/LiamPSxd/Respawn/assets/112488911/5f687060-b2f4-4467-beff-48c37a101382)

***

## Diagrama de Clases
![Diagrama de Clase CU-23](https://github.com/LiamPSxd/Respawn/assets/112488911/20531785-14f0-4566-8384-fd0ea992c809)

***

## Descripción de Casos de Prueba
<html>
    <table>
        <tbody>
            <tr>
                <td><strong>Nombre</strong></td>
                <td colspan="5"><strong>Mostrar videojuegos por categoría</strong></td>
            </tr>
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
                <td>El usuario selecciona un apartado</td>
                <td>Selecciona "Xbox"</td>
                <td>El sistema muestra los videojuegos ya categorizados</td>
                <td>El sistema muestra todos los videojuegos con el mismo atributo de plataforma (Xbox)</td>
                <td>Salida esperada</td>
            </tr>
            <tr>
                <td>C2</td>
                <td>El usuario selecciona un apartado</td>
                <td>Selecciona "Ofertas"</td>
                <td>El sistema muestra los videojuegos ya categorizados</td>
                <td>El sistema muestra una lista de videojuegos disponibles con una oferta</td>
                <td>Se obtuvo un resultado diferente al esperado debido a que se seleccionó un apartado no perteneciente a del caso de uso</td>
            </tr>
            <tr>
                <td>C3</td>
                <td>El usuario selecciona un apartado</td>
                <td>Selecciona "Nintendo"</td>
                <td>El sistema muestra los videojuegos ya categorizados</td>
                <td>El sistema muestra un mensaje de error: "Se perdió la conexión con la Base de Datos. Por favor, intente más tarde"</td>
                <td>Se obtuvo el error debido a que no se tuvó conexión con la Base de Datos</td>
            </tr>
        </tbody>
    </table>
</html>
<br><br>

# CU-29 Mostrar videojuego aleatorio
## Descripción de Caso de Uso
<html>
    <table>
        <tbody>
            <tr>
                <td><strong>Nombre</strong></td>
                <td>CU-29 Mostrar videojuego aleatorio</td>
            </tr>
            <tr>
                <td><strong>Descripción</strong></td>
                <td>El usuario puede visualizar una propuesta de videojuego aleatorio estar ubicado en la “Interfaz de Inicio”.</td>
            </tr>
            <tr>
                <td><strong>Actores</strong></td>
                <td>Usuario</td>
            </tr>
            <tr>
                <td><strong>Precondición</strong></td>
                <td>El usuario debe colocarse en la “Interfaz de Inicio”.</td>
            </tr>
            <tr>
                <td><strong>Flujo normal</strong></td>
                <td>
                    <p>1. El usuario <u>da clic</u> en el apartado “Catálogo”.</p>
                    <p>2. El sistema <u>recupera</u> la información de un videojuego de forma aleatoria y <u>muestra</u> el resultado en un mensaje.</p>
                    <p>3. El usuario <u>da clic</u> en el botón “Ver detalles” <strong>(FA-01)</strong>.</p>
                    <p>4. El sistema <u>redirecciona</u> a la “Interfaz del Videojuego” <strong>(Ex-01)</strong>.</p>
                </td>
            </tr>
            <tr>
                <td><strong>Flujo alternativo</strong></td>
                <td>
                    <p>FA-01 “Se seleccionó ‘No me interesa’”:</p>
                    <p>3. El usuario <u>da clic</u> en el botón “No me interesa”.</p>
                    <p>4. El sistema <u>cierra</u> el mensaje y <u>muestra</u> el catálogo de videojuegos.</p>
                </td>
            </tr>
            <tr>
                <td><strong>Excepciones</strong></td>
                <td>
                    <p>Ex-01 “Pérdida de conexión a la Base de Datos”:</p>
                    <p>4. El sistema al <u>recuperar</u> la información del Videojuego pierde la conexión con la Base de Datos y <u>muestra</u> un mensaje de "Se perdió la conexión con la Base de Datos. Por favor, intente más tarde".</p>
                </td>
            </tr>
            <tr>
                <td><strong>Postcondiciones</strong></td>
                <td>El usuario podrá ver algún videojuego “recomendado” por el sistema y posiblemente enganchar su atención en él.</td>
            </tr>
        </tbody>
    </table>
</html>

***

## Diagrama de Robustez
![Diagrama de Robustez CU-29](https://github.com/LiamPSxd/Respawn/assets/112488911/27a85b9a-e6ad-49d7-9b5a-798ba9c5a7fe)

***

## Diagrama de Secuencia
![Diagrama de Secuencia CU-29](https://github.com/LiamPSxd/Respawn/assets/112488911/153012d6-5127-4b25-90d9-54c577807f2f)

***

## Diagrama de Clases
![Diagrama de Clase CU-29](https://github.com/LiamPSxd/Respawn/assets/112488911/194be39b-ef0b-4a93-8205-29fbb328deb1)

***

## Descripción de Casos de Prueba
<html>
    <table>
        <tbody>
            <tr>
                <td><strong>Nombre</strong></td>
                <td colspan="5"><strong>Mostrar videojuego aleatorio</strong></td>
            </tr>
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
                <td>El usuario está colocado en la "Interfaz de Inicio" y selecciona el apartado "Catálogo"</td>
                <td>Selecciona "Ver detalles"</td>
                <td>El sistema muestra en un mensaje un videojuego aleatorio</td>
                <td>El sistema muestra la caratula y el título de un videojuego en un mensaje, posterior a la selección, redirecciona a la "Interfaz del Videojuego"</td>
                <td>Salida esperada</td>
            </tr>
            <tr>
                <td>C2</td>
                <td>El usuario está colocado en la "Interfaz de Inicio" y selecciona el apartado "Catálogo"</td>
                <td>Selecciona "No me interesa"</td>
                <td>El sistema muestra en un mensaje un videojuego aleatorio</td>
                <td>El sistema muestra la caratula y el título de un videojuego en un mensaje, posterior a la selección, cierra el mensaje y muestra el catálogo completo de videojuegos</td>
                <td>Salida de mensaje esperada, pero con la diferencia de selección (cierra el mensaje y muestra catálogo)</td>
            </tr>
            <tr>
                <td>C3</td>
                <td>El usuario está colocado en la "Interfaz de Inicio" y selecciona el apartado "Catálogo"</td>
                <td>Selecciona "Ver detalles"</td>
                <td>El sistema muestra en un mensaje un videojuego aleatorio</td>
                <td>El sistema muestra la caratula y el título de un videojuego en un mensaje, posterior a la selección, redirecciona a la "Interfaz del Videojuego", pero muestra un mensaje de error: "Se perdió la conexión con la Base de Datos. Por favor, intente más tarde"</td>
                <td>Se obtuvo el error debido a que no se tuvó conexión con la Base de Datos</td>
            </tr>
        </tbody>
    </table>
</html>