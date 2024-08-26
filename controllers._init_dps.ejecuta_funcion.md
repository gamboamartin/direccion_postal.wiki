## ejecuta_funcion

La función `ejecuta_funcion` genera una cadena de texto que representa una llamada a una función en JavaScript. La función usa el nombre de la entidad proporcionada para construir el nombre de la función a invocar. Si el parámetro `entidad` está vacío, la función retorna un array con un mensaje de error.


### Signatura

```php
private function ejecuta_funcion(string $entidad): string|array
```
### Parámetros
**$entidad** (string):Nombre de la entidad que se usará para construir el nombre de la función en JavaScript.
* * Descripción: Se espera que sea un identificador válido que se usará para formar el nombre de la función a ejecutar.



### Retorna
* **string**: Una cadena de texto que representa una llamada a una función en JavaScript.
* * Descripción: Descripción: La cadena generada es asigna_$entidad(selected.val());, donde $entidad es reemplazado por el valor del parámetro.


* **array**: Si $entidad está vacío, se retorna un array con un mensaje de error.
* * Descripción: Descripción: Este array describe el error ocurrido durante la validación.




### Explicación Detallada

* Validación del Parámetro:
* * La función elimina espacios en blanco al principio y al final del valor de $entidad utilizando trim().
* * Se verifica si $entidad es una cadena vacía. Si es así, se retorna un array con un mensaje de error que indica que la entidad está vacía.

* Generación de la Cadena de Texto:

* * Si $entidad no está vacío, se genera la cadena de texto asigna_$entidad(selected.val());, donde $entidad es el valor del parámetro.
* Retorno del Resultado:

* * La función retorna la cadena de texto generada si no hay errores.
* * En caso contrario, se retorna un array con el mensaje de error.
* Posibles Errores
* * Entidad Vacía: Si $entidad está vacío después de aplicar trim(), la función retorna un array con un mensaje de error indicando que la entidad está vacía.




### Ejemplos
```php
$entidad = 'mi_funcion';

$resultado = $this->ejecuta_funcion($entidad);

if (is_string($resultado)) {
    echo "Código JavaScript: " . $resultado;
} else {
    echo "Error: " . $resultado['mensaje'];
}
```
### Codigo de la funcion
```php
private function ejecuta_funcion(string $entidad): string|array
    {
        $entidad = trim($entidad);
        if($entidad === ''){
            return $this->error->error(mensaje: 'Error entidad esta vacio',data:  $entidad, es_final: true);
        }
        return 'asigna_'.$entidad.'(selected.val());';
    }
```

