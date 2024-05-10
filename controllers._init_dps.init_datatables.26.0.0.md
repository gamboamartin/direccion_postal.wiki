## init_datatables

Esta función se utiliza para inicializar un objeto que contiene la configuración para integrar la librería DataTables en una tabla de datos en una página web.

Una vez que se ha inicializado la configuración de DataTables, este objeto puede ser utilizado posteriormente en el frontend para configurar DataTables en una tabla HTML. La librería DataTables se encargará de manejar la visualización y la interacción con los datos tabulares según esta configuración.


### Signatura

```php
final public function init_datatables(array $columns, array $filtro): stdClass

```
### Parámetros
**$columns** (array): Un array que define la configuración de las columnas de la tabla.

**$filtro** (array): Un array que define la configuración de los filtros aplicables a la tabla.



### Retorna
* **stdClass**:   Un objeto estándar de PHP que contiene la configuración inicializada para DataTables.


### Explicación Detallada

* Asigna columns a objeto datatables con el mismo nombre

* Asigna filtro a objeto datatables con el mismo nombre

### Ejemplos
```php
$columns = [
    ['data' => 'id', 'title' => 'ID'],
    ['data' => 'name', 'title' => 'Nombre'],
    ['data' => 'email', 'title' => 'Correo electrónico']
];

$filtro = [
    'id' => ['type' => 'text'],
    'name' => ['type' => 'text'],
    'email' => ['type' => 'text']
];

$datatablesConfig = init_datatables($columns, $filtro);

/*
En este ejemplo, $columns define la configuración de las columnas de la tabla y $filtro define la configuración de los filtros asociados a esas columnas. La función init_datatables devuelve un objeto $datatablesConfig que contiene esta configuración inicializada para DataTables.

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

### Diagrama de Flujo
![controllers _init_dps init_datatables 26-2024-05-10-175339](https://github.com/gamboamartin/direccion_postal/assets/99211671/5b6c9104-5a5e-4910-9698-4ff725bcf1b0)
