#EVIDENCIA 1 COMPUTACIÓN EN JAVA

# Acerca de: 
La evidencia 1 es una aplicación de gestión de citas médicas diseñada para facilitar el proceso de programación y seguimiento de citas entre médicos y pacientes. Con esta aplicación, los administradores pueden ayudarle a los doctores a administrar su información detallada sobre cada cita y tener acceso rápido a los datos de sus pacientes. Los pacientes, por su parte, pueden solicitarle a los administradores citas y mantener su historial de citas anteriores.

La aplicación ofrece una interfaz intuitiva y fácil de usar, lo que permite a los usuarios navegar de manera eficiente y realizar tareas de manera rápida. 

Con un enfoque en la portabilidad y accesibilidad, el programa ha sido desarrollado en Java, lo que le permite funcionar en distintos sistemas operativos. Además, se ha implementado un sistema de almacenamiento basado en archivos de texto plano con formato CSV, lo que facilita la gestión y portabilidad de los datos. 

# Proyecto: 

### Diagramas
Diagrama de flujo: https://lucid.app/lucidchart/1985de0c-39c9-4c1c-966a-ab70f0811419/edit?viewport_loc=-298%2C75%2C2042%2C934%2C0_0&invitationId=inv_92fdebcb-d8c8-46c4-824a-eec83a51f43a

Diagrama UML: https://lucid.app/lucidchart/ff643a40-a9d9-4838-99f5-e7964d9c5c04/edit?viewport_loc=108%2C250%2C1965%2C899%2CkEb5KsyVJenC&invitationId=inv_f4fc24ae-92ab-48df-b5fb-2f42ea17009e

### Descripción y propósito de las clases, métodos y variables

**Admin**
* Propósito: Representa a un administrador del sistema.

* Variables: - id(String): ID del administrador
             - nombre(String): Nombre del administrador
             - contrasena(String): Contraseña del administrador

* Métodos:    - Constructor: Inicializa un objeto 'Admin' con su ID, 
               nombre y contraseña

**Usuarios**
* Propósito: Clase base que representa a un usuario genérico

* Variables: - id(String): ID del usuario
             - nombre(String): Nombre del usuario

* Métodos:    - Constructor: Inicializa un objeto 'Usuarios' con su ID 
               y nombre
             - getId(): Devuelve el ID del usuario
             - getNombre(): Devuelve el nombre del usuario

**Doctor**
* Propósito: Representa a un doctor.

*Herencia: Hereda de la clase 'Usuarios'

* Variables adicionales: - especialidad(String): Especialidad del doctor

* Métodos adicionales:    
              - Constructor: Inicializa un objeto 'Doctor' con su ID, 
               nombre y especialidad
              - getEspecialidad(): Devuelve la especialidad del doctor

**Paciente**
* Propósito: Representa a un paciente.

* Herencia: Hereda de la clase 'Usuario'

* Métodos adicionales:    
              - Constructor: Inicializa un objeto 'Paciente' con su ID 
                y nombre

**Cita**
* Propósito: Representa una cita médica entre un doctor y un paciente

* Variables: - id(String): ID de la cita
             - fecha(String): Fecha de la cita
             - hora(String): Hora de la cita
             - motivo(String): Motivo de la cita
             - doctor(Doctor): Objeto 'Doctor' que representa al doctor 
               asociado a la cita
             - paciente(Paciente): Objeto 'Paciente' que representa al 
               paciente asociado a la cita

* Métodos:    - Constructor: Inicializa un objeto 'Cita' con su ID, 
               fecha, hora, motivo, doctor y paciente
             - getId(): Devuelve el ID de la cita
             - getFecha(): Devuelve la fecha de la cita
             - getHora(): Devuelve la hora de la cita
             - getMotivo(): Devuelve el motivo de la cita
             - getDoctor(): Devuelve el objeto 'Doctor' asociado a la 
               cita
             - getPaciente(): Devuelve el objeto 'Paciente' asociado a la 
               cita

**Sistema**
* Propósito: Gestiona el funcionamiento general del sistema de citas 
             médicas

* Variables: - admins (List<Admin>): Lista de administradores del sistema
             - doctores (List<Doctor>): Lista de doctores registrados en 
               el sistema
             - pacientes(List<Paciente>): Lista de pacientes registrados 
               en el sistema
             - citas(List<Cita>): Lista de citas médicas registradas en 
               el sistema

* Métodos:    - agregarAdmin(): Agrega un nuevo administrador al sistema
             - login(): Realiza el inicio de sesión del administrador
             - agregarDoctor(): Agrega un nuevo doctor al sistema
             - agregarPaciente(): Agrega un nuevo paciente al sistema
             - getDoctor(): Devuelve el objeto 'Doctor' buscado por su ID
             - getPaciente(): Devuelve el objeto 'Paciente' buscado por 
               su ID
             - obtenerCitasDr(): Devuelve una lista de citas asociadas a 
               un doctor

# Guía: 

https://www.canva.com/design/DAFlhMl-iDs/RtT5-hGWttW9OlzR_6dPCA/edit?utm_content=DAFlhMl-iDs&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton
             




