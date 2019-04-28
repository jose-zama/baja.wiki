# Características generales

La plataforma consistiría en una aplicación web la cual permitiría a:

## Compra de EMAT a través de co-financiamiento

Personas físicas o morales(hospitales) podrían registrar un EMAT para su expresar la necesidad de un EMAT. A su vez, usuarios dados de alta como inversionistas, podrán invertir y recibir un porcentaje de ganancias una vez el EMAT sea puesto en funcionamiento. 

Organizaciones gubernamentales, centros de investigación, universidades, organizaciones civiles sin fines de lucro, proveedores y similares podrían hacer donaciones, dinero libre de impuestos, y convertirse así en patrocinadores.

## Acceso al uso de EMAT 

Una vez que se haya recaudado el dinero y se haya hecho la compra, el proveedor procedería a instalar el EMAT y dar acceso al equipo por medio de la plataforma. Beneficiarios como médicos y clínicas, podrán agendar el uso del equipo y hacer el pago por medio de la plataforma. A estos ingresos se le restará el gasto de mantenimiento y operación del equipo, y posteriormente se dividiría el restante entre los socios.

## Acceso a datos de resultados

El uso de los EMAT generaría una gran cantidad de datos sumamente valiosos para análisis. Se utilizarían tecnologías de análisis y machine learning para arrojar datos estadísticos y predicciones. Principalmente patrocinadores y posiblemente otros usuarios tendrían acceso a dicha información.

A continuación se puede ver la relación entre los actores y la aplicación.

![](http://drive.google.com/uc?export=view&id=1OGCVKpDbe3TGM4obnyhT7oriA-S9f_-8)

# Actores

**Medico/Clínica**

* Canalizaría por medio de la plataforma a los pacientes que requieran el servicio del EMAT. 
* Pagaría por el uso del equipo. 

**Institución medica/Dueño**

* Responsable del EMAT
* Operación y mantenimiento del equipo. 
* Atendería a los beneficiarios en la ubicación del equipo. 
* En plataforma registrar cada vez que el equipo sea utilizado, Estudio que fue realizado y Medico que referencio al paciente. Deberá de registrar los resultados de cada estudio realizado para consulta de información de las áreas interesadas autorizadas.

**Socio**
* Recibe ganancias de los EMAT en los que contribuyó para su compra.

**Patrocinador**
* Aporta donaciones considerablemente altas para la compra de un EMAT con el fin de hacer una contribución al area de Salud.
* No recibe ganancias, pero tiene acceso a la información generada por el EMAT y procesada por la plataforma.

# Diagrama de dominio

A continuación se muestra un diagrama de dominio que muestra la relación entre las entidades de interés.

![Domain Diagram](http://drive.google.com/uc?export=view&id=1oVTRkT78ImGv3qub-jaTAtXTI4KZWe4P)

# Modulos de la aplicación

**Catálogo de equipo requerido**

Se muestran los equipos requeridos y permitiría que inversionistas aporten una cantidad de dinero para así convertirse en socios.

**Catálogo de Equipo disponible**

Se muestran los equipos disponibles existentes para la realización de estudios especializados los cuales estarán divididos por categorías (Cardiología, oncología, Hematología, etc.) se mostrará la ubicación en la que cada equipo se encuentra instalado.

**Módulo de Analytics**

Los patrocinadores tendrán de manera independiente acceso a la información relacionada con el equipo en el que invirtieron, se podrá monitorear la frecuencia de uso y médicos que lo han utilizado, fechas de mantenimiento, etc, además de los datos arrojados por el equipo.

**Módulo de Pagos**

Permitiría 3 operaciones de ingresos. 

* Deposito por socios para la compra de un EMAT.
* Donación de un patrocinador par la compra de un EMAT.
* Pago por estudio realizado del EMAT

Permitiría 2 operaciones de egresos. 

* Deposito hacia los socios por estudio realizado del EMAT
* Deposito al dueño del EMAT para gastos operativos y de mantenimiento.

Este módulo tendrá los precios establecidos para los servicios de cada equipo para evitar discrepancias. La institución al momento de registrar la visita del paciente debe de registrar el pago correspondiente, con un folio determinado para su rastreo dentro de sistema. Una vez registrado el folio y cantidad en el sistema, la Plataforma habrá de dividir en los porcentajes previamente acordados entre las partes involucradas. Una vez determinado el monto correspondiente a cada parte, la plataforma realizara el depósito en las cuentas registradas poniendo como referencia el número de folio que inicialmente registro la institución al proporcionar el servicio. 

