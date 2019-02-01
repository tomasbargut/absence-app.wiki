Para cada Model se tomara las siguiente convenciones:

* Para la definición de la entidades o modelos se tomara como referencia los patrones de mapeo relacionales[https://en.wikipedia.org/wiki/Object-relational_mapping](Referencia...) SOLO PARA DEFINIRLAS

* El nombre de la clase de acceso al modelo se llamará: "Data${modelo}". 
     i.e.: Para la tabla user sera DataUser
* Se utilizaran los métodos save(), update(), get() y all() para guarda, actualizar, obtener uno y obtener todos respectivamente. Por defecto se tomara como parámetro el id, de querer buscar por un campo agregará "By${campo}" al metodo. i.e: Para obtener los user por nombre de usuario se deberá implementar el método "getByUsername()"
