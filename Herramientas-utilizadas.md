## confirm() y alert()
Las funciones de `confirm` y `alert` permiten mostrar popups del navegador al usuario. En el primer caso, se muestran los botones de _aceptar_ y _cancelar_.

## navigator.onLine
Devuelve el status de la conexión del navegador. Retorna un valor de tipo _boolean_, que valdrá _true_ en caso de encontrarse en línea.

## preventDefault() y stopImmediatePropagation()
La función 

## sessionStorage
La propiedad sessionStorage es similar a localStorage, la única diferencia es que la información almacenada en localStorage no posee tiempo de expiración, por el contrario la información almacenada en sessionStorage es eliminada al finalizar la sesión de la página (cerrar la pestaña o el navegador). Los objetos se almacenan junto con una clave o _key_ que permite recuperarlos.

## AJAX request
Permite enviar _requests_ a un servidor especificado, dentro del dominio actual. A continuación se detallan los parámetros utilizados en este caso.

`$.ajax({
    async': false, // Sincrónicamente, de manera que se detenga la navegación hasta almacenar los datos (y que los mismos puedan utilizarse fuera de la request).
    'type': "GET",
    'url': $urlAux,
    'success': function (data) {
        //Contenido de la función
    }
});`

El parámetro `async` en _false_ determina que la request se hará de manera sincrónica, de manera que la navegación se detenga hasta almacenar los datos.
Además, el parámetro `type` define el tipo de request que se hará (GET o POST) hacia el servidor especificado.
Por otra parte, `url` especifica la ruta hacia la que se deberá apuntar la request en cuestión.
Por último, `success` indica la porción de código o función que se ejecutará en el caso de que la request se haya producido con éxito. Dentro de los parámetros, se trabaja en este caso con `data` que contiene el código HTML que conforma la página de la url especificada.

## location.hostname y location.href
También conocidas como `window.location.hostname` y `window.location.href`, estas dos funciones retornan un _string_ que contiene el hostname correspondiente al sitio actual y un _string_ que contiene la ruta completa de la página actual, respectivamente.