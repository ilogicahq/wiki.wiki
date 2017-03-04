# Branching Model: Incorporar Features o Hotfixes

Siempre que trabajamos en un proyecto, lo ideal es hacerlo lo más ordenado posible, para así agilizar la lectura del avance del desarrollo y evitar sobreescribir cambios.

Lo ideal para esto es que cada **feature** o **hotfix** lo trabajemos en una rama nueva y de esta manera no intervenir con la estabilidad del proyecto.

Cuando estemos listos para integrar estas correcciones o mejoras, lo ideal es hacerlo con `rebase` y **pull request**, así el historial de **commits** queda mucho más ordenado y evitamos pasar a llevar algo al no estar revisando la integración, ya que de esta forma se evitan los posibles conflictos en el código.

Lo primero que debemos hacer es realizar `git push` de todos tus **commits** locales a tu branch donde estás desarrollando el *feature* o *hotfix* y posterior a esto actualizar la *branch* donde irán implementados los cambios, en este caso usaremos **master**.

```sh

$ git checkout master
$ git pull origin master
```
Ahora que **master** está al día con el repositorio remoto, podemos volver a nuestra *branch*

```sh

$ git checkout <your-branch-name>
```

Utilizaremos `fetch` para obtener todas las referencias a las ramas del repositorio remoto.
Posterior a esto comenzaremos el `rebase` desde **master**. En el cual actualizaremos nuestra branch con respecto a los avances de **master** y pondremos nuestros **commits** al final.

```sh

$ git fetch origin
$ git rebase origin/master
```

> Si sólo hay un sólo origen remoto (origin), no es necesario escribir *origin* en **fetch** y **rebase**.

La función `rebase` se pondrá a comparar cada **commit** con los avances de **master**, lo más probable es que en algunos archivos encuentre algunos **conflictos**. Esto lo podemos resolver directamente desde nuestro editor de texto, integrando los cambios o seleccionando la pieza de código correcta.

Podemos revisar más íntegramente revisando el `status` de nuestra branch


```sh

$ git status
```

> Es normal que veamos documentos muy desactualizados con respecto al trabajo que hicimos, eso es porque `rebase` compara desde el primer **commit** que se hizo en la *branch* donde estábamos desarrollando el *feature* o *hotfix*

Cuando hayamos finalizado de corregir el archivo, podemos validar los cambios añadiéndolos al flujo del `rebase`

```sh

$ git add <file>
```

Si ya no hay conflictos en el **commit** actual, debemos continuar con el `rebase`

```sh

$ git rebase --continue
```
Cuando todo esté correcto y el `rebase` haya finalizado, debemos hacer `push` de nuestros cambios a nuestra rama actual.

```sh

$ git push origin <your-branch-name> -f
```
Ahora estamos listos para hacer **Pull Request** a nuestra branch principal, este lo podemos realizar directamente desde la página en la que estemos gestionando nuestro repositorio *(GitHub o BitBucket)*, lo ideal es que al integrar nuestra rama la cerremos. Para cualquier otro cambio, podemos abrir una nueva.

---

**Franco Moya** | *hello@ravenous.io*