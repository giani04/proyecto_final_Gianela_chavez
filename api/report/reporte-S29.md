# Reporte de ejecución – Suite de API (S29)
Fecha: 9-dic-2026
API: Toolshop · versión del contrato: 5.0.0
Resultado: 122 pruebas, 122 pasaron, 0 fallaron

## Detalle
```
PASÓ: POST users login – credenciales válidas – 200 | Código esperado 200
PASÓ: POST users login – credenciales válidas – 200 | Trae access_token y expires_in
PASÓ: POST users login – contraseña incorrecta – 401 | Código esperado 401
PASÓ: POST users login – cuerpo vacío – 4xx | Rechaza el cuerpo vacío (400, 401 o 422)
PASÓ: POST users register – sin datos – 422 | Código esperado 422
PASÓ: GET users me – con token – 200 | Código esperado 200
PASÓ: GET users me – con token – 200 | Trae email
PASÓ: GET users me – sin token – 401 | Código esperado 401
PASÓ: GET brands – lista – 200 | Código esperado 200
PASÓ: GET brands – lista – 200 | Trae al menos una marca
PASÓ: GET brands id – existe – 200 | Código esperado 200
PASÓ: GET brands id – existe – 200 | Devuelve la marca pedida
PASÓ: GET brands id – no existe – 404 | Código esperado 404
PASÓ: GET brands search – por texto – 200 | Código esperado 200
PASÓ: GET categories – lista – 200 | Código esperado 200
PASÓ: GET categories tree – árbol – 200 | Código esperado 200
PASÓ: GET categories search – por texto – 200 | Código esperado 200
PASÓ: GET products – lista – 200 | Código esperado 200
PASÓ: GET products – lista – 200 | Trae data con productos
PASÓ: GET products sort – orden por nombre – 200 | Código esperado 200
PASÓ: GET products sort – orden por nombre – 200 | Viene ordenado por nombre
PASÓ: GET products id – existe – 200 | Código esperado 200
PASÓ: GET products id – existe – 200 | Devuelve el producto pedido
PASÓ: GET products id – no existe – 404 | Código esperado 404
PASÓ: GET favorites – con token – 200 | Código esperado 200
PASÓ: GET favorites – sin token – 401 | Código esperado 401
PASÓ: POST carts – crear carrito – 201 | Código esperado 201
PASÓ: POST carts – crear carrito – 201 | Devuelve el id del carrito
PASÓ: GET carts id – existe – 200 | Código esperado 200
PASÓ: GET carts id – no existe – 404 | Código esperado 404
PASÓ: POST users login – usuario común – 200 | Código esperado 200
PASÓ: POST users login – usuario común – 200 | Trae access_token y expires_in
PASÓ: POST users login – admin – 200 | Código esperado 200
PASÓ: POST users login – admin – 200 | El token del admin trae rol admin
PASÓ: GET brands – sin token – 200 | Código esperado 200
PASÓ: GET users me – sin token – 401 | Código esperado 401
PASÓ: GET users – sin token – 401 | Código esperado 401
PASÓ: GET reports total-sales-per-country – sin token – 401 | Código esperado 401
PASÓ: DELETE brands id – sin token – 401 | Código esperado 401
PASÓ: GET brands – usuario común – 200 | Código esperado 200
PASÓ: GET users me – usuario común – 200 | Código esperado 200
PASÓ: GET users – usuario común – 403 | Código esperado 403
PASÓ: GET reports total-sales-per-country – usuario común – 403 | Código esperado 403
PASÓ: DELETE brands id – usuario común – 403 | Código esperado 403
PASÓ: GET brands – admin – 200 | Código esperado 200
PASÓ: GET users me – admin – 200 | Código esperado 200
PASÓ: GET users – admin – 200 | Código esperado 200
PASÓ: GET reports total-sales-per-country – admin – 200 | Código esperado 200
PASÓ: DELETE brands id – admin – 404 | Código esperado 404
PASÓ: GET users me – admin (guarda idAdmin) – 200 | Código esperado 200
PASÓ: GET users id – admin pide al admin – 200 | Código esperado 200
PASÓ: GET users id – usuario común pide datos del admin – 404 | Código esperado 403 o 404
PASÓ: GET users id – usuario común pide datos del admin – 404 | Nunca 200 con datos ajenos
PASÓ: GET users id – sin token – 401 | Código esperado 401
PASÓ: GET users me – token abc – 401 | Código esperado 401
PASÓ: GET users me – token alterado – 401 | Código esperado 401
PASÓ: GET users me – sin la palabra Bearer – 401 | Código esperado 401
PASÓ: GET users me – esquema Basic – 401 | Código esperado 401
PASÓ: GET users me – cabecera Authorisation mal escrita – 401 | Código esperado 401
PASÓ: 1 POST users login – flujo – 200 | Código esperado 200
PASÓ: 2 GET products – guarda productoId – 200 | Código esperado 200
PASÓ: 2 GET products – guarda productoId – 200 | Hay productos
PASÓ: 3 GET products id – usa productoFlujoId – 200 | Código esperado 200
PASÓ: 3 GET products id – usa productoFlujoId – 200 | Es el mismo producto
PASÓ: 4 POST favorites – crea favorito – 200 | Código esperado 200 o 201
PASÓ: 4 POST favorites – crea favorito – 200 | Devuelve el id del favorito
PASÓ: 5 GET favorites id – existe – 200 | Código esperado 200
PASÓ: 6 DELETE favorites id – borra lo que creó – 204 | Código esperado 204
PASÓ: 6 DELETE favorites id – borra lo que creó – 204 | Había un favorito creado que borrar
PASÓ: 7 GET favorites id – ya borrado – 404 | Código esperado 404
PASÓ: 8 GET users refresh – token nuevo – 200 | Código esperado 200
PASÓ: 8 GET users refresh – token nuevo – 200 | El token es otro
PASÓ: 9 GET users me – token nuevo – 200 | Código esperado 200
PASÓ: 10 GET users me – token anterior – 401 | Código esperado 401
PASÓ: 11 GET users logout – cierra sesión – 200 | Código esperado 200
PASÓ: 12 GET users me – tras logout – 401 | Código esperado 401
PASÓ: POST users login – renueva token – 200 | Código esperado 200
PASÓ: POST users login – renueva token – 200 | Trae access_token y expires_in
PASÓ: GET brands – guarda brandId – 200 | Código esperado 200
PASÓ: GET products – guarda productoId – 200 | Código esperado 200
PASÓ: POST carts – guarda cartId – 201 | Código esperado 201
PASÓ: GET brands – esquema lista – 200 | Código esperado 200
PASÓ: GET brands – esquema lista – 200 | Cumple el esquema
PASÓ: GET brands id – esquema marca – 200 | Código esperado 200
PASÓ: GET brands id – esquema marca – 200 | Cumple el esquema
PASÓ: GET categories – esquema lista – 200 | Código esperado 200
PASÓ: GET categories – esquema lista – 200 | Cumple el esquema
PASÓ: GET categories tree – esquema árbol – 200 | Código esperado 200
PASÓ: GET categories tree – esquema árbol – 200 | Cumple el esquema
PASÓ: GET products – esquema paginado – 200 | Código esperado 200
PASÓ: GET products – esquema paginado – 200 | Cumple el esquema
PASÓ: GET products id – esquema producto – 200 | Código esperado 200
PASÓ: GET products id – esquema producto – 200 | Cumple el esquema
PASÓ: GET users me – esquema usuario – 200 | Código esperado 200
PASÓ: GET users me – esquema usuario – 200 | Cumple el esquema
PASÓ: GET favorites – esquema lista – 200 | Código esperado 200
PASÓ: GET favorites – esquema lista – 200 | Cumple el esquema
PASÓ: GET carts id – esquema carrito – 200 | Código esperado 200
PASÓ: GET carts id – esquema carrito – 200 | Cumple el esquema
PASÓ: POST users login – esquema token – 200 | Código esperado 200
PASÓ: POST users login – esquema token – 200 | Cumple el esquema
PASÓ: GET brands – mock lista correcto – 200 | Código esperado 200
PASÓ: GET brands – mock lista correcto – 200 | Cumple el esquema
PASÓ: GET brands id – mock marca con defecto – 200 | Código esperado 200
PASÓ: GET brands id – mock marca con defecto – 200 | El esquema detecta el defecto del mock
PASÓ: GET categories – mock lista correcto – 200 | Código esperado 200
PASÓ: GET categories – mock lista correcto – 200 | Cumple el esquema
PASÓ: GET categories tree – mock árbol correcto – 200 | Código esperado 200
PASÓ: GET categories tree – mock árbol correcto – 200 | Cumple el esquema
PASÓ: GET products – mock paginado correcto – 200 | Código esperado 200
PASÓ: GET products – mock paginado correcto – 200 | Cumple el esquema
PASÓ: GET products id – mock producto con defecto – 200 | Código esperado 200
PASÓ: GET products id – mock producto con defecto – 200 | El esquema detecta el defecto del mock
PASÓ: GET users me – mock usuario con defecto – 200 | Código esperado 200
PASÓ: GET users me – mock usuario con defecto – 200 | El esquema detecta el defecto del mock
PASÓ: GET favorites – mock lista correcto – 200 | Código esperado 200
PASÓ: GET favorites – mock lista correcto – 200 | Cumple el esquema
PASÓ: GET carts id – mock carrito correcto – 200 | Código esperado 200
PASÓ: GET carts id – mock carrito correcto – 200 | Cumple el esquema
PASÓ: POST users login – mock token con defecto – 200 | Código esperado 200
PASÓ: POST users login – mock token con defecto – 200 | El esquema detecta el defecto del mock
PASÓ: GET brands – mostrar el reporte – 200 | Código esperado 200
```

## Resumen (IA)

**Resumen:** se ejecutó la suite completa (flujos por API, roles, flujo encadenado, esquema, mocks y reporte): 122 pruebas, 122 pasaron y 0 fallaron. No hubo pruebas fallidas en esta corrida.

### Resultado por petición
| Petición | Pasaron | Fallaron | Observación |
|---|---|---|---|
| POST users login – credenciales válidas – 200 | 2 | 0 | — |
| POST users login – contraseña incorrecta – 401 | 1 | 0 | — |
| POST users login – cuerpo vacío – 4xx | 1 | 0 | — |
| POST users register – sin datos – 422 | 1 | 0 | — |
| GET users me – con token – 200 | 2 | 0 | — |
| GET users me – sin token – 401 | 1 | 0 | — |
| GET brands – lista – 200 | 2 | 0 | — |
| GET brands id – existe – 200 | 2 | 0 | — |
| GET brands id – no existe – 404 | 1 | 0 | — |
| GET brands search – por texto – 200 | 1 | 0 | — |
| GET categories – lista – 200 | 1 | 0 | — |
| GET categories tree – árbol – 200 | 1 | 0 | — |
| GET categories search – por texto – 200 | 1 | 0 | — |
| GET products – lista – 200 | 2 | 0 | — |
| GET products sort – orden por nombre – 200 | 2 | 0 | — |
| GET products id – existe – 200 | 2 | 0 | — |
| GET products id – no existe – 404 | 1 | 0 | — |
| GET favorites – con token – 200 | 1 | 0 | — |
| GET favorites – sin token – 401 | 1 | 0 | — |
| POST carts – crear carrito – 201 | 2 | 0 | — |
| GET carts id – existe – 200 | 1 | 0 | — |
| GET carts id – no existe – 404 | 1 | 0 | — |
| POST users login – usuario común – 200 | 2 | 0 | — |
| POST users login – admin – 200 | 2 | 0 | — |
| GET brands – sin token – 200 | 1 | 0 | Catálogo público: 200 sin token es correcto |
| GET users me – sin token – 401 | 1 | 0 | — |
| GET users – sin token – 401 | 1 | 0 | — |
| GET reports total-sales-per-country – sin token – 401 | 1 | 0 | — |
| DELETE brands id – sin token – 401 | 1 | 0 | — |
| GET brands – usuario común – 200 | 1 | 0 | — |
| GET users me – usuario común – 200 | 1 | 0 | — |
| GET users – usuario común – 403 | 1 | 0 | — |
| GET reports total-sales-per-country – usuario común – 403 | 1 | 0 | — |
| DELETE brands id – usuario común – 403 | 1 | 0 | — |
| GET brands – admin – 200 | 1 | 0 | — |
| GET users me – admin – 200 | 1 | 0 | — |
| GET users – admin – 200 | 1 | 0 | — |
| GET reports total-sales-per-country – admin – 200 | 1 | 0 | — |
| DELETE brands id – admin – 404 | 1 | 0 | 404 esperado: id inexistente |
| GET users me – admin (guarda idAdmin) – 200 | 1 | 0 | — |
| GET users id – admin pide al admin – 200 | 1 | 0 | — |
| GET users id – usuario común pide datos del admin – 404 | 2 | 0 | 404 oculta que existe; nunca 200 con datos ajenos |
| GET users id – sin token – 401 | 1 | 0 | — |
| GET users me – token abc – 401 | 1 | 0 | — |
| GET users me – token alterado – 401 | 1 | 0 | — |
| GET users me – sin la palabra Bearer – 401 | 1 | 0 | — |
| GET users me – esquema Basic – 401 | 1 | 0 | — |
| GET users me – cabecera Authorisation mal escrita – 401 | 1 | 0 | — |
| 1 POST users login – flujo – 200 | 1 | 0 | — |
| 2 GET products – guarda productoId – 200 | 2 | 0 | — |
| 3 GET products id – usa productoFlujoId – 200 | 2 | 0 | — |
| 4 POST favorites – crea favorito – 200 | 2 | 0 | — |
| 5 GET favorites id – existe – 200 | 1 | 0 | — |
| 6 DELETE favorites id – borra lo que creó – 204 | 2 | 0 | — |
| 7 GET favorites id – ya borrado – 404 | 1 | 0 | — |
| 8 GET users refresh – token nuevo – 200 | 2 | 0 | — |
| 9 GET users me – token nuevo – 200 | 1 | 0 | — |
| 10 GET users me – token anterior – 401 | 1 | 0 | — |
| 11 GET users logout – cierra sesión – 200 | 1 | 0 | — |
| 12 GET users me – tras logout – 401 | 1 | 0 | — |
| POST users login – renueva token – 200 | 2 | 0 | — |
| GET brands – guarda brandId – 200 | 1 | 0 | — |
| GET products – guarda productoId – 200 | 1 | 0 | — |
| POST carts – guarda cartId – 201 | 1 | 0 | — |
| GET brands – esquema lista – 200 | 2 | 0 | — |
| GET brands id – esquema marca – 200 | 2 | 0 | — |
| GET categories – esquema lista – 200 | 2 | 0 | — |
| GET categories tree – esquema árbol – 200 | 2 | 0 | — |
| GET products – esquema paginado – 200 | 2 | 0 | — |
| GET products id – esquema producto – 200 | 2 | 0 | — |
| GET users me – esquema usuario – 200 | 2 | 0 | — |
| GET favorites – esquema lista – 200 | 2 | 0 | — |
| GET carts id – esquema carrito – 200 | 2 | 0 | — |
| POST users login – esquema token – 200 | 2 | 0 | — |
| GET brands – mock lista correcto – 200 | 2 | 0 | Respuesta del mock cumple el esquema |
| GET brands id – mock marca con defecto – 200 | 2 | 0 | Mock con defecto a propósito: el esquema lo detectó |
| GET categories – mock lista correcto – 200 | 2 | 0 | Respuesta del mock cumple el esquema |
| GET categories tree – mock árbol correcto – 200 | 2 | 0 | Respuesta del mock cumple el esquema |
| GET products – mock paginado correcto – 200 | 2 | 0 | Respuesta del mock cumple el esquema |
| GET products id – mock producto con defecto – 200 | 2 | 0 | Mock con defecto a propósito: el esquema lo detectó |
| GET users me – mock usuario con defecto – 200 | 2 | 0 | Mock con defecto a propósito: el esquema lo detectó |
| GET favorites – mock lista correcto – 200 | 2 | 0 | Respuesta del mock cumple el esquema |
| GET carts id – mock carrito correcto – 200 | 2 | 0 | Respuesta del mock cumple el esquema |
| POST users login – mock token con defecto – 200 | 2 | 0 | Mock con defecto a propósito: el esquema lo detectó |
| GET brands – mostrar el reporte – 200 | 1 | 0 | Genera el reporte (Visualization) |

### Pruebas que fallaron
Ninguna en esta corrida.

### Observaciones
- Los 4 mocks marcados «con defecto» traen un error a propósito (campo que falta o tipo equivocado). Su prueba espera que el esquema falle, por eso aparece como PASÓ: el esquema detectó el defecto.
- Un mock no prueba la API real: prueba que nuestras pruebas saben detectar lo que deben.
