## limpia_selectores

Esta función recibe un arreglo de selectores y realiza la limpieza e inicialización de cada uno de ellos. Retorna un string que contiene el código JavaScript para limpiar e inicializar los selectores, o un mensaje de error si alguno de los selectores está vacío o si se produce un error al generar el código.


### Signatura

```php
private function limpia_selectores(array $selectores): array|string
```
### Parámetros
**$selectores** (array): Un arreglo de nombres de selectores que se van a limpiar e inicializar.


### Retorna
* **string|array**:  Una cadena de código JavaScript que limpia e inicializa los selectores si los parámetros proporcionados son válidos, o un mensaje de error si alguno de los selectores está vacío o si se produce un error al generar el código.



### Explicación Detallada

1. **Iteración sobre los selectores**:
   - Se recorre el arreglo de `$selectores` utilizando un bucle foreach para procesar cada selector individualmente.

2. **Validación de cada selector**:
   - Se utiliza la función `trim()` para eliminar espacios en blanco alrededor de cada selector.
   - Se verifica si el selector está vacío. Si lo está, se devuelve un mensaje de error utilizando el objeto `error`.

3. **Generación del código para cada selector**:
   - Se genera un identificador de entidad `$entidad` basado en el selector.
   - Se obtiene el identificador CSS correspondiente utilizando la función `selector`.
   - Se genera el código JavaScript para limpiar e inicializar el selector utilizando la función `limpia_selector`.

4. **Construcción del resultado**:
   - Se concatena el código JavaScript generado para cada selector en una única cadena `$limpia_selectores`.

5. **Retorno**:
   - Si todos los selectores son válidos y se genera correctamente el código para cada uno, se retorna la cadena `$limpia_selectores` que contiene el código JavaScript.
   - Si algún selector está vacío o se produce un error al generar el código para alguno de los selectores, se retorna un mensaje de error indicando la naturaleza del problema.

### Ejemplos
```php
// Ejemplo 1: Parámetros válidos
// Ejemplo 1: Selectores válidos
$selectores1 = ['selector1', 'selector2', 'selector3'];
$resultado1 = limpia_selectores($selectores1);

echo "Código JavaScript generado:";
echo $resultado1;

// Ejemplo 2: Selector vacío
$selectores2 = ['selector1', '', 'selector3'];
$resultado2 = limpia_selectores($selectores2);

echo "Mensaje de error:";
print_r($resultado2);

```

### Código de la Función
```php
private function limpia_selectores(array $selectores): array|string
    {
        $limpia_selectores = '';
        foreach ($selectores as $selector) {

            $selector = trim($selector);
            if($selector === ''){
                return $this->error->error(mensaje: 'Error selector esta vacio', data: $selector, es_final: true);
            }

            $entidad = "dp_$selector";

            $css_id = $this->selector(entidad:$entidad);
            if (errores::$error) {
                return $this->error->error(mensaje: 'Error al generar css_id', data: $css_id);
            }

            $limpia = $this->limpia_selector(css_id: $css_id, entidad_limpia: $selector);
            if (errores::$error) {
                return $this->error->error(mensaje: 'Error al generar limpia', data: $limpia);
            }
            $limpia_selectores.=$limpia;
        }
        return $limpia_selectores;
    }
```