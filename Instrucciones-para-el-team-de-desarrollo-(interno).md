ubicarse en la carpeta o directorio htdocs que es la que contiene todo el historial de git y ejecutar el siguiente comando:

git config --global --add safe.directory C:/xampp/htdocs

---

actualizar todas las ramas de remoto a local:

git pull --all

---

ver todas las ramas actualizadas en local/remoto

git branch --all

---

Solucionar Problemas de puertos (en el caso que el 3306 ya este siendo utilizado en otra instancia mysql)

En el panel de control de XAMPP, haz clic en el botón Config en la fila de MySQL.

Selecciona el archivo my.ini para editarlo (si el mysql se instalo con xampp).

Busca las líneas que dicen port = 3306. Habrá dos de ellas, una en la sección [client] y otra en la sección [mysqld].

Cambiar 3306 por un puerto diferente, como por ejemplo 3307.

---

editar otras configuraciones para acceder a phpmyadmin C:\xampp\phpMyAdmin\config.inc.php (puede ser con block de notas)

