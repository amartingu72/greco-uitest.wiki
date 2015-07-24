Welcome to the greco-uitest wiki!

TestSuite: AllTests

PRecondiciones para el lanzamiento de pruebas

//Comprobar antes que no los haya creado alguien.
delete from users where nickname in ('user01', 'user02') or email in ('user02@greco.es', 'user02@greco.es')

