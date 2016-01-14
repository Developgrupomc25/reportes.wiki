### REPORTES
Se podrán instalar en cualquier módulo, siempre y cuando dentro de la carpeta del módulo se encuentre otra carpeta con el nombre de "Reports", y dentro de ella los archivos necesarios para poder realizar los reportes.

***
**Archivos Necesarios**
***
* Init.py: Este archivo importa el nombre de cada uno de los reportes que se van a realizar con el nombre de: print_nombre.py.
* nombre.py: Este archivo contiene las funciones para poder obtener el reporte, con la clase principal, la cuál llevará el nombre de print_nombre; con la función principal "def__init__" que contiene el contexto para la realización del reporte definiendo el tiempo y las siguientes funciones que se pueden realizar dentro de la misma clase. También se encuentra la ruta en donde se alojarán los archivos que contienen los reportes.
* print_nombre.mako: Este archivo contiene la vista y el diseño del reporte en donde mediante etiquetas html y mako, éstos mandan a llamar los campos que se requieran visualizar en el reporte, en conjunto del nombre de los campos que se deseen utilizar en el reporte. El diseño se maneja mediante divs y tablas que permiten el diseño del reporte, así como estilos que  estarán dentro de las mismas etiquetas o en la etiqueta "Style", en la cuál se pueden ingresar estilos css.
* print_nombre.xml: En este archivo contiene las caracteristicas del reporte como: 

        * Id
        * Nombre
        * Tipo de reporte (en todos los reportes es de tipo "Webkit"
        * La ruta del reporte
        * El nombre con el que aparecerá en la plataforma OpenErp para identificar el reporte.
***

Nota:No se pueden Cambiar los documentos con terminación nombre.py y nombre_view.xml en conjunto con los nombres a los objetos.

Nota: La carpeta de los reportes debe estar dentro de la carpeta del módulo, el cuál  debe tener el nombre del mismo módulo y es así como se encontrará en el sistema para poder ser instalado.

Nota:En la plataforma OpenErp debe ser instalado el módulo "motor de informes webkit", para que los reportes puedan ser visualizados, al igual que la configuración del webkit_path en parámetros del sistema. 

Nota: Es necesario que el reporte sea mandado a llamar en el archivo openerp.py de la carpeta del módulo para que se pueda ver en el módulo el reporte que se desea realizar.