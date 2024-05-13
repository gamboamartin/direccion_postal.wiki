## selector

Esta función se encarga de generar un selector jQuery basado en el parámetro proporcionado `entidad`. Retorna el selector correspondiente si el parámetro está presente y no está vacío, o un mensaje de error en caso contrario.



### Signatura

```php
private function selector(string $entidad): string|array

```
### Parámetros
**$entidad** (string): El nombre de la entidad para la que se va a generar el selector jQuery.



### Retorna
* **string|array**:   Un selector jQuery si el parámetro proporcionado es válido, o un mensaje de error si el parámetro está vacío.



### Explicación Detallada

1. **Validación del parámetro**:
   - Se utiliza la función `trim()` para eliminar espacios en blanco alrededor del parámetro `$entidad`.
   - Se verifica si `$entidad` está vacío. Si es así, se devuelve un mensaje de error utilizando el objeto `error`.

2. **Generación del selector jQuery**:
   - Si el parámetro `$entidad` no está vacío, se construye el selector jQuery correspondiente concatenando el nombre de la entidad con `"_id"` y precediéndolo con `"#"`.

3. **Retorno**:
   - Si el parámetro `$entidad` es válido, se retorna el selector jQuery generado.
   - En caso de que el parámetro `$entidad` esté vacío, se retorna un mensaje de error indicando que la entidad está vacía.



### Ejemplos
```php
$entidad = 'mi_entidad';

$resultado = selector($entidad);

if (is_string($resultado)) {
    echo "El selector jQuery generado es: $resultado";
} else {
    echo "Se produjo un error al generar el selector:";
    print_r($resultado);
}

```

### Código de la Función
```php
private function selector(string $entidad): string|array
    {
        $entidad = trim($entidad);
        if($entidad === ''){
            return $this->error->error(mensaje: 'Error entidad esta vacia',data:  $entidad, es_final: true);
        }
        return '$("#'.$entidad.'_id")';
    }
```