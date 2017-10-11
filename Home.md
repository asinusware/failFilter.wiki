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
1.	Ejecutar el script PoisonIvy.sh y redirigirlo a un archivo status.txt. Podremos Visualizar el reporte original en pantalla usando el comando cat con status.txt como argumento.
2.	Extraer todas las fallas de hoy desde status.txt. Vamos a generar una “hash table” de TODAS las fallas que arrojó el Poison. Es una tabla que tiene 3 campos separados por signo tabulador: RACK, NODO y FALLA, donde RACK representa la serie del rack, NODO es una concatenación de la letra U, seguida del número de UUT, seguido de “:”, seguido de dos espacios en blanco, seguido del serial del nodo. FALLA es la descripción de la falla de ese nodo. Podemos hablar de que RACK y NODO conforman el ID de la base de datos de fallas.
3.	Antes que nada, debe existir un archivo llamado ayer.txt que vamos a copiar con otro nombre (que incluye la fecha de ayer y un entero consecutivo por si hay mas archivos del mismo día) y lo almacenaremos en una carpeta llamada historial. Si es la primera vez que se ejecuta el programa entonces el archivo estará vacío. Debe existir un archivo llamado hoy.txt y si no está vacío lo vamos a renombrar como ayer.txt. NOTA: los pasos anteriores son indispensables porque forman parte del algoritmo. Luego, la base de datos que se mencionó anteriormente se vacía al archivo llamado “Hoy.txt” (representa las fallas del día de hoy). Así tendríamos entonces un archivo llamado “Ayer.txt” que tendría la base de datos de fallas del día anterior (ya corregida habiendo revisado los nodos en físico) y uno llamado hoy.txt que contiene las fallas nuevas sumadas con las fallas pendientes (las que están vigentes desde ayer) y además se tendrá en otra carpeta llamada historial un registro de todas las fallas de días anteriores.
4.	Retomar hoy las fallas pendientes de ayer. Se va a buscar en hoy.txt cada registro de ayer.txt y si ese registro se halla, se va a reemplazar el registro de hoy.txt con el registro de ayer.txt. [  vaciar el registro de ayer.txt a un archivo llamado pendientes.txt.] y aquel registro de ayer.txt que no se encuentre en hoy.txt se va a borrar de ayer.txt. Luego, como en la vida real ya revisamos y etiquetamos con cinta las fallas de ayer, ya no se necesitan analizar hoy, solo las nuevas. Es decir, se va a buscar cada registro de Hoy.txt en el archivo ayer.txt [pendientes.txt] y si ese registro no aparece entonces lo vaciamos al archivo nuevas.txt. Las búsquedas anteriores es con base en el ID de cada registro, o sea RACK y NODO.
5.	Se procede a generar dos reportes: el preliminar de fallas para debug y otro para mí de solo fallas nuevas para definirlas con más exactitud y etiquetarlas. El preliminar no es más que el archivo hoy.txt (ya modificado). El preliminar se pega en una hoja de Excel funcionando como base de datos, y en otra hoja de Excel con ayuda de fórmulas (por ejemplo: BUSCAR()) se irá haciendo un informe por rack, dándole la apariencia del reporte de fallas que todos conocemos y se envía por correo a Manufactura. 
6.	El archivo nuevas.txt se copia en Excel y se imprime para luego ir en físico a cada nodo y definir mejor la falla, anotarla con pluma y etiquetar el nodo. Después, se va a modificar el archivo hoy.txt con los cambios que se anotaron con pluma.

VENTAJAS 
“Recuerdas” qué nodos ya revisaste anteriormente y no necesitas volver a revisarlos ni etiquetarlos.
Es posible tener un historial de fallas de los nodos guardando diario una copia de “ayer.txt” renombrando con la fecha y que sería procesable por computadora para futuras consultas/análisis, por ejemplo, buscar una serie con el buscador de Windows.
No se requiere copiar a mano (lápiz y papel) las fallas para ir a revisarlas pues se puede imprimir la tabla nuevos.txt

DESVENTAJAS
Puede ocurrir que se reporte un nodo con una falla equivocada, es decir, reportar una de ayer siendo que hoy tiene otra diferente.
Si alguien quita le etiqueta de la falla y no se ha reparado, puede permanecer sin etiquetar y por tanto fallando por varios días. Se puede apalear guardando una copia cada día de ayer.txt renombrando con fecha y buscando qué series de nodo aparecen desde hace mucho con ayuda del buscador de windows.
De momento sigue la tediosa tarea de tener que hacer conexión manual al nodo (se agrava si el nodo está apagado o desconectado de la red teniendo que acudir físicamente hacia él) y tener que ir a etiquetar con cinta. Esto se puede apalear un poco si se hacen dos o más reportes de falla por día a manera de que sean menos nodos para el día siguiente.

