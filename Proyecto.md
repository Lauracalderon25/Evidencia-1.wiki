## Proyecto
### • Diagrama de flujo.
![DiagramaFlujo](https://github.com/Lauracalderon25/Evidencia-1/blob/DEVELOP/Imagenes/DiagramaFlujo.png)
### • Diagrama de clases.
![DiagramaCLases](https://github.com/Lauracalderon25/Evidencia-1/blob/DEVELOP/Imagenes/DiagramaClases.png)

### • Login: el propósito principal de esta clase es poder ingresar con un usuario y contraseña para poder autentificar al usuario y conceder permisos dependiendo de si es un administrador o no.
#### oUsuario: esta variable fue considerada para especificar que tipo de usuario y permisos se otorgan. 
#### o  Contraseña: forma de autentificación que utiliza información secreta para contorlar el acceso hacia algun recurso.
#####    Metodos: login, valida si el usuario y contraseña son validos y manda llamar al menu proncipal y si el usuario o contraseña no son correctos manda un mensaje. 
### • Doctor: el proposito de esta clase es principalmente almacenar el nombre y especialidad del mismo.
#### o  Nombre: guarda el nombre del doctor.
#### o  Telefono: guarda el número telefonico del doctor.
#### o  Correo: guarda el correo correspondiente al doctor.
#### o  Especialidad: guarda la especialidad de acuerdo al doctor.
#### o  Cedula: se guarda la cedula del doctor.
#####    Metodos: get y set
### • Cita: la clase es utilizada para guardar la información solicitada al paciente para su consulta.
#### o  Nombre: se guarda el nombre del paciente.
#### o  Fecha: fecha en la que será la cita.
#### o  Hora: guarda la hora en la que será la cita.
#### o  Motivo: motive por el cual se esta consultando.
#### o  Doctor: doctor que es asignado dependiendo de la especialidad y disponibilidad.
#####    Metodos: get y set
### • Paciente: la clase es utilizada para guardar la información solicitada al paciente para su consulta.
#### o  Nombre: guarda el nombre de la persona a consultar.
#### o  Telefono: guarda el telefono del paciente.
#### o  Correo: se guarda el correo del paciente.
#### o  Edad: la edad del paciente es guardada.
#### o  Genero: se guarda el genero del paciente.
#####    Metodos: get y set
### • Agenda citas: se creo el menú interactivo para poder acceder a las opciones del mismo.
#### o  En esta sección se mandan llamar a variables de otras clases.
### • Crear citas: en esta clase se ingresa el nombre del paciente con la fecha, hora y el motivo de la consulta junto al nombre del doctor con el que se deasea consultar.
#### o  Nombre: se guarda el nombre del paciente.
#### o	Fecha: fecha en la que será la cita.
#### o	Hora: guarda la hora en la que será la cita.
#### o	Motivo: motive por el cual se esta consultando.
#### o	Doctor: doctor que es asignado dependiendo de la especialidad y disponibilidad.
#####    Metodos: ListaCitas: Creamos la cita y la acomodamos en el archivo CSV
#####    ExportarCSV: validamos el CSV y se encarga de verificar que no haya citas iguales
#####    ImportarCSV: muestra las listas de citas.
### • Crear Doctor: en la clase se ingresa la información correspondiente al doctor para poder darlo de alta y asi guardar la información.
#### o  Nombre: guarda el nombre del doctor.
#### o	Telefono: guarda el número telefonico del doctor.
#### o	Correo: guarda el correo correspondiente al doctor.
#### o	Especialidad: guarda la especialidad de acuerdo al doctor.
#### o	Cedula: se guarda la cedula del doctor.
##### 	  Metodos: ListaDoctores: Se crea la información del doctor y se acomoda en CSV
#####    ExportarCSV: validamos el CSV y se encarga de verificar de tener un mismo doctor varias veces.
#####    ImportarCSV: muestra las listas de doctores.
### • Crear paciente: la información esencial del paciente es guardada para almacenarla en la base de datos.
#### o	Nombre: guarda el nombre de la persona a consultar.
#### o	Telefono: guarda el telefono del paciente.
#### o	Correo: se guarda el correo del paciente.
#### o	Edad: la edad del paciente es guardada.
#### o	Genero: se guarda el genero del paciente.
#####    Metodos: ListaPacientes: Se crea al paciente y se acomoda en un CSV
#####    ExportarCSV: validamos el CSV y se encarga de verificar de tener un mismo paciente repetido.
#####    ImportarCSV: muestra las listas de pacientes.
### • Main: en esta clase todos los metodos son llamados y se generan conforme el usuario lo vaya solicitando.
