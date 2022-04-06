<div align="justify">

Alberto Hernández Medina & Christian Novo Sacramento 22/03/22

# Akebia - Casos de Uso
![](https://github.com/cnsacramento/proyecto_Akebia/blob/develop/Imagenes/Akebia_Uso.jpg)

**Para añadir los diagramas debemos crear una carpeta img y subir dentro las imágenes Después en la Wiki añadir la url de la imagen y documentar con markdown.**

**Para añadir las clases debemos crear dentro de logica/src/main/java un package con el nombre ies.puerto.akebia**

## **ÍNDICE**

1. _Introducción_
2. _Descripción_
3. _Especificación de actores_
4. _Especificación de casos de Uso_

## **Introducción**

El presente documento específica el diagrama de casos de uso de *la aplicación Akebia.*

En este documento se recogen en términos generales los casos de uso identificados, así como los actores que participan en los mismos.

## **Descripción**

Se requiere hacer una aplicación cuya utilidad sea facilitar el ahorro y el manejo al hacer la lista de la compra, así como facilitar el compartir la lista con otras personas(familiares,compañeros de piso, amigos,y demás) para ello debe cumplir con una serie de requisitos previos.

## **Especificación de actores**

En este documento se realiza el análisis de los distintos actores que intervienen en el esquema

- Cliente



|**Actor**|Cliente|
| - | - |
|**Descripción**|Encargado de realizar el pedido|
|**Características**||
|**Relaciones**||
|**Referencias**|**Verificarse, Ver perfil, Ver mercados, Manejar Listas**|
|**Notas**||
|**Autor**|*Alberto y Christian*|
|**Fecha**|19/03/2022|
- Administrador


|**Actor**|Administrador|
| - | - |
|**Descripción**|Encargado de manejar los productos existentes|
|**Características**||
|**Relaciones**||
|**Referencias**|**Añadir, eliminar y modificar productos**|
|**Notas**||
|**Autor**|*Alberto y Christian*|
|**Fecha**|19/03/2022|
## **Especificación de casos de Uso**

- Verificar



|**Caso de Usos CU**|Verificar|
| - | - |
|**Fuente**|Akebia|
|**Actor**|Cliente|
|**Descripción**|El cliente se registra en la aplicación|
|**Flujo Básico**|El cliente ingresa su correo y su contraseña para registrarse en la aplicación|
|**Pre-condiciones**|El cliente debe de tener una cuenta en la aplicación|
|**Pos-condiciones**||
|**Requerimientos**|Tener un correo asociado a la aplicación|
|**Notas**||
|**Autor**|*Alberto y Christian*|
|**Fecha**|19/03/2022|
- Ver Supermercados



|**Caso de Usos CU**|Ver Supermercado|
| - | - |
|**Fuente**|Akebia|
|**Actor**|Cliente|
|**Descripción**|El cliente ve los mercados disponibles|
|**Flujo Básico**|El cliente ve los mercados disponibles más cercanos por medio de un mapa con logos|
|**Pre-condiciones**|Debe estar verificado|
|**Pos-condiciones**||
|**Requerimientos**|Estar verificado|
|**Notas**||
|**Autor**|*Alberto y Christian*|
|**Fecha**|19/03/2022|
- Ver Perfil



|**Caso de Usos CU**|Ver Perfil|
| - | - |
|**Fuente**|Akebia|
|**Actor**|Cliente|
|**Descripción**|El cliente accede a su perfil|
|**Flujo Básico**|El cliente accede a la información de su perfil pudiendo modificarla|
|**Pre-condiciones**|Debe estar verificado|
|**Pos-condiciones**||
|**Requerimientos**|Estar verificado|
|**Notas**||
|**Autor**|*Alberto y Christian*|
|**Fecha**|19/03/2022|
- Cambiar Nombre



|**Caso de Usos CU**|Cambiar Nombre|
| - | - |
|**Fuente**|Akebia|
|**Actor**|Cliente|
|**Descripción**|El cliente cambia el nombre del perfil|
|**Flujo Básico**|El cliente cambia el nombre de su perfil por otro que esté disponible|
|**Pre-condiciones**|Debe tener un perfil creado|
|**Pos-condiciones**||
|**Requerimientos**|Estar verificado|
|**Notas**||
|**Autor**|*Alberto y Christian*|
|**Fecha**|19/03/2022|
- Cambiar Contraseña



|**Caso de Usos CU**|Cambiar Contraseña|
| - | - |
|**Fuente**|Akebia|
|**Actor**|Cliente|
|**Descripción**|El cliente cambia la contraseña de su cuenta|
|**Flujo Básico**|El cliente cambia la contraseña de su cuenta por una que no se haya puesto antes|
|**Pre-condiciones**|Debe tener un perfil creado|
|**Pos-condiciones**||
|**Requerimientos**|Estar verificado|
|**Notas**||
|**Autor**|*Alberto y Christian*|
|**Fecha**|19/03/2022|
- Cambiar Foto



|**Caso de Usos CU**|Cambiar Foto|
| - | - |
|**Fuente**|Akebia|
|**Actor**|Cliente|
|**Descripción**|El cliente cambia la foto de perfil|
|**Flujo Básico**|El cliente cambia la foto de perfil de su cuenta|
|**Pre-condiciones**|Debe tener un perfil creado|
|**Pos-condiciones**||
|**Requerimientos**|Estar verificado|
|**Notas**||
|**Autor**|*Alberto y Christian*|
|**Fecha**|19/03/2022|
- Configuración



|**Caso de Usos CU**|Configuración|
| - | - |
|**Fuente**|Akebia|
|**Actor**|Cliente|
|**Descripción**|El cliente accede a la configuración|
|**Flujo Básico**|El cliente accede a la configuración de la aplicación (definida en un futuro)|
|**Pre-condiciones**|Debe tener un perfil creado|
|**Pos-condiciones**||
|**Requerimientos**|Estar verificado|
|**Notas**||
|**Autor**|*Alberto y Christian*|
|**Fecha**|19/03/2022|
- Crear Lista



|**Caso de Usos CU**|Crear Lista|
| - | - |
|**Fuente**|Akebia|
|**Actor**|Cliente|
|**Descripción**|El cliente crea una lista|
|**Flujo Básico**|El cliente crea una lista que puede estar vacía o no|
|**Pre-condiciones**|Debe estar verificado|
|**Pos-condiciones**||
|**Requerimientos**|Estar verificado|
|**Notas**||
|**Autor**|*Alberto y Christian*|
|**Fecha**|19/03/2022|
- Ver Lista



|**Caso de Usos CU**|Ver Lista|
| - | - |
|**Fuente**|Akebia|
|**Actor**|Cliente|
|**Descripción**|El cliente ve las listas que ha creado|
|**Flujo Básico**|El cliente ve las listas que ha creado y los productos que contiene cada una|
|**Pre-condiciones**|Debe estar verificado y crear una lista|
|**Pos-condiciones**||
|**Requerimientos**|Estar verificado|
|**Notas**||
|**Autor**|*Alberto y Christian*|
|**Fecha**|19/03/2022|
- Eliminar Lista



|**Caso de Usos CU**|Eliminar Lista|
| - | - |
|**Fuente**|Akebia|
|**Actor**|Cliente|
|**Descripción**|El cliente elimina una lista|
|**Flujo Básico**|El cliente elimina la o las listas que ha seleccionado|
|**Pre-condiciones**|Debe estar verificado y tener listas creadas|
|**Pos-condiciones**||
|**Requerimientos**|Estar verificado|
|**Notas**||
|**Autor**|*Alberto y Christian*|
|**Fecha**|19/03/2022|
- Buscar Lista



|**Caso de Usos CU**|Buscar Lista|
| - | - |
|**Fuente**|Akebia|
|**Actor**|Cliente|
|**Descripción**|El cliente busca listas|
|**Flujo Básico**|El cliente busca listas mediante un nombre|
|**Pre-condiciones**|Debe estar verificado y tener una lista creada|
|**Pos-condiciones**||
|**Requerimientos**|Estar verificado|
|**Notas**||
|**Autor**|*Alberto y Christian*|
|**Fecha**|19/03/2022|
- Añadir Productos



|**Caso de Usos CU**|Añadir Productos|
| - | - |
|**Fuente**|Akebia|
|**Actor**|Cliente|
|**Descripción**|El cliente añade productos a las listas|
|**Flujo Básico**|El cliente añade mediante búsquedas los productos a su lista|
|**Pre-condiciones**|Debe estar verificado y tener una lista creada|
|**Pos-condiciones**||
|**Requerimientos**|Estar verificado|
|**Notas**||
|**Autor**|*Alberto y Christian*|
|**Fecha**|19/03/2022|
- Eliminar Productos



|**Caso de Usos CU**|Eliminar Productos|
| - | - |
|**Fuente**|Akebia|
|**Actor**|Cliente|
|**Descripción**|El cliente elimina productos de las listas|
|**Flujo Básico**|El cliente elimina uno o varios productos de las listas|
|**Pre-condiciones**|Debe estar verificado y tener una lista creada|
|**Pos-condiciones**||
|**Requerimientos**|Estar verificado|
|**Notas**||
|**Autor**|*Alberto y Christian*|
|**Fecha**|19/03/2022|
- Buscar Productos



|**Caso de Usos CU**|Buscar Productos|
| - | - |
|**Fuente**|Akebia|
|**Actor**|Cliente|
|**Descripción**|El cliente busca productos dentro de su lista|
|**Flujo Básico**|El cliente busca productos dentro de su lista disponibles en cualquier supermercado|
|**Pre-condiciones**|Debe estar verificado y tener una lista creada|
|**Pos-condiciones**||
|**Requerimientos**|Estar verificado|
|**Notas**||
|**Autor**|*Alberto y Christian*|
|**Fecha**|19/03/2022|
- Compartir Lista



|**Caso de Usos CU**|Compartir Lista|
| - | - |
|**Fuente**|Akebia|
|**Actor**|Cliente|
|**Descripción**|El cliente comparte sus listas por URL|
|**Flujo Básico**|El cliente comparte las listas que ha creado mediante una URL|
|**Pre-condiciones**|Debe estar verificado y tener una lista creada|
|**Pos-condiciones**||
|**Requerimientos**|Estar verificado|
|**Notas**||
|**Autor**|*Alberto y Christian*|
|**Fecha**|19/03/2022|
- Comparar Precios



|**Caso de Usos CU**|Comparar Precios|
| - | - |
|**Fuente**|Akebia|
|**Actor**|Cliente|
|**Descripción**|El cliente compara los precios de los productos|
|**Flujo Básico**|El cliente compara los precios de los productos de su lista en cada mercado|
|**Pre-condiciones**|Debe estar verificado y tener una lista creada|
|**Pos-condiciones**||
|**Requerimientos**|Estar verificado|
|**Notas**||
|**Autor**|*Alberto y Christian*|
|**Fecha**|19/03/2022|
- Guardar Lista



|**Caso de Usos CU**|Guardar Lista|
| - | - |
|**Fuente**|Akebia|
|**Actor**|Cliente|
|**Descripción**|El cliente guarda una lista tras crearla|
|**Flujo Básico**|El cliente guarda una lista tras crearla o modificarla|
|**Pre-condiciones**|Debe estar verificado y tener una lista creada|
|**Pos-condiciones**||
|**Requerimientos**|Estar verificado|
|**Notas**||
|**Autor**|*Alberto y Christian*|
|**Fecha**|19/03/2022|
- Eliminar Producto



|**Caso de Usos CU**|Eliminar Producto|
| - | - |
|**Fuente**|Akebia|
|**Actor**|Administrador|
|**Descripción**|El administrador elimina un producto|
|**Flujo Básico**|El administrador elimina un producto existente de un supermercado específico|
|**Pre-condiciones**||
|**Pos-condiciones**||
|**Requerimientos**|Debe existir el producto y el supermercado|
|**Notas**||
|**Autor**|*Alberto y Christian*|
|**Fecha**|19/03/2022|
- Añadir Producto



|**Caso de Usos CU**|Añadir Producto|
| - | - |
|**Fuente**|Akebia|
|**Actor**|Administrador|
|**Descripción**|El administrador añade un producto|
|**Flujo Básico**|El administrador añade un producto no registrado a un supermercado específico|
|**Pre-condiciones**||
|**Pos-condiciones**||
|**Requerimientos**|Debe el supermercado|
|**Notas**||
|**Autor**|*Alberto y Christian*|
|**Fecha**|19/03/2022|
- Modificar Producto



|**Caso de Usos CU**|Modificar Producto|
| - | - |
|**Fuente**|Akebia|
|**Actor**|Administrador|
|**Descripción**|El administrador modifica un producto|
|**Flujo Básico**|El administrador modifica un producto registrado de un supermercado específico|
|**Pre-condiciones**||
|**Pos-condiciones**||
|**Requerimientos**|Debe el supermercado|
|**Notas**||
|**Autor**|*Alberto y Christian*|
|**Fecha**|19/03/2022|
</div>