# 💻 cmdn00b
Guía de comandos básicos en CMD.

## Qué es CMD? Qué puedo hacer con ella? Para qué la necesito?
🎬 [Ver vídeo de demostración en YouTube](https://www.youtube.com/watch?v=dJSYTJMU4GQ)


## 🚀 En marcha ...
Entra en CMD (Pulsa teclas WIN+R y escribe ```cmd``` e Intro)

Debes ver algo como esto:

<img width="704" height="354" alt="image" src="https://github.com/user-attachments/assets/b7d51c10-a4cf-4982-81ed-ebb8513d6889" />

Teclea ```help``` y verás. 


## 🐤 Primeros pasos
### Mostrar por la salida estándar

Ejecuta en la terminal `echo Hola mundo!`

Ejecuta `echo %USERNAME%`

### Redirige la salida (Operador '>')

Ejecuta `echo "ola %USERNAME% > salida.txt`

### Revisa el contenido de un fichero

Ejecuta `type salida.txt`

## 🧭 Navegación

El prompt indica el directorio en el que estás.

### Listar el contenido del directorio actual

Ejecuta: ```dir```

### Crea carpetas

Crea una: ```mkdir Proyecto```

Crea múltiples: ```mkdir C1,C2,C3,C4,C5```

¿Eres más rápido con el ratón? Lo dudo. Prueba a crear un directorio por cada uno de los compañeros de fila con su nombre. Voilà. 

### Navega por el sistema de archivos

Entra en Proyectos: ```cd P``` **Pulsa tabulador para autocompletado!**
Vuelve al directorio anterior: ```cd ..```

### Borra carpetas
Borra C2: ```rmdir C2```

Verifica el borrado listando los archivos del directorio (ya tú sabes).

## 🗃️ Manipulación de ficheros

### Copia ficheros

Copia salida.txt a C3: ```copy ..\salida.txt C3\.```

Entra en C3 (ya tú sabes) y haz una **copia** de seguridad de salida.txt: ```copy salida.txt salida.txt.bck```

### Mueve ficheros

Dentro de C3 crea una carpeta BACKUP (ya tú sabes) y **mueve** el fichero con extensión bck a ese directorio: ```move ..\salida.txt.bck .```

### Reto
Borra el directorio C3. ¿Puedes?

Echa un 👀 a la ayuda: ```help rmdir```

## 🍄 Level up

*Quien quiera peces que use help*

Muestra el árbol de directorios de Proyecto.

Muestra el árbol de directorios junto con los ficheros que contiene cada uno.

Copia la carpeta "Proyecto" quedando como "Proyecto-copia".

Borra de un solo comando el directorio Proyecto. 

## 🥇 Pro

Arranca un programa: ```start libreoffice```

Crea un fichero odf usando openoffice y guárdalo como "mis_notas.odf". Cierra openoffice con ratón o `Alt + F4`.

Navega en la terminal hasta la carpeta donde hayas guardado tus notas y abre ese fichero: ```start mis_notas.odf```

Crea tres ficheros con extensión txt usando echo (ya tú sabes) y usa un comando para borrar los tres: ```del *.txt```

*You've come far kid. Congrats!* 

## 🪄 Máster

Descarga un fichero: comando `curl`

Descromprime un fichero: comando `tar -xf`

**Agradecimientos a Aida y Javier**


# Preparando entorno portable MySQL

## 🏗️ Creación del entorno
- [ ] Conecta tu USB stick y averigua la unidad asignada. 

- [ ] Abre una terminal con Win+R teclea `cmd` e Intro. A partir de este punto, todos los pasos deben ser ejecutados en consola.

- [ ] Sitúate en la raíz de tu USB. 

- [ ] Crea una carpeta "MiEntornoPortable" y accede al directorio.

- [ ] Crea una carpeta "MiMySQLPortable" y accede al directorio.

## ⏬ Descarga MySQL Comunity Edition

<img width="1126" height="84" alt="image" src="https://github.com/user-attachments/assets/f7265780-78f5-4c57-9293-3a45b9b5875b" />

- [ ] Descarga la versión 'no-install' de MySQL(c) de esta URL "https://dev.mysql.com/get/Downloads/MySQL-26.10/mysql-26.10.0.1-winx64.zip"

      Tip: 'Crtl + Shift + V' para pegar texto en una terminal.
      
- [ ] Descomprime el zip.

## 👩‍🔧 Configuración de MySQL
Se usa una versión 'no-install' por lo que es necesario hacer la configuración a mano. En caso de usar el instalador, el asistente solicita los datos de configuración.

⚠️ La versión 'no-install' **no** instala el SGBD como servicio autoarrancable. Esto quiere decir que es necesario saber como 'levantar' el servicio manualmente cada vez que sea necesario usarlo. 

### Generación del fichero my.ini
- [ ] Abre el notepad desde consola.
      
- [ ]  Añade la siguiente información **adaptando los valores de basedir y datadir indicando el directorio donde hayas descomprimido el zip** y guarda el fichero como 'my.ini' dentro de la carpeta 'MiMySQLPortable':

```[text]
[mysqld]

# Directorio de instalación
basedir=C:/MySQL

# Directorio de datos
datadir=C:/MySQL/data

# Puerto de escucha
port=3306

# Solo aceptar conexiones desde este ordenador
bind-address=127.0.0.1

# Codificación predeterminada
character-set-server=utf8mb4
collation-server=utf8mb4_0900_ai_c #utf8mb4_es_0900_ai_ci

# Registro de errores
log-error=C:/MySQL/logs/mysql-error.log

# Número máximo de conexiones
max_connections=20

# Motor de almacenamiento
default-storage-engine=InnoDB

[client]

port=3306
default-character-set=utf8mb4
```

### Secciones
* [ mysqld ]: sección de configuración del servicio
* [ client ]: sección para definir configuración de programas cliente como mysqldump, mysql, mysqladmin, ...

## 🏛️ Inicializa el SGBD
- [ ] Sitúate en el directorio "bin" dentro de "MySQLPortable" y **adapta** el comando siguiente para crear un usuario **root**. Debes indicar la ruta al fichero my.ini en el parámetro --defaults-file. 
`mysqld.exe --defaults-file=C:\MySQL\my.ini --initialize --console` 

- [ ] ⚠️⚠️⚠️ Custodia la contraseña que se muestra por pantalla ⚠️⚠️⚠️

## 🏎️ Arrancando el servicio del SGBD

- [ ] Arranca el servicio: `mysqld.exe --defaults-file=C:\MySQL\my.ini --console`

## 🔌 Conecta un cliente al SGBD

- [ ] Sin cerrar la ventana anterior, abre una nueva solapa y ejecuta el **cliente de línea de comandos** recordando **adaptar la ruta a --defaults-file a tu configuración**: `mysql.exe --defaults-file=C:\MySQL\my.ini -u root -p`
      
- [ ] El prompt cambia a `mysql>` y podrás ejecutar tu primera sentencia sql: `select version()` y/o `show databases;`

## 🚪 Parando el servicio del SGBD
      
- [ ] Ejecuta el siguiente comando adaptando **--defaults-file**: `mysqladmin --defaults-file=C:\MySQL\my.ini -u root -p shutdown`

## ⭐ Recuerda
* Custodia la clave de root. 
* Cómo arrancar el servicio.
* Cómo conectar el cliente.
* Cómo salir del cliente.
* Cómo parar el servicio. 

 

