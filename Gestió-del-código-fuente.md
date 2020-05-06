Con carácter general, el repositorio contendrá las pruebas, documentos, ficheros de configuración y cualquier otro archivo de interés para el proyecto. 
### Modelo de uso
#### Gestión de ramas
En el repositorio existirán dos ramas de principal importancia:

- _**master**_: Rama en la que se encuentra todo el código desplegable que haya superado las pruebas tanto unitarias y de widgets como de integración.
- _**develop**_: Rama en la que se desarrollarán los nuevos cambios del código. En ella se realizarán las pruebas de integración y específicas previo paso a la rama master.

***

#### Realización de _merge_ y _push_
El flujo de realización de merge entre las ramas master y develop solamente deberá ocurrir cuando los tests hayan sido superados en la rama origen. Esto es, sin importar el sentido de realización de la operación, se deberán superar **todos los tests** sin excepción.

***

#### Realización de _commit_
Los mensajes de los commit deben ser al mismo tiempo cortos y descriptivos. Además, se deberá seguir la plantilla propuesta más abajo.
#### Plantilla para la realización de _commit_
_<Tipo> Título_: Debe ser conciso y expresar la idea general de la incidencia en aproximadamente una línea. En su redacción, se seguirá el siguiente orden de preferencia: participios, infinitivos y sustantivos. El campo tipo hará referencia a uno de los siguientes valores:

- **feat**: Nueva funcionalidad.
- **fix**: Se ha arreglado un bug.
- **docs**: Cambios en la documentación.
- **refactor**: Refactorización aplicada al código.
- **test**: Añadir nuevos tests, refactorizar los existentes. Sin cambios en el código en producción.

_Descripción_: Debe contar con un nivel de detalle suficiente como para que los demás miembros puedan comprender el cambio realizado.