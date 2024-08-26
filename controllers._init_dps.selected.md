## selected

La función `selected` genera un fragmento de código JavaScript que selecciona una opción dentro de un elemento HTML `<select>`. Primero valida que el parámetro `entidad` no esté vacío. Si es válido, retorna una cadena de texto con el código JavaScript generado. En caso de error, retorna un array con un mensaje de error.


### Signatura

```php
private function selected(string $entidad): string|array
```
### Parámetros
**$entidad** (string):Nombre de la entidad que se usará para construir el fragmento de código JavaScript.
* * Descripción: Se espera que sea un identificador válido que se usará en el código JavaScript para encontrar el elemento <select>.


### Retorna
* **string**: Un fragmento de código JavaScript que selecciona la opción seleccionada dentro del elemento <select>.
* * Descripción: La cadena generada es let selected = sl_$entidad.find("option:selected");, donde $entidad es reemplazado por el valor del parámetro.

* **array**: Si $entidad está vacío, se retorna un array con un mensaje de error.
* * Descripción: Este array describe el error ocurrido durante la validación.



### Explicación Detallada

* Validación del Parámetro:
* * La función elimina espacios en blanco al principio y al final del valor de $entidad utilizando trim().
* * Se verifica si $entidad es una cadena vacía. Si es así, se retorna un array con un mensaje de error que indica que la entidad está vacía.

* Generación del Código JavaScript:
* * Si $entidad no está vacío, se genera el fragmento de código JavaScript let selected = sl_$entidad.find("option:selected");, donde $entidad es el valor del parámetro.
* Retorno del Resultado:

* * La función retorna el fragmento de código JavaScript si no hay errores.
* * En caso contrario, se retorna un array con el mensaje de error.
* Posibles Errores
* * Entidad Vacía: Si $entidad está vacío después de aplicar trim(), la función retorna un array con un mensaje de error indicando que la entidad está vacía.




### Ejemplos
```php
$entidad = 'mi_select';

$resultado = $this->selected($entidad);

if (is_string($resultado)) {
    echo "Código JavaScript: " . $resultado;
} else {
    echo "Error: " . $resultado['mensaje'];
}
```
### Codigo de la funcion
```php
private function selected(string $entidad): string|array
    {
        $entidad = trim($entidad);
        if($entidad === ''){
            return $this->error->error(mensaje: 'Error entidad esta vacia',data:  $entidad, es_final: true);
        }
        return 'let selected = sl_'.$entidad.'.find("option:selected");';
    }
```

