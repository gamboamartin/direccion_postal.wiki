## limpia_selector

Esta función se encarga de limpiar un selector jQuery y realizar algunas operaciones de inicialización, como vaciar el contenido y agregar una opción predeterminada. Retorna una cadena de código JavaScript que ejecuta estas operaciones si los parámetros proporcionados son válidos, o un mensaje de error si alguno de los parámetros está vacío.




### Signatura

```php
private function limpia_selector(string $css_id, string $entidad_limpia): string|array
```
### Parámetros
**$css_id** (string): El identificador CSS del selector jQuery que se va a limpiar e inicializar.

**$entidad_limpia** (string): El nombre de la entidad para la que se va a limpiar e inicializar el selector jQuery.



### Retorna
* **string|array**:   Una cadena de código JavaScript que limpia e inicializa el selector jQuery si los parámetros proporcionados son válidos, o un mensaje de error si alguno de los parámetros está vacío.



### Explicación Detallada

1. **Validación de los parámetros**:
   - Se utiliza la función `trim()` para eliminar espacios en blanco alrededor de los parámetros `$css_id` y `$entidad_limpia`.
   - Se verifica si `$css_id` y `$entidad_limpia` están vacíos. Si cualquiera de ellos está vacío, se devuelve un mensaje de error utilizando el objeto `error`.

2. **Generación del código JavaScript**:
   - Se construyen dos partes de código JavaScript:
     - `$empty`: Una instrucción que vacía el contenido del selector jQuery identificado por `$css_id`.
     - `$init`: Una instrucción que inicializa el selector jQuery con una nueva opción que indica la selección de la entidad limpia.

3. **Retorno**:
   - Si los parámetros son válidos, se retorna la concatenación de las dos partes de código JavaScript.
   - En caso de que alguno de los parámetros esté vacío, se retorna un mensaje de error indicando la naturaleza del problema.


### Ejemplos
```php
// Ejemplo 1: Parámetros válidos
$css_id1 = '#mi_selector';
$entidad_limpia1 = 'Mi Entidad';
$resultado1 = limpia_selector($css_id1, $entidad_limpia1);

echo "Código JavaScript generado:";
echo $resultado1;

// Ejemplo 2: Parámetro `$css_id` vacío
$css_id2 = '';
$entidad_limpia2 = 'Mi Entidad';
$resultado2 = limpia_selector($css_id2, $entidad_limpia2);

echo "Mensaje de error:";
print_r($resultado2);

```

### Código de la Función
```php
private function limpia_selector(string $css_id, string $entidad_limpia): string|array
    {

        $css_id = trim($css_id);
        if($css_id === ''){
            return $this->error->error(mensaje: 'Error css_id esta vacio', data: $css_id, es_final: true);
        }
        $entidad_limpia = trim($entidad_limpia);
        if($entidad_limpia === ''){
            return $this->error->error(mensaje: 'Error entidad_limpia esta vacio', data: $entidad_limpia,
                es_final: true);
        }
        $empty = $css_id.'.empty();';
        $init = 'integra_new_option('.$css_id.',"Seleccione '.$entidad_limpia.'","-1");';

        return $empty.$init;

    }
```