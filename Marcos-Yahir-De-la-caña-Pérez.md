A continuación se mostrará la documentacion de los casos de uso elaborados:
# CU - 01 Registrar nuevo usuario
### Tabla de casos de Uso
<html>
    <table>
        <tbody>
            <tr>
                <td><strong>Nombre</strong></td>
                <td>CU-01 Registrar nuevo usuario</td>
            </tr>
            <tr>
                <td><strong>Descripción</strong></td>
                <td>El usuario puede crear una cuenta de usuario en el sistema </td>
            </tr>
            <tr>
                <td><strong>Actores</strong></td>
                <td>Usuario</td>
            </tr>
            <tr>
                <td><strong>Precondición</strong></td>
                <td>El usuario debe estar dentro de la aplicación en la pantalla “Inicio” </td>
            </tr>
            <tr>
                <td><strong>Flujo normal</strong></td>
                <td>
                    <p>1. El usuario <u>da clic</u> en el botón de “Perfil” identificado por un ícono </p>
                    <p>2. El sistema <u>muestra</u> un menú desplegable con las opciones de interacción del perfil de usuario</p>
                    <p>3. El usuario <u>da clic</u> en la opción “Crear cuenta ” </p>
                    <p>4. El sistema <u>redirecciona</u> al usuario a la pantalla "Registro"</p>
                    <p>5. El usuario <u>ingresa</u> sus datos en el formulario y <u>presiona</u> "crear cuenta" (FA-01)</p>
                    <p>6. El sistema <u>valida</u> que no exista el usuario mediante el correo electrónico (EX-01), <u>guarda</u> los datos y <u>crea</u> el perfil del usuario. <u>Redirecciona</u> al usuario a la pantalla de inicio y <u>muestra</u> un mensaje de bienvenida. (EX-02) </p>
                </td>
            </tr>
            <tr>
                <td><strong>Flujo alternativo</strong></td>
                <td>
                    <p>FA-01 “Campos Vacíos”:</p>
                    <p>5. El sistema <u>valida</u> el formulario y <u>muestra</u> un error de "Campos Vacíos". Vuelve al paso 4 del flujo normal </p>
                </td>
            </tr>
            <tr>
                <td><strong>Excepciones</strong></td>
                <td>
                    <p>EX-01 "Usuario Existente"  </p>
                    <p>6. El sistema <u>valida</u> el correo electronico en la base de datos de usuarios, <u>encuentra</u> al usuario y <u>muestra</u> el mensaje "Usuario registrado con el mismo correo, ingresa otra direccion de correo electronico" </p>
                    <p>EX-02 "Error al guardar los datos"</p>
                    <p>6. El sistema <u>valida</u> y <u>muestra</u> un mensaje de "Error al crear la cuenta de usaurio" y <u>redirige</u> a la misma página de "Registro" </p>
                </td>
            </tr>
            <tr>
                <td><strong>Postcondiciones</strong></td>
                <td>El usuario podrá realizar reseñas y comentarios en el contenido del catalogo de juegos, asi mismo, podra realizar compras dentro del sistema</td>
            </tr>
        </tbody>
    </table>
</html>

### Diagrama de Robustez
<p align="center">
  <img src="https://github.com/LiamPSxd/Respawn/assets/112489399/ed2e5f43-a596-42ed-ba47-0711c38f02ee" />
</p>


### Diagrama de Secuencia
<p align="center">
  <img src="https://github.com/LiamPSxd/Respawn/assets/112489399/291f77b1-20ec-4129-9bb0-11ea35919caf" />
</p>

### Diagrama de Clase
<p align="center">
  <img src="https://github.com/LiamPSxd/Respawn/assets/112489399/3de9afd9-4489-490c-bbdc-1680f5328705" />
</p>

# CU - 12 Visualizar caratula
### Tabla de casos de Uso

<html>
    <table>
        <tbody>
            <tr>
                <td><strong>Nombre</strong></td>
                <td>CU-12 Visualizar Carátula</td>
            </tr>
            <tr>
                <td><strong>Descripción</strong></td>
                <td>El usuario puede visualizar la caratula de cualquier videojuego </td>
            </tr>
            <tr>
                <td><strong>Actores</strong></td>
                <td>Usuario</td>
            </tr>
            <tr>
                <td><strong>Precondición</strong></td>
                <td>El usuario debe estar en la pantalla "Inicio" </td>
            </tr>
            <tr>
                <td><strong>Flujo normal</strong></td>
                <td>
                    <p>1. El usuario <u>da clic</u> en el botón de "Catálogo" en el menu superior de la pagina </p>
                    <p>2. El sistema <u>redirige</u> al usuario a la Pantalla "Catálogo" y <u>muestra</u> el listado en forma de tarjetas de los videojuego (FA-.1)(EX-01)</p>
                </td>
            </tr>
            <tr>
                <td><strong>Flujo alternativo</strong>
                </td>
                <td>
                    <P>FA-01: "Visualizar dentro de los detalles del videojuego"</P>
                    <p>3. El usuario <u>da clic</u> en el boton "más detalles" </p>
                    <p>4. El sistema <u>redirecciona</u> al usuario a la ventana "Detalles del videojuego" y <u>muestra</u> la informacion del videojuego y la caratula en primera posicion dentro de un Carousel HTML</p>
                </td>
            </tr>
            <tr>
                <td><strong>Excepciones</strong></td>
                <td>
                    <p>EX-01 "Error del sistema"  </p>
                    <p>2. El sistema <u>muestra</u> muestra un mensaje "Error del sistema al conectar con la base de datos" </p>
                    <p>3.El usuario <u>da clic</u> en el boton "acpetar"</p>
                    <p>El sistema <u>vuelve</u> al paso 1 del flujo normal</p>
                </td>
            </tr>
                  <tr>
                <td><strong>Postcondiciones</strong></td>
                <td>El usuario podrá visualizar las caratulas de cualquier videojuego</td>
            </tr>
        </tbody>
    </table>
</html>

### Diagrama de Robustez
<p align="center">
  <img src="https://github.com/LiamPSxd/Respawn/assets/112489399/7ccb2fec-d894-4e19-b25b-4c500d6c5b71"/>
</p>

### Diagrama de Secuencia
<p align="center">
  <img src="https://github.com/LiamPSxd/Respawn/assets/112489399/532b4757-b53c-4c7c-896e-a0fc04d06746" />
</p>

### Diagrama de Clase
<p align="center">
  <img src="" />
</p>



# CU - 13 Visualizar video del videojuego
### Tabla de casos de Uso

<html>
    <table>
        <tbody>
            <tr>
                <td><strong>Nombre</strong></td>
                <td>CU-13 Mostrar video del Videojuego</td>
            </tr>
            <tr>
                <td><strong>Descripción</strong></td>
                <td>El usuario puede visualizar un video de cualquier videojuego </td>
            </tr>
            <tr>
                <td><strong>Actores</strong></td>
                <td>Usuario</td>
            </tr>
            <tr>
                <td><strong>Precondición</strong></td>
                <td>El usuario debe estar en la interfaz de "Mas detalles" de cualquier videojuego </td>
            </tr>
            <tr>
                <td><strong>Flujo normal</strong></td>
                <td>
                    <p>1. El usuario <u>da clic</u> en el botón "play" del video </p>
                    <p>2. El sistema <u>muestra</u> el el video trailer del videojuego en su seccion  (FA-01)(EX-01)</p>
                </td>
            </tr>
            <tr>
                <td><strong>Flujo alternativo</strong>
                </td>
                <td>
                    <P>FA-01: "Video en pantalla completa"</P>
                    <p>2. El usuario <u>da clic</u> en el icono de "Pantalla completa" ubicado en el cintillo de acciones del video</p>
                    <p>4. El sistema <u>entra</u> en modo pantalla completa y <u>reproduce</u> el video del Videojuego </p>
                </td>
            </tr>
            <tr>
                <td><strong>Excepciones</strong></td>
                <td>
                    <p>EX-01 "Error al cargar el video"  </p>
                    <p>2. El sistema <u>muestra</u> muestra un mensaje "Error al cargar el vieo, Intentalo mas tarde" </p>
                    <p>3.El usuario <u>da clic</u> en el boton "acpetar"</p>
                    <p>El sistema <u>vuelve</u> al paso 1 del flujo normal</p>
                </td>
            </tr>
            <tr>
                <td><strong>Postcondiciones</strong></td>
                <td>
                    <p>El usuario puede reproducir los videos de los vidojuegos</p></td>
            </tr>
        </tbody>
    </table>
</html>

### Diagrama de Robustez
<p align="center">
  <img src="https://github.com/LiamPSxd/Respawn/assets/112489399/5017df49-f497-4639-a2b9-4f9f627901f8" />
</p>

### Diagrama de Secuencia
<p align="center">
  <img src="https://github.com/LiamPSxd/Respawn/assets/112489399/5e59d2ef-088c-4b5d-8a52-841672a66e78" />
</p>

### Diagrama de Clase
<p align="center">
  <img src="https://github.com/LiamPSxd/Respawn/assets/112489399/65998b26-05e9-4d16-8324-bd691bfdc597" />
</p>

# CU - 19 Filtrar por precio de menor a mayor
### Tabla de casos de Uso

<html>
    <table>
        <tbody>
            <tr>
                <td><strong>Nombre</strong></td>
                <td>CU-19 Filtrar por precio de menor a mayor</td>
            </tr>
            <tr>
                <td><strong>Descripción</strong></td>
                <td>El usuario filtrar los videojuegos por su precio de manera ordenada de menor a mayor coste </td>
            </tr>
            <tr>
                <td><strong>Actores</strong></td>
                <td>Usuario</td>
            </tr>
            <tr>
                <td><strong>Precondición</strong></td>
                <td>El usuario debe haber iniciado sesión y colocarse en la interfaz de "Catalogo" </td>
            </tr>
            <tr>
                <td><strong>Flujo normal</strong></td>
                <td>
                    <p>1. El usuario <u>da clic</u> en el componente de multiseleccion "Filtro" </p>
                    <p>2. El sistema <u>muestra</u> una lista de varios filtros</p>
                    <p>3. El usuario <u>selecciona</u> la opcion "Menor a mayor precio" (FA-01)</p>
                    <P>El sistema <u>verifica</u> si tiene conexión a la Base de Datos. <u>Recupera</u> el precio de cada videojuego, los <u>reorganiza</u> de menor a mayor precio, <u>verifica</u> si hubo algun cambio en el orden y <u>muestra</u> un mensaje "Filtro aplicado con éxito" (EX-01)</P>
                </td>
            </tr>
            <tr>
                <td><strong>Flujo alternativo</strong>
                </td>
                <td>
                    <P>FA-01: "El usuario selecciona el mismo filtro mas de una vez"</P>
                    <p>5. El usuario <u>selecciona</u> el mismo filtro</p>
                    <p>4. El sistema <u>verifica</u> que no hubo cambio en reorganizar los videojuego y <u>muestra</u> un mensaje "No se puede aplicar el filtro, por favor intente mas tarde" y <u>regresa</u> al paso 2 del flujo normal</p>
                </td>
            </tr>
            <tr>
                <td><strong>Excepciones</strong></td>
                <td>
                    <p>EX-01 "Pérdida de conexión con la Base de Datos"  </p>
                    <p>5. El sistema <u>recupera</u> la informacion de la divisa y <u>pierde</u> la conexion con la Base de Datos, entonces <u>muestra</u> un mensaje "Se perdio la conexión con la Base de Datos. Por favor, intente mas tarde" </p>
                </td>
            </tr>
            <tr>
                <td><strong>Postcondiciones</strong></td>
                <td>
                    <p>El usuario puede visualizar los videojuegos de manera ordenada de menor a mayor en el filtro especifico de precio</p></td>
            </tr>
        </tbody>
    </table>
</html>

### Diagrama de Robustez
<p align="center">
  <img src="https://github.com/LiamPSxd/Respawn/assets/112489399/fc40fba6-6221-4a57-8e00-9ab6b19ab722" />
</p>

### Diagrama de Secuencia
<p align="center">
  <img src="https://github.com/LiamPSxd/Respawn/assets/112489399/cc4aa8fa-1595-4009-a867-f2e8f9fba0ab" />
</p>

### Diagrama de Clase
<p align="center">
  <img src="https://github.com/LiamPSxd/Respawn/assets/112489399/b2789675-1283-4ab6-ab51-5938fd8780c2" />
</p>


# CU-25 Comprar Videojuego
### Tabla de casos de Uso

<html>
    <table>
        <tbody>
            <tr>
                <td><strong>Nombre</strong></td>
                <td>CU-25 Comprar Videojuego</td>
            </tr>
            <tr>
                <td><strong>Descripción</strong></td>
                <td>El usuario podra comprar en su perfil un videojuego disponible en el catálogo </td>
            </tr>
            <tr>
                <td><strong>Actores</strong></td>
                <td>Usuario</td>
            </tr>
            <tr>
                <td><strong>Precondición</strong></td>
                <td>El usuario debe haber iniciado sesión y colocarse en la interfaz de "Catalogo" </td>
            </tr>
            <tr>
                <td><strong>Flujo normal</strong></td>
                <td>
                    <p>1. El usuario <u>da clic</u> en el boton "Más detalles" ubicado en la tarjeta del videojuego que desea comprar </p>
                    <p>2. El sistema <u>redirecciona</u> al usuario a la pantalla "Detalles del videojuego" en donde se muestra el botón de comprar</p>
                    <p>3. El usuario <u>da clic</u> en el boton "Comprar"</p>
                    <p>4. El sistema <u>redirecciona</u> al usuario a la pantalla "Detalles de compra" en donde <u>muestra</u> la informacion del juego y las acciones a realizar mediante botones</p>
                    <p>5. El usuario <u>selecciona</u> el metodo de pago "Tarjeta" (FA-01)</p>
                    <p>6. El sistema <u>redirecciona</u> al usuario a la pantalla "Tarjetas guardadas"</p>
                    <p>7. El usuario <u>selecciona</u> la tarjeta guardada (FA-02)</p>
                    <p>8. El sistema <u>rediricciona</u> al usuario a la pantalla "CVV"</p>
                    <p>9. El usuario <u>escribe</u> el CVV y <u>da clic</u> en el botón "Confirmar" (EX-01)</p>
                    <P>10. El sistema <u>compara</u> la información guardada con el CVV ingresado, <u>valida</u> la compra y <u>habilita</u> el botón ver ticket</P>
                </td>
            </tr>
            <tr>
                <td><strong>Flujo alternativo</strong>
                </td>
                <td>
                    <P>FA-01: "El usuario selecciona Paypal como metodo de pago"</P>
                    <p>5. El usuario <u>selecciona</u> Paypal como metodo de pago</p>
                    <p>4. El sistema <u>redirecciona</u> al usuario a la pantalla simulada de "Login Paypal"</p>
                    <p>FA-02: "Añadir nueva tarjeta"</p>
                    <p>7. El usuario <u>da clic</u> en la opcion "Agregar tarjeta"</p>
                    <p>8. El sistema <u>redirecciona</u> al usuario al la pantalla "Formulario para Agregar Tarjeta"</p>
                    <p>9. El usuario <u>ingresa</u> los dato de su tarjeta y <u>da clic</u> en "guardar"</p>
                    <p>10. El sistema <u>redirecciona</u> al usuario a la pantalla "Tarjetas guardadas" y <u>continua</u> en el paso 7 del flujo normal</p>
                </td>
            </tr>
            <tr>
                <td><strong>Excepciones</strong></td>
                <td>
                    <p>EX-01 "CVV incorrecto"  </p>
                    <p>10. El sistema <u>comprueba</u> el CVV ingresado por el usuario y <u>muestra</u> mensaje "CVV incorrecto"  </p>
                </td>
            </tr>
            <tr>
                <td><strong>Postcondiciones</strong></td>
                <td>
                    <p>El usuario puede visualizar su ticket de compra y se habilita el boton "Reembolso" al visualizar el videojuego previamente comprado</p></td>
            </tr>
        </tbody>
    </table>
</html>
