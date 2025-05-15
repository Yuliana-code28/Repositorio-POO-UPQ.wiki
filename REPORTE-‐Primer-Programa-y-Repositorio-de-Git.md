# INTRODUCCIÓN 
En nuestras últimas dos sesiones de clase, estuvimos trabajando en la creación de un programa en Java y un repositorio en github, en este reporte estaré hablando sobre lo realizado en dichas clases.
# DESARROLLO
* Código de java.

Iniciando con el código en java, se realizó un clásico "hola mundo".
El código es el siguiente:

> public class HelloWorld {

> 	public static void main (String[] args){

> 		System.out.println("Hello world"); }

> }

Después de crear el programa, ejecutamos el comando "javac (nombre del archivo).java", en mi caso "javac HelloWorld.java", esto crea un archivo de tipo clase, con él que posteriormente pude ejecutar el programa, tal cuál se muestra en la imagen, se uso el comando:

![image](https://github.com/user-attachments/assets/af76457c-ef16-4884-8bf8-dd7b8db18eff)

Y aquí está el llamado usando ese archivo de tipo clase:

![image](https://github.com/user-attachments/assets/97ef5059-184d-48b8-9f72-e7f82f4c1458)

* Configuración git, crear repositorio.

Para crear un repositorio primero fuí a al apartado "crear nuevo repositorio", añadí un titulo y una descripción y lo deje como publico.
Ahora, en el cmder, generé una llave con el comando:
> ssh-keygen -t ed25519 -C “124048858@upq.edu.mx"

Esto dio como resultado una llave pública y otra privada.

Ahora fuí a Github y agregué la llave **PUBLICA**  en  **"SSH KEY"** del apartado **"ssh and GPG keys"** en configuración:

![image](https://github.com/user-attachments/assets/bffedfd9-0a9d-4b28-869e-78598aa538ec)

Después de eso, en cmder use el comando:
> eval "$(ssh-agent -s)"

Esto genera un agente, después de eso, use:

> ssh-add vaide@Yulislapp ~/.ssh/id_ed25519

que sirvió  para agregar una clave privada al agente ssh.
Para corroborar, ejecute el comando:
> ssh -T git@github.com

Como todo salió  bien, simplemnete me apareció un mensaje de confirmación en la consola.
Como parte de los ultimos pasos, me dirigí a la carpeta (main) y vincule mi repositorio local con github, con el código:
> git remote add origin git@github.com:Yuliana-code28/Repositorio-POO-UPQ
***
Luego puse los comandos:
> git push -u origin main

> git push

> git pull

Donde:
* "git push -u origin main" es para guardar los cambios en el repositorio remoto (el de githhub) y se asegura de que los guarde en futuras veces
* "git push -u" es simplemente para guardar esos cambios pero sin hacerlo en el futuro
* "git pull" descarga los cambios recientes del repositorio, ayuda a mantener el código actualizado.
# RESULTADO
Repositorio ya en Github.

![image](https://github.com/user-attachments/assets/ed5b370f-7003-4fd9-a299-65da45929f65)

# CONCLUSIONES
Creo que la parte del codigo de Java fue bastante sencilla, pero la configuración de git puede ser un poco confunsa, sin embargo, creo que con practica será mucho más sencillo. 