## new_option

Esta función genera una nueva opción basada en los parámetros proporcionados y luego la devuelve en forma de cadena. También puede devolver un arreglo si se producen errores durante la validación.

La función new_option tiene como propósito generar una nueva opción basada en los parámetros proporcionados: entidad_key, key_option y seccion. Esta nueva opción es útil en sistemas donde se necesitan generar identificadores o claves compuestas de manera dinámica.


### Signatura

```php
private function new_option(string $entidad_key, string $key_option, string $seccion): string|array

```
### Parámetros
**$entidad_key** (string): La clave de la entidad a utilizar.

**$key_option** (string): La opción de clave a utilizar.

**$seccion** (string): La sección asociada a la nueva opción.


### Retorna
* **string**:   Una cadena que representa la nueva opción generada.
* **array**:    Un arreglo que contiene detalles del error si la validación falla.


### Explicación Detallada

- Validación de parámetros:

- -  Se utiliza la función trim() para eliminar espacios en blanco alrededor de los valores de los parámetros $seccion, $entidad_key y $key_option.
- - Se llama a la función valida_base para validar los parámetros. Esta función verifica si los parámetros proporcionados son válidos. Si la validación falla, se devuelve un arreglo con detalles del error.
- Generación de la nueva opción:

- - Si la validación de los parámetros es exitosa, se procede a generar la nueva opción.
- - Se construye la cadena $data concatenando partes de los parámetros $seccion, $entidad_key y $key_option junto con algunas cadenas fijas.
 
### Ejemplos
```php
$nueva_opcion = new_option($mi_entidad_key, $mi_key_option, $mi_seccion);

if (is_string($nueva_opcion)) {
    echo "La nueva opción generada es: $nueva_opcion";
} else {
    echo "Hubo un error al generar la nueva opción:";
    print_r($nueva_opcion);
}

$entidad_key = '';
$key_option = 'mi_opcion';
$seccion = 'mi_seccion';

$resultado = new_option($entidad_key, $key_option, $seccion);

// $resultado contendrá el siguiente arreglo si hay errores de validación:
/*
[
    'entidad_key' => '',
    'key_option' => 'mi_opcion',
    'seccion' => 'mi_seccion',
    // Detalles adicionales del error proporcionados por la función de validación
    // ...
]
*/

```

### Código de la Función
```php
private function new_option(string $entidad_key, string $key_option, string $seccion): string|array
    {
        $seccion = trim($seccion);
        $entidad_key = trim($entidad_key);
        $key_option = trim($key_option);

        $valida = $this->valida_base(entidad_key: $entidad_key,key_option:  $key_option,seccion:  $seccion);
        if(errores::$error){
            return $this->error->error(mensaje: 'Error al validar datos', data: $valida);
        }

        $data = 'sl_'.$seccion.','.$seccion.'.'.$entidad_key.'_'.$key_option.','.$seccion.'.'.$seccion.'_id';

        return 'integra_new_option('.$data.');';
    }
```