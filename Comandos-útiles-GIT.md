* Mostrar info del origen y cambiar origin a otro repo (de jesuserro a libricos):
 
```console
git remote show origin
git remote set-url origin https://github.com/libricosdev/libricos.git
```
 
Pregunta siempre pass hacer la siguiente línea:
https://deepakpk.medium.com/git-push-always-asking-username-and-password-e4d5d12b
Descodificar pass con caracteres especiales: https://www.url-encode-decode.com/

```console
git remote set-url origin https://username:password@github.com/libricosdev/libricos.git
git remote -v
```

* Copy paste de JIRA tras crear rama para traerla a la consola:

    * git fetch && git checkout feature/test-borrar-jesus

* Resolución de conflictos de Rafa (resolver siempre en nuestro equipo local):

    * $ git checkout la_rama_que_tiene_conflicto

    * $ git fetch

    * $ git merge --no-ff origin/dev

        * Hace el merge y te dice el fichero (o ficheros) con conflictos (también puedes verlos con git status). Estos ficheros aparecen en color rojo en el phpStorm. Editas esos ficheros y los añades (git add).

    * Luego haces un commit y un push y ya no debería dar problemas

    * También te aconsejo que antes de hacer push de una rama, hagas:

        * En la rama a subir:

            * git fetch

            * git merge --no-ff origin/dev

                * Así te aseguras de que no hay conflictos (al menos en el momento de subir los cambios)

            * git push -u origin HEAD

* Crear rama

    * Crear rama desde JIRA llamada: "feature/nombre_rama"

    * Después en mi local:

        * git fetch --all --prune [gfa] (mantiene coherencia ramas server mías de las de la nube)

        * git pull

        * git checkout feature/nombre_rama (nombre rama creada por JIRA, sin espacios en blanco)

            * git checkout origin master NO TIENE SENTIDO

            * Ejemplo:

                * git checkout feature/NGES-4788_listado-facturas-venta-multidivisa

                    * Branch feature/NGES-4788_listado-facturas-venta-multidivisa set up to track remote branch feature/NGES-4788_listado-facturas-venta-multidivisa from origin.

                    * Switched to a new branch 'feature/NGES-4788_listado-facturas-venta-multidivisa'

    * O bien en mi local: 

        * git fetch && git checkout feature/NGES-5191-traduccion-listado-y-buscador-grupos

        * gfa && git checkout feature/NGES-5191-traduccion-listado-y-buscador-grupos

    * "git pull origin master" es lo mismo que estos 2 comandos:

        * git fetch --all --prune

        * git merge origin master

* Ejemplo creación rama:

    * git checkout -b ...

        * ... feature/templates-cobro-previsiones_NGES-4721

        * ... release/v0.1.0

        * ... hotfix/rama_arreglamos-algo

    * release/v0.1.0

        * https://semver.org/

* git clean -f

    * añade a "ignore list" muchos nuevos ficheros de un folder /tmp para no tenerlo q hacerlo a mano

* Remoto:

    * git remote -v

    * git remote add origin git@bitbucket.org:differenttravel/nges.git

    * git fetch origin (trae cambios del remoto al repo (repo local. El repo remoto se denomina remote)) 

*  List of files about to be updated by `git pull`

    * git fetch && git diff --name-only ..origin

* diff:

    * git diff --stat origin/master (ver cambios)

    * Comparar cambios locales del remoto:

        * git diff master origin/master

        * git diff --cached --stat Ver diferencias entre staging áreas con respecto al repo (cambios q voy a añadir al repositorio local, aún no hablamos de la nube)

        * git log --graph --online

* svn revert -R . 

    * git reset --hard HEAD

    * Lee https://www.evernote.com/shard/s561/sh/5ded4846-312f-4f1c-a009-2a792fe61641/1117209b2c33369acbce24f8557ecd63

    * git checkout Deshace en área de trabajo (working copy)

    * git reset Deshace cambios en staging area y los devuelve esos cambios al working copy

    * Si hemos hecho commit usar:

        * git reset HEAD~1 (de la rama donde estamos, de su cabeza borra uno menos)

        * Deshaz todos por delante hasta una rev (la rev indicada la mantiene): git reset 34Adasd4453453453 (núm revisión)

        * No se pierden los cambios pq quedan en el working copy

            * git reset --soft HEAD~1 (-- medium devuelve cambios al staging y --hard no las devuelve, las borra)

* Borrar rama:

    * Borrado remoto: git push origin --delete <branch_name>

    * Después borrado local: git branch -d <branch_name>

* What's the git equivalent of “svn update -r”?

    * This will move your current HEAD to the given revision. Use "git log" or "gitk" to find the revision you’re looking for:

        * git checkout <sha>

    * This will move your current HEAD to one revision earlier:

        * git checkout HEAD~1

* Crear rama:

    * Crear rama "candig-100" a partir de "dev":

        * git checkout -b candig-100 dev

    * git checkout -b marys-feature master

        * This checks out a branch called marys-feature based on master, and the -b flag tells Git to create the branch if it doesn’t already exist

* Descargar rama existente del remoto (2 opciones):

    * git checkout -b newlocalbranchname origin/branch-name

        * I need to "checkout" the remote branch as a new local branch, and specify a new local branch name

    * git checkout -t origin/branch-name

        * The latter will create a branch that is also set to track the remote branch

* A handy way to push the current branch to the same name on the remote.

    * git push -u origin HEAD

        * Also it can be useful to set upstream tracking information in the local branch, if you haven't already pushed to the origin

* Subir rama "feature/candig-746" al remoto:

    * git push -u origin feature/candig-746 (el -u hace el tracking)

* Para ver las ramas actuales:

    * git branch -a [gba]

    * git branch (ramas locales)

    * git branch -r (ramas remotas)

* Para cambiar de rama:

    * git checkout nombre_rama

* Para fusionar la rama actual con otra:

    * git merge --no-ff rama_a_unir 

        * Estoy en rama master. Si quiero fusionar en ella mis cambios de DEV en remoto, hacer lo siguiente:

        * git merge --no-ff origin/dev

    * git merge --abort (echa atrás merge)

* Para bajar una rama remota:

    * git checkout -b newlocalbranchname origin/branch-name

        * git checkout -b dev origin/dev

* Subir rama dev al remoto:

    * git push origin dev

* Creo rama en remoto desde bitbucket.com

    * git branch -d WEB-XXX

* Ver diferencias cambios locales con el repo:

    * git diff HEAD

* Ver log history en formato bueno:

    * git log --pretty=format:'%h %ad | %s%d [%an]' --graph --date=short master --all

* Ver tags: git tag

* No logro borrar rama en remoto desde mi consola