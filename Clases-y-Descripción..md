Clase Doctor:

Propósito: Representa a un doctor en el sistema de citas médicas.
Variables:
name (tipo String): Almacena el nombre del doctor.
Métodos:
getName(): Retorna el nombre del doctor.
Clase Patient:

Propósito: Representa a un paciente en el sistema de citas médicas.
Variables:
name (tipo String): Almacena el nombre del paciente.
Métodos:
getName(): Retorna el nombre del paciente.
Clase Appointment:

Propósito: Representa una cita médica en el sistema.
Variables:
date (tipo String): Almacena la fecha de la cita.
time (tipo String): Almacena la hora de la cita.
doctor (tipo Doctor): Almacena el doctor asociado a la cita.
patient (tipo Patient): Almacena el paciente asociado a la cita.
Métodos:
getDate(): Retorna la fecha de la cita.
getTime(): Retorna la hora de la cita.
getDoctor(): Retorna el doctor asociado a la cita.
getPatient(): Retorna el paciente asociado a la cita.
Clase Admin:

Propósito: Representa un administrador en el sistema de citas médicas.
Variables:
username (tipo String): Almacena el nombre de usuario del administrador.
password (tipo String): Almacena la contraseña del administrador.
Métodos:
authenticate(String enteredUsername, String enteredPassword): Verifica si el nombre de usuario y la contraseña ingresados coinciden con los del administrador.
Clase MedicalAppointmentSystem:

Propósito: Es la clase principal que contiene el método main para ejecutar el sistema de citas médicas.
Variables:
doctors (tipo List<Doctor>): Almacena la lista de doctores registrados en el sistema.
patients (tipo List<Patient>): Almacena la lista de pacientes registrados en el sistema.
appointments (tipo List<Appointment>): Almacena la lista de citas registradas en el sistema.
admins (tipo Map<String, String>): Almacena los administradores del sistema junto con sus contraseñas.
Métodos:
main(String[] args): Es el punto de entrada del programa. Permite iniciar sesión como administrador y realiza diversas acciones, como dar de alta un doctor, dar de alta un paciente, crear una cita y salir del sistema.
authenticateAdmin(String username, String password): Verifica si el nombre de usuario y la contraseña ingresados corresponden a un administrador válido.

Estas clases forman parte de un sistema básico de citas médicas donde se pueden agregar doctores, pacientes y crear citas entre ellos.