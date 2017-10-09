# Manual del programa FAILFILTER
Herramienta que agiliza la elaboración del reporte de las fallas.

Requerimientos generales: Se debe enviar el reporte a más tardar las 5 p.m. Yo tardo tardo 35 minutos en actualizar el T.R. Si entro a las 4:45 p.m. entonces cuento con aproximadamente 35 minutos para elaborar el reporte de fallas (suponiendo que el PoisonIvy demora 5 minutos en generarse).

Proceso general y normal para reportar las fallas:
1.	Ejecutar el script PoisonIvy.sh que arrojará en pantalla un reporte del estado general de los racks y cada uno de sus nodos.
2.	Nos enfocamos en el estatus de los racks que se arroja al final del reporte. Si el rack tiene fallas, se copia el encabezado que contiene la información del rack y la lista de sus nodos con fallas
3.	Se corrige y precisa la información de la falla conectándose al nodo.
4.	Se etiqueta la falla en el nodo con cinta.
5.	Se reporta hacia el team manufactura por correo electrónico.

Proceso anterior modificado para failFilter.sh y detallado (nivel 1).
1.	Ejecutar el script PoisonIvy.sh y redirigirlo a un archivo /root/develop/bash/status.txt. Visualizar el reporte en pantalla con el comando cat con status.txt como argumento.
2.	De status.txt vamos a Generar una “hash table” de TODAS las fallas que arrojó el Poison. Es una tabla que tiene 3 campos separados por signo tabulador: RACK, NODO, FALLA, donde RACK representa la serie del rack, NODO es una concatenación de la letra U, seguida del número de UUT, seguido de “:”, seguido de dos espacios en blanco, seguido del serial del nodo. FALLA es la descripción de la falla de ese nodo. Podemos hablar de que RACK y NODO conforman el ID de la base de datos de fallas.
3.	La base de datos anterior se vacía a un archivo llamado “Hoy.txt” (representa las fallas del día de hoy), y se debe tener un archivo llamado “Ayer.txt” que va a tener una base de datos de fallas pero del día anterior. Si no hubo fallas ayer o es primera vez que se ejecuta failFilter.sh entonces se debe contar de cualquier manera con el archivo “Ayer.txt” pero obviamente estará vacío. 
4.	Retomar hoy las fallas pendientes de ayer. Se va a buscar en hoy.txt cada registro de ayer.txt y si ese registro se halla, se va a vaciar el registro de hoy.txt a un archivo llamado pendientes.txt. Luego, como en la vida real ya revisamos y etiquetamos con cinta las fallas de ayer, ya no se necesitan analizar hoy, solo las nuevas. Es decir, se va a buscar cada registro de Hoy.txt en el archivo pendientes.txt y si ese registro no aparece entonces lo vaciamos al archivo nuevas.txt. Las búsquedas anteriores es con base en el ID de cada registro, o sea RACK y NODO.
5.	Se procede a generar dos reportes: el preliminar de fallas para debug y otro para mí de solo fallas nuevas para definirlas con más exactitud y etiquetarlas. El preliminar no es más que una fusión de pendientes.txt con nuevas.txt pero ordenando los registros primero por rack y en segundo lugar por la posición (por ejemplo U3) y se redirige hacia ayer.txt (sobreescribiendolo). El archivo nuevas.txt se copia en Excel y se imprime.
6.	El preliminar se pega en una hoja de Excel funcionando como base de datos, y en otra hoja de Excel con ayuda de fórmulas (por ejemplo: BUSCAR()) se irá haciendo un informe por rack, dándole la apariencia del reporte de fallas que todos conocemos.

VENTAJAS 
“Recuerdas” qué nodos ya revisaste anteriormente y no necesitas volver a revisarlos ni etiquetarlos.
Es posible tener un historial de fallas de los nodos guardando diario una copia de “ayer.txt” renombrando con la fecha y que sería procesable por computadora para futuras consultas/análisis, por ejemplo, buscar una serie con el buscador de Windows.
No se requiere copiar a mano (lápiz y papel) las fallas para ir a revisarlas pues se puede imprimir la tabla nuevos.txt

DESVENTAJAS
Puede ocurrir que se reporte un nodo con una falla equivocada, es decir, reportar una de ayer siendo que hoy tiene otra diferente.
Si alguien quita le etiqueta de la falla y no se ha reparado, puede permanecer sin etiquetar y por tanto fallando por varios días. Se puede apalear guardando una copia cada día de ayer.txt renombrando con fecha y buscando qué series de nodo aparecen desde hace mucho con ayuda del buscador de windows.
De momento sigue la tediosa tarea de tener que hacer conexión manual al nodo (se agrava si el nodo está apagado o desconectado de la red teniendo que acudir físicamente hacia él) y tener que ir a etiquetar con cinta. Esto se puede apalear un poco si se hacen dos o más reportes de falla por día a manera de que sean menos nodos para el día siguiente.

