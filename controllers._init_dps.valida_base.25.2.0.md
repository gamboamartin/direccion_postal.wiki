## valida_base

Esta función valida los parámetros `entidad_key`, `key_option`, y `seccion`. Retorna `true` si la validación es exitosa, de lo contrario, retorna un arreglo con detalles del error.

La función valida_base tiene como objetivo validar tres parámetros: entidad_key, key_option y seccion. Estos parámetros suelen ser fundamentales para diversas operaciones dentro de un sistema, por lo que es crucial asegurarse de que estén correctamente proporcionados antes de proceder con otras acciones.



### Signatura

```php
private function valida_base(string $entidad_key, string $key_option, string $seccion): true|array

```
### Parámetros
**$entidad_key** (string): La clave de la entidad a validar.

**$key_option** (string): La opción de clave a validar.

**$seccion** (string): La sección a validar.


### Retorna
* **true**:   Si la validación es exitosa.
* **array**:   Un arreglo con detalles del error si la validación falla.


### Explicación Detallada

* Validación de la sección ($seccion): Se verifica si la sección está vacía mediante la función trim(). Si está vacía, se devuelve un mensaje de error utilizando la propiedad error del objeto error, que se espera que sea una instancia de una clase que maneje errores, junto con los detalles del error (mensaje, data, es_final).

* Validación de la entidad_key ($entidad_key): Similar al paso anterior, se verifica si la entidad_key está vacía.

* Validación de la key_option ($key_option): Se verifica si la key_option está vacía de manera similar a los pasos anteriores.


### Ejemplos
```php
$entidad_key = '';
$key_option = 'mi_opcion';
$seccion = 'mi_seccion';

$resultado = valida_base($entidad_key, $key_option, $seccion);

// $resultado contendrá el siguiente arreglo:
/*
[
    'entidad_key' => '',
    'key_option' => 'mi_opcion',
    'seccion' => 'mi_seccion',
    'mensaje' => 'Error entidad_key esta vacia',
    'es_final' => true
]
*/

```

### Código de la Función
```php
final public function init_datatables(array $columns, array $filtro): stdClass
    {
        $datatables = new stdClass();
        $datatables->columns = $columns;
        $datatables->filtro = $filtro;

        return $datatables;
    }
```