# Reporte de ejecución – Suite API – Toolshop

Fecha: [dd-mmm-2026]
API: Toolshop · versión del contrato: 5.0.0
Autor: Carlos Daniel Pingus Rodriguez
Resultado: [N] pruebas, [P] pasaron, [F] fallaron

## Estructura ejecutada

| Carpeta             | Qué cubre                                                                     |
| ------------------- | ----------------------------------------------------------------------------- |
| 01 Flujos por API   | brands, categories, products, carts, favorites, payment, users, invoices      |
| 02 roles            | Matriz de acceso (sin token / usuario común / admin) y accesos no autorizados |
| 03 flujo encadenado | Ciclo de vida del token y compra completa                                     |
| 04 esquema          | 10 esquemas contra la API real y 10 mocks con defectos                        |
| 05 reporte          | Versión de la API y este reporte                                              |

## Detalle

API Toolshop · versión del contrato: 5.0.0
Resultado: 248 pruebas, 248 pasaron, 0 fallaron

PASÓ: POST users login – admin – 200 | Código esperado 200
PASÓ: POST users login – admin – 200 | La respuesta trae un token
PASÓ: GET brands – listar marcas – 200 | Código esperado 200
PASÓ: GET brands – listar marcas – 200 | Es una lista con marcas
PASÓ: POST brands – crear marca propia – 201 | Código esperado 201
PASÓ: POST brands – crear marca propia – 201 | Devuelve el nombre enviado
PASÓ: GET brands id – marca creada – 200 | Código esperado 200
PASÓ: GET brands id – marca creada – 200 | Es la marca creada
PASÓ: PUT brands – reemplazar marca – 200 | Código esperado 200
PASÓ: PATCH brands – cambiar solo el nombre – 200 | Código esperado 200
PASÓ: GET brands search – buscar la marca creada – 200 | Código esperado 200
PASÓ: GET brands search – buscar la marca creada – 200 | La encuentra
PASÓ: DELETE brands – eliminar la marca creada (admin) – 204 | Código esperado 204
PASÓ: GET brands id – marca ya eliminada – 404 | Código esperado 404
PASÓ: POST users login – admin – 200 | Código esperado 200
PASÓ: POST users login – admin – 200 | La respuesta trae un token
PASÓ: GET categories – listar categorías – 200 | Código esperado 200
PASÓ: GET categories – listar categorías – 200 | Hay categorías
PASÓ: POST categories – crear categoría propia – 201 | Código esperado 201
PASÓ: GET categories tree – árbol de categorías – 200 | Código esperado 200
PASÓ: GET categories tree – árbol de categorías – 200 | Es una lista
PASÓ: GET categories tree id – categoría creada – 200 | Código esperado 200
PASÓ: GET categories search – buscar la categoría creada – 200 | Código esperado 200
PASÓ: GET categories search – buscar la categoría creada – 200 | La encuentra
PASÓ: PUT categories – reemplazar categoría – 200 | Código esperado 200
PASÓ: PATCH categories – cambiar solo el nombre – 200 | Código esperado 200
PASÓ: DELETE categories – eliminar la categoría creada (admin) – 204 | Código esperado 204
PASÓ: POST users login – admin – 200 | Código esperado 200
PASÓ: POST users login – admin – 200 | La respuesta trae un token
PASÓ: GET images – preparación: imagen para el producto – 200 | Código esperado 200
PASÓ: GET products – preparación: producto con stock – 200 | Código esperado 200
PASÓ: GET products – preparación: producto con stock – 200 | Hay un producto disponible
PASÓ: POST products – crear producto propio – 201 | Código esperado 201
PASÓ: POST products – crear producto propio – 201 | El precio es un número
PASÓ: GET products id – producto creado – 200 | Código esperado 200
PASÓ: GET products id – producto creado – 200 | Precio 19.99
PASÓ: PUT products – reemplazar producto – 200 | Código esperado 200
PASÓ: PATCH products – cambiar solo el precio – 200 | Código esperado 200
PASÓ: GET products id related – productos relacionados – 200 | Código esperado 200
PASÓ: GET products id related – productos relacionados – 200 | Es una lista
PASÓ: GET products search – buscar por nombre – 200 | Código esperado 200
PASÓ: GET products search – buscar por nombre – 200 | Hay resultados
PASÓ: GET products – listar productos – 200 | Código esperado 200
PASÓ: GET products – listar productos – 200 | Paginado con data y total
PASÓ: DELETE products – eliminar el producto creado (admin) – 204 | Código esperado 204
PASÓ: GET products – preparación: producto con stock – 200 | Código esperado 200
PASÓ: GET products – preparación: producto con stock – 200 | Hay un producto disponible
PASÓ: POST carts – crear carrito – 201 | Código esperado 201
PASÓ: POST carts – crear carrito – 201 | Trae el id
PASÓ: POST carts id – agregar producto – 200 | Código esperado 200
PASÓ: POST carts id – agregar producto – 200 | Confirma que agregó
PASÓ: GET carts id – ver carrito – 200 | Código esperado 200
PASÓ: GET carts id – ver carrito – 200 | Contiene el producto
PASÓ: PUT carts quantity – cambiar cantidad a 3 – 200 | Código esperado 200
PASÓ: DELETE carts product – quitar producto – 204 | Código esperado 204
PASÓ: DELETE carts – eliminar carrito – 204 | Código esperado 204
PASÓ: POST users login – usuario común – 200 | Código esperado 200
PASÓ: POST users login – usuario común – 200 | La respuesta trae un token
PASÓ: GET favorites – antes de agregar – 200 | Código esperado 200
PASÓ: GET products – elegir un producto sin favorito – 200 | Código esperado 200
PASÓ: POST favorites – agregar el producto – 201 | Código esperado 201
PASÓ: GET favorites id – favorito creado – 200 | Código esperado 200
PASÓ: GET favorites id – favorito creado – 200 | Es el producto agregado
PASÓ: DELETE favorites – eliminar el creado – 204 | Código esperado 204
PASÓ: GET favorites – tras eliminar – 200 | Código esperado 200
PASÓ: GET favorites – tras eliminar – 200 | La cantidad es la de antes
PASÓ: POST payment check – tarjeta – 200 | Código esperado 200
PASÓ: POST payment check – tarjeta – 200 | Trae un mensaje
PASÓ: POST payment check – transferencia – 200 | Código esperado 200
PASÓ: POST payment check – transferencia – 200 | Trae un mensaje
PASÓ: POST payment check – contra entrega – 200 | Código esperado 200
PASÓ: POST payment check – contra entrega – 200 | Trae un mensaje
PASÓ: POST payment check – tarjeta de regalo – 200 | Código esperado 200
PASÓ: POST payment check – tarjeta de regalo – 200 | Trae un mensaje
PASÓ: POST payment check – pago en cuotas – 200 | Código esperado 200
PASÓ: POST payment check – pago en cuotas – 200 | Trae un mensaje
PASÓ: POST users login – admin – 200 | Código esperado 200
PASÓ: POST users login – admin – 200 | La respuesta trae un token
PASÓ: POST users register – usuario desechable – 201 | Código esperado 201
PASÓ: POST users register – usuario desechable – 201 | Devuelve el correo registrado
PASÓ: POST users login – usuario registrado – 200 | Código esperado 200
PASÓ: POST users login – usuario registrado – 200 | La respuesta trae un token
PASÓ: POST users login – usuario registrado – 200 | Trae token_type y expires_in
PASÓ: GET users me – usuario registrado – 200 | Código esperado 200
PASÓ: GET users me – usuario registrado – 200 | Email del usuario registrado
PASÓ: GET users refresh – renovar token – 200 | Código esperado 200
PASÓ: GET users refresh – renovar token – 200 | El token es distinto
PASÓ: PUT users – reemplazar datos – 200 | Código esperado 200
PASÓ: PATCH users – cambiar teléfono – 200 | Código esperado 200
PASÓ: POST users change-password – cambiar contraseña – 200 | Código esperado 200
PASÓ: GET users – listar usuarios (admin) – 200 | Código esperado 200
PASÓ: GET users – listar usuarios (admin) – 200 | Hay usuarios
PASÓ: GET users id – usuario registrado (admin) – 200 | Código esperado 200
PASÓ: GET users id – usuario registrado (admin) – 200 | Es el usuario creado
PASÓ: GET users search – buscar por apellido (admin) – 200 | Código esperado 200
PASÓ: GET users search – buscar por apellido (admin) – 200 | Lo encuentra
PASÓ: POST users forgot-password – usuario desechable – 200 | Código esperado 200
PASÓ: GET users logout – cerrar sesión – 200 | Código esperado 200
PASÓ: DELETE users – eliminar usuario desechable (admin) – 204 | Código esperado 204
PASÓ: POST users login – admin – 200 | Código esperado 200
PASÓ: POST users login – admin – 200 | La respuesta trae un token
PASÓ: POST users register – preparación: cliente de facturas – 201 | Código esperado 201
PASÓ: POST users register – preparación: cliente de facturas – 201 | Devuelve el correo registrado
PASÓ: POST users login – preparación: cliente de facturas – 200 | Código esperado 200
PASÓ: POST users login – preparación: cliente de facturas – 200 | La respuesta trae un token
PASÓ: GET products – preparación: producto con stock – 200 | Código esperado 200
PASÓ: GET products – preparación: producto con stock – 200 | Hay un producto disponible
PASÓ: GET postcode-lookup – preparación: dirección válida – 200 | Código esperado 200
PASÓ: GET postcode-lookup – preparación: dirección válida – 200 | Devuelve ciudad y país
PASÓ: POST carts – preparación: crear carrito – 201 | Código esperado 201
PASÓ: POST carts – preparación: agregar producto – 200 | Código esperado 200
PASÓ: POST invoices – crear factura – 201 | Código esperado 201
PASÓ: POST invoices – crear factura – 201 | Trae número de factura
PASÓ: GET invoices – mis facturas – 200 | Código esperado 200
PASÓ: GET invoices – mis facturas – 200 | Contiene la factura
PASÓ: GET invoices id – detalle de factura – 200 | Código esperado 200
PASÓ: GET invoices id – detalle de factura – 200 | Es la factura creada
PASÓ: GET invoices search – buscar por número – 200 | Código esperado 200
PASÓ: GET invoices search – buscar por número – 200 | La encuentra
PASÓ: GET invoices pdf status – PDF no generado – 400 | Código esperado 400
PASÓ: GET invoices pdf status – PDF no generado – 400 | Informa que el PDF no se inició
PASÓ: GET invoices pdf – PDF aún no disponible – 404 | Código esperado 404
PASÓ: PATCH invoices – cambiar calle de facturación (dueño) – 200 | Código esperado 200
PASÓ: PUT invoices – carrito ya facturado (admin) – 404 | Código esperado 404
PASÓ: PUT invoices – carrito ya facturado (admin) – 404 | El mensaje indica recurso no encontrado
PASÓ: PUT invoices status – marcar como enviada (admin) – 200 | Código esperado 200
PASÓ: POST carts – preparación: crear carrito para invitado – 201 | Código esperado 201
PASÓ: POST carts – preparación: agregar producto para invitado – 200 | Código esperado 200
PASÓ: POST invoices guest – factura de invitado – 201 | Código esperado 201
PASÓ: POST users login – usuario común – 200 | Código esperado 200
PASÓ: POST users login – usuario común – 200 | La respuesta trae un token
PASÓ: POST users login – admin – 200 | Código esperado 200
PASÓ: POST users login – admin – 200 | La respuesta trae un token
PASÓ: GET users me – admin, guardar idAdmin – 200 | Código esperado 200
PASÓ: GET categories tree – sin token – 200 | Código esperado 200
PASÓ: GET invoices – sin token – 401 | Código esperado 401
PASÓ: GET reports customers by country – sin token – 401 | Código esperado 401
PASÓ: DELETE products id inexistente – sin token – 401 | Código esperado 401
PASÓ: GET users search – sin token – 401 | Código esperado 401
PASÓ: GET users – sin token – 401 | Código esperado 401
PASÓ: GET reports total sales per country – sin token – 401 | Código esperado 401
PASÓ: GET categories tree – usuario común – 200 | Código esperado 200
PASÓ: GET invoices – usuario común – 200 | Código esperado 200
PASÓ: GET reports customers by country – usuario común – 403 | Código esperado 403
PASÓ: DELETE products id inexistente – usuario común – 403 | Código esperado 403
PASÓ: GET users search – usuario común – 200 | Código esperado 200
PASÓ: GET users – usuario común – 403 | Código esperado 403
PASÓ: GET reports total sales per country – usuario común – 403 | Código esperado 403
PASÓ: GET categories tree – admin – 200 | Código esperado 200
PASÓ: GET invoices – admin – 200 | Código esperado 200
PASÓ: GET reports customers by country – admin – 200 | Código esperado 200
PASÓ: DELETE products id inexistente – admin – 404 | Código esperado 404
PASÓ: GET users search – admin – 200 | Código esperado 200
PASÓ: GET users – admin – 200 | Código esperado 200
PASÓ: GET reports total sales per country – admin – 200 | Código esperado 200
PASÓ: GET users idAdmin – admin – 200 | Código esperado 200
PASÓ: GET users idAdmin – usuario común – 404 | Código esperado 404
PASÓ: GET users idAdmin – usuario común – 404 | No devuelve datos ajenos
PASÓ: GET users idAdmin – sin token – 401 | Código esperado 401
PASÓ: GET users me – Bearer con el texto abc – 401 | Código esperado 401
PASÓ: GET users me – token alterado – 401 | Código esperado 401
PASÓ: GET users me – token sin la palabra Bearer – 401 | Código esperado 401
PASÓ: GET users me – esquema Basic – 401 | Código esperado 401
PASÓ: GET users me – cabecera mal escrita – 401 | Código esperado 401
PASÓ: POST users login – usuario común – 200 | Código esperado 200
PASÓ: POST users login – usuario común – 200 | La respuesta trae un token
PASÓ: POST users login – usuario común – 200 | El token dura 5 minutos (300 s)
PASÓ: GET users me – token vigente – 200 | Código esperado 200
PASÓ: GET users refresh – sin token – 500 | Código esperado 500
PASÓ: GET users refresh – token vigente – 200 | Código esperado 200
PASÓ: GET users refresh – token vigente – 200 | El token es distinto
PASÓ: GET users me – token nuevo – 200 | Código esperado 200
PASÓ: GET users me – token anterior tras renovar – 401 | Código esperado 401
PASÓ: GET users logout – token nuevo – 200 | Código esperado 200
PASÓ: GET users me – token cerrado – 401 | Código esperado 401
PASÓ: GET users logout – segunda vez – 401 | Código esperado 401
PASÓ: POST users register – comprador nuevo – 201 | Código esperado 201
PASÓ: POST users register – comprador nuevo – 201 | Devuelve el correo registrado
PASÓ: POST users login – comprador – 200 | Código esperado 200
PASÓ: POST users login – comprador – 200 | La respuesta trae un token
PASÓ: GET products – elegir producto – 200 | Código esperado 200
PASÓ: POST favorites – marcar como favorito – 201 | Código esperado 201
PASÓ: POST carts – crear carrito – 201 | Código esperado 201
PASÓ: POST carts id – agregar 2 unidades – 200 | Código esperado 200
PASÓ: GET carts id – verificar carrito – 200 | Código esperado 200
PASÓ: GET carts id – verificar carrito – 200 | Contiene el producto con cantidad 2
PASÓ: POST payment check – tarjeta – 200 | Código esperado 200
PASÓ: GET postcode-lookup – preparación: dirección válida – 200 | Código esperado 200
PASÓ: GET postcode-lookup – preparación: dirección válida – 200 | Devuelve ciudad y país
PASÓ: POST invoices – facturar el carrito – 201 | Código esperado 201
PASÓ: GET invoices id – total de la factura – 200 | Código esperado 200
PASÓ: GET invoices id – total de la factura – 200 | El total es precio × 2
PASÓ: DELETE favorites – quitar el favorito – 204 | Código esperado 204
PASÓ: GET favorites – sin favoritos – 200 | Código esperado 200
PASÓ: GET favorites – sin favoritos – 200 | No quedan favoritos
PASÓ: GET users logout – cerrar sesión – 200 | Código esperado 200
PASÓ: GET users me – sesión cerrada – 401 | Código esperado 401
PASÓ: POST users login – usuario común – 200 | Código esperado 200
PASÓ: POST users login – usuario común – 200 | La respuesta trae un token
PASÓ: GET brands – preparación: brandId – 200 | Código esperado 200
PASÓ: GET products – preparación: producto con stock – 200 | Código esperado 200
PASÓ: GET products – preparación: producto con stock – 200 | Hay un producto disponible
PASÓ: POST carts – preparación: crear carrito – 201 | Código esperado 201
PASÓ: POST carts – preparación: agregar producto – 200 | Código esperado 200
PASÓ: GET brands – cumple el esquema – 200 | Cumple el esquema: brands
PASÓ: GET brands – cumple el esquema – 200 | Código esperado 200
PASÓ: GET brands id – cumple el esquema – 200 | Cumple el esquema: brands id
PASÓ: GET brands id – cumple el esquema – 200 | Código esperado 200
PASÓ: GET categories tree – cumple el esquema – 200 | Cumple el esquema: categories tree
PASÓ: GET categories tree – cumple el esquema – 200 | Código esperado 200
PASÓ: GET products – cumple el esquema – 200 | Cumple el esquema: products
PASÓ: GET products – cumple el esquema – 200 | Código esperado 200
PASÓ: GET products id – cumple el esquema – 200 | Cumple el esquema: products id
PASÓ: GET products id – cumple el esquema – 200 | Código esperado 200
PASÓ: GET products related – cumple el esquema – 200 | Cumple el esquema: products related
PASÓ: GET products related – cumple el esquema – 200 | Código esperado 200
PASÓ: GET users me – cumple el esquema – 200 | Cumple el esquema: users me
PASÓ: GET users me – cumple el esquema – 200 | Código esperado 200
PASÓ: GET favorites – cumple el esquema – 200 | Cumple el esquema: favorites
PASÓ: GET favorites – cumple el esquema – 200 | Código esperado 200
PASÓ: GET carts id – cumple el esquema – 200 | Cumple el esquema: carts id
PASÓ: GET carts id – cumple el esquema – 200 | Código esperado 200
PASÓ: GET invoices – cumple el esquema – 200 | Cumple el esquema: invoices
PASÓ: GET invoices – cumple el esquema – 200 | Código esperado 200
PASÓ: DELETE carts – limpieza del carrito – 204 | Código esperado 204
PASÓ: GET mock brands – slug llega como número – 200 | El esquema detecta: slug llega como número
PASÓ: GET mock brands – slug llega como número – 200 | Código esperado 200
PASÓ: GET mock brands id – falta name – 200 | El esquema detecta: falta name
PASÓ: GET mock brands id – falta name – 200 | Código esperado 200
PASÓ: GET mock categories tree – sub_categories llega como texto – 200 | El esquema detecta: sub_categories llega como texto
PASÓ: GET mock categories tree – sub_categories llega como texto – 200 | Código esperado 200
PASÓ: GET mock products – data llega como objeto, no como lista – 200 | El esquema detecta: data llega como objeto, no como lista
PASÓ: GET mock products – data llega como objeto, no como lista – 200 | Código esperado 200
PASÓ: GET mock products id – price llega como texto – 200 | El esquema detecta: price llega como texto
PASÓ: GET mock products id – price llega como texto – 200 | Código esperado 200
PASÓ: GET mock products related – a un producto le falta price – 200 | El esquema detecta: a un producto le falta price
PASÓ: GET mock products related – a un producto le falta price – 200 | Código esperado 200
PASÓ: GET mock users me – email llega en null – 200 | El esquema detecta: email llega en null
PASÓ: GET mock users me – email llega en null – 200 | Código esperado 200
PASÓ: GET mock favorites – falta product_id – 200 | El esquema detecta: falta product_id
PASÓ: GET mock favorites – falta product_id – 200 | Código esperado 200
PASÓ: GET mock carts id – quantity llega como texto – 200 | El esquema detecta: quantity llega como texto
PASÓ: GET mock carts id – quantity llega como texto – 200 | Código esperado 200
PASÓ: GET mock invoices – total llega como texto – 200 | El esquema detecta: total llega como texto
PASÓ: GET mock invoices – total llega como texto – 200 | Código esperado 200
PASÓ: GET brands – versión declarada en el entorno – 200 | Código esperado 200
PASÓ: GET brands – versión declarada en el entorno – 200 | El entorno declara apiVersion
PASÓ: GET v1 brands – la versión no va en la ruta – 404 | La ruta con /v1 no existe (404)

## Hallazgos

| #   | Qué pedimos                                             | Qué esperábamos                     | Qué llegó                                                                                    | ¿Error de la API o de la prueba?                                                           |
| --- | ------------------------------------------------------- | ----------------------------------- | -------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| 1   | GET /users/refresh sin token                            | 401 (contrato)                      | 500                                                                                          | API                                                                                        |
| 2   | POST /products, POST /invoices                          | 200 (contrato)                      | 201                                                                                          | Contrato desactualizado: 201 es lo correcto al crear                                       |
| 3   | POST /payment/check con gift-card y número alfanumérico | 200 (el contrato no define formato) | 422: formato inválido                                                                        | Contrato incompleto: solo acepta dígitos                                                   |
| 4   | POST /invoices con dirección de Lima, Peru              | 200                                 | 422: la ciudad no pertenece al país                                                          | Contrato incompleto: valida la dirección; se toma de /postcode-lookup                      |
| 5   | GET /users/{idAdmin} como usuario común                 | 403 (matriz)                        | 404                                                                                          | Discutible: no filtra datos, pero oculta que el recurso existe                             |
| 6   | GET /invoices/{n}/download-pdf-status de factura nueva  | 200 (contrato)                      | 400 con status NOT_INITIATED                                                                 | Discutible: «aún no generado» no es error del cliente                                      |
| 7   | POST /invoices/guest                                    | Campos del contrato                 | 422: exige guest_email, guest_first_name, guest_last_name                                    | Contrato incompleto                                                                        |
| 8   | PUT /invoices/{id} (admin)                              | 200                                 | Sin cart_id: 422 (obligatorio). Con el cart_id de la factura: 404, el carrito ya se consumió | API: el PUT exige un carrito vigente, así que no sirve para editar una factura existente   |
| 9   | PATCH /invoices/{id} con token de admin                 | 200                                 | 404 (con el token del dueño: 200)                                                            | API: el admin puede cambiar el estado, pero no editar la factura de otro usuario por PATCH |

## Resumen (IA)

(pega aquí el resumen generado con el prompt de la S29, verificado contra el detalle)
