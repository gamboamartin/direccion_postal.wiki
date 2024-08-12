## key

La función key es un método privado de una clase en PHP diseñado para generar un identificador único a partir de una cadena de texto. Su objetivo principal es recibir una cadena, eliminar cualquier espacio en blanco al principio y al final, y luego retornar la cadena con un prefijo específico, en este caso "dp_". Si la cadena está vacía después de la limpieza, la función maneja este caso devolviendo un error utilizando un método de manejo de errores.


### Signatura

```php
private function key(string $seccion_limpia): string|array
```
### Parámetros
**$seccion_limpia** (string): Es una cadena de texto que representa el nombre de una sección o categoría que se quiere utilizar para generar un identificador. Esta cadena puede contener espacios al principio o al final, los cuales serán eliminados por la función antes de procesarla.



### Retorna
* **string|array**:   Una cadena de texto que comienza con el prefijo "dp_" seguido del valor de $seccion_limpia después de haber eliminado los espacios en blanco al inicio y al final. Si la cadena $seccion_limpia está vacía (después de aplicar trim()), la función no retorna una cadena, sino que maneja el error llamando al método $this->error->error.



### Explicación Detallada

* Definición del Método:
* * private function key(string $seccion_limpia): string|array
* * Es un método privado, por lo que solo puede ser llamado dentro de la misma clase.
* * Acepta un parámetro de tipo string llamado $seccion_limpia.
* * Retorna un valor que puede ser de tipo string o array.

* Limpieza de Espacios:
* * $seccion_limpia = trim($seccion_limpia);
* * Usa la función trim() para eliminar los espacios en blanco al principio y al final de la cadena $seccion_limpia. Esto asegura que la cadena esté limpia de espacios extra que podrían interferir con la generación del identificador.

* Verificación de Cadena Vacía:
* * if ($seccion_limpia === '') {
* * Comprueba si la cadena $seccion_limpia está vacía después de la limpieza. La comparación estricta (===) asegura que la cadena esté exactamente vacía y no simplemente nula o falsa.

* Manejo de Error:
* * return $this->error->error(mensaje: 'Error seccion_limpia esta vacia', data: $seccion_limpia, es_final: true);
* * Si la cadena está vacía, llama a un método de manejo de errores $this->error->error() para procesar el error.
* * Pasa un mensaje de error, los datos de la cadena vacía, y un indicador (es_final: true) que probablemente marca que este error es crítico o final.

* Generación del Identificador:
* * return "dp_$seccion_limpia";
* * Si la cadena no está vacía, genera y retorna una nueva cadena que consiste en el prefijo "dp_" seguido del valor limpio de $seccion_limpia.





### Ejemplos
```php
$seccion_limpia = "  usuarios  ";
$resultado = $this->key($seccion_limpia);
//dp_usuarios
```

### Código de la Función
```php
 private function key(string $seccion_limpia): string|array
    {
        $seccion_limpia = trim($seccion_limpia);
        if($seccion_limpia === ''){
            return $this->error->error(mensaje: 'Error seccion_limpia esta vacia', data: $seccion_limpia,
                es_final: true);
        }
        return "dp_$seccion_limpia";
    }
```