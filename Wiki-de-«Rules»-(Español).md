# Rules, complemento para GLPI.

## Requisitos:
* GLPI. Si no conoces GLPI pasate por aquí: [http://glpi-project.org/](http://glpi-project.org/). O si prefieres puedes ir directamente al repositorio de _github_: [https://github.com/glpi-project/glpi](https://github.com/glpi-project/glpi)

## Pasos para instalar:
1. Descargue [Last Release](/jsamaniegog/rules/releases/latest).
2. Descomprima la carpeta y súbala al servidor GLPI en la carpeta glpi/plugins/.
3. Vaya a la configuración de complementos(plugins) y presione **Instalar y Activar**.

## Configurar reglas:
Ir a: Configuración > Reglas. En la lista de posibles reglas habrán aparecido algunas nuevas con el prefijo «Reglas - », pulsa en una para añadir una nueva al igual que con las otras reglas de GLPI.

## Notas:
* Si no ves la regla que acabas de añadir puede ser debido al filtro que tienes seleccionado en «Reglas utilizadas para», también ten en cuenta que hay dos pestañas diferentes.
* Si tienes instalado y activado el plugin de _Fusion Inventory_ aparecerá una nueva acción en las reglas de computadores para eliminar el agente.
