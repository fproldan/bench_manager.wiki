HARDCORE!® Migrate es una opción de los sitios de test de ERPNext de Diamo que permite que el cambio de rama de una APP particular sea hecho como debe hacerse un buen cambio de rama, borrando todo rastros de la base de datos antes de migrar el sitio. En esta página se explicará cómo se debe proceder para llevar a cabo un buen HARDCORE!® Migrate.

![](https://user-images.githubusercontent.com/4945122/52864186-5fef3880-3118-11e9-880b-670e0a66b0ae.png)


## Cambio de rama
El cambio de rama es una de las funciones básicas del Bench Manager y se realiza desde el doctype App.
Para realizar un cambio de rama, lo primero que debemos hacer es entrar al doctype de la App que deseamos cambiar de rama. Una vez allí, le daremos al botón Fetch, y una vez finalizado, iremos a Branch Switch a cambiar de rama.
Si la rama que deseamos no aparece en el select del cuadro de diálogo ~~es porque el comando no lo hice yo~~ es porque no la ha encontrado con el fetch o algo así. En este caso, debemos conocer exactamente el nombre de la rama, para poder hacer un Track Remote.
Al apretar en el botón Track Remote, se abrirá un cuadro de diálogo con dos campos de texto. En el primero colocaremos el nombre exacto de la rama, en el segundo, seleccionaremos el remote correcto (aquel que sea x/nombre_de_rama). Una vez completados ambos campos, estamos listos para darle Track y cambiar así de rama.

## HARDCORE!® Migrate
Una vez que hemos cambiado de rama, es hora de pasar a lo que nos importa, la nueva y grandiosa funcionalidad del Bench Manager: el HARDCORE!® Migrate.
Para realizar un HARDCORE!® Migrate debemos ingresar al doctype Site con el nombre del sitio al cual queremos afectar. Una vez allí, entre todas las opciones, veremos el botón de Hardcore Migrate. Al presionarlo, nos abrirá un cuadro de diálogo con un select en el cual seleccionaremos la app a la cual deseamos aplicarle un migrate de manera HARDCORE!®.
Completo el cuadro de diálogo y seguros de ~~que mi código funciona~~ lo que hemos decidido hacer (ya que la responsabilidad recae completamente en manos de quien este llevando a cabo el proceso), apretaremos el botón azul del dialogbox y veremos como las cosas suceden (el proceso puede demorar VARIOS® minutos).

* **NOTA 1:** Para comprobar que el proceso tuvo éxito, deberemos intentar entrar a algún doctype perteneciente a la App en el sitio seleccionado.
* **NOTA 2:** Recordar que el cambio de rama se efectuará para todos los sitios del server mientras que el HARDCORE!® Migrate solo se realizará en aquellos seleccionados. Esto puede causar que algunos sitios dejen de funcionar correctamente.
* **NOTA 3:** Nahuel Operto no se hace cargo de ningún problema generado por el HARDCORE!® Migrate.
* **NOTA 4:** El Bench Manager tiene la opción de hacer un backup del sitio.