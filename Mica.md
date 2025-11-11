# Clínica Veterinaria "Cuidamos tu Mascota"  
Trabajo Práctico – Programación 2

Este proyecto implementa la gestión de mascotas internadas en una clínica veterinaria, aplicando principios de diseño orientado a objetos y **patrones de diseño** para lograr una solución extensible, mantenible y con bajo acoplamiento.

---

## 🐾 Objetivo del Sistema

Gestionar mascotas (Perros, Gatos y Conejos) que ingresan a internación, permitiendo:

- Registrar su **ficha médica** y **historial clínico**
- Controlar su **estado emocional / físico** según acciones del doctor
- Enviar **notificaciones en tiempo real** a dueños y doctores
- Aplicar **criterios de atención configurables**
- Facturar **tratamientos individuales o paquetes**
- Asignar **collares antipulgas** según disponibilidad del día

---

## 🧠 Modelado y Patrones Utilizados

| Patrón | Aplicación | Propósito |
|-------|------------|-----------|
| **State** | `EstadoMascota` → `Feliz`, `Enfermo`, `Hambriento`, `Sediento` | Modela el comportamiento variable de la mascota según su estado y define reglas de transición claras. |
| **Observer** | `Mascota` → `SuscriptorCorreo` | Permite notificar automáticamente a dueños y doctores sin acoplarlos a la lógica interna. |
| **Strategy** | `CriterioAtencion` → `Conservador` / `Agresivo` | Permite intercambiar dinámicamente la forma de atender mascotas sin modificar código. |
| **Singleton** | `CriterioConservador`, `CriterioAgresivo`, `CriterioRegistry` | Asegura instancias únicas y compartidas entre todos los doctores. |
| **Composite** | `Tratamiento` / `Procedimiento` / `PaqueteTratamientos` | Permite tratar procedimientos individuales y paquetes de la misma forma (ideal para facturación). |
| **Abstract Factory** | `CollarFactory` → `Antipulg`, `PulgByeBye`, `YaNoMepica` | Permite seleccionar la marca de collar del día sin modificar el código que lo utiliza. |
| **Herencia + Polimorfismo** | `Mascota` → `Perro`, `Gato`, `Conejo` | Evita duplicación y permite extender nuevas especies fácilmente. |

---

## 🏛️ Estructura de Clases (Listado)

**Dominio**
- `Veterinaria`
- `Persona` (abstracta)
- `Dueno`
- `Doctor`
- `TipoAnimal` (enum)

**Mascotas**
- `Mascota` (abstracta)
- `Perro`
- `Gato`
- `Conejo`

**Estados (State)**
- `EstadoMascota` (interface)
- `Feliz`
- `Hambriento`
- `Sediento`
- `Enfermo`

**Notificaciones (Observer)**
- `Observer` (interface)
- `SuscriptorCorreo`
- `Notificador` (interface)
- `EmailNotificador`
- `EventoMascota` (enum)

**Criterios de Atención (Strategy + Singleton)**
- `CriterioAtencion`
- `CriterioConservador`
- `CriterioAgresivo`
- `CriterioRegistry`
- `Sintomas`

**Tratamientos & Facturación (Composite)**
- `Tratamiento`
- `Procedimiento`
- `PaqueteTratamientos`
- `Factura`
- `ItemFactura`
- `ServicioFacturacion`

**Ficha Médica**
- `FichaMedica`
- `RegistroAtencion`
- `Examen`

**Collares (Abstract Factory)**
- `Collar`
- `Antipulg`
- `PulgByeBye`
- `YaNoMepica`
- `CollarFactory`
- `AntipulgFactory`
- `PulgByeByeFactory`
- `YaNoMepicaFactory`

---

## ▶️ Ejemplo de Ejecución (Fragmento)

```java
Doctor doc = new Doctor("Ana", "García", "456", "ana@vet.com", "123", TipoAnimal.PERRO, CriterioConservador.getInstance());
Dueno du = new Dueno("Mica", "Cuello", "123", "mica@mail.com", "555");
Mascota perro = new Perro("Firu", 12.0, false, du);

Veterinaria vet = new Veterinaria("Cuidamos tu Mascota", "CABA", new AntipulgFactory(), new EmailNotificador());

vet.ingresarMascota(doc, perro, du);
doc.darDeComer(perro);     // Hambriento → Feliz → Notifica
doc.darMedicina(perro);    // Enfermo → Feliz → Notifica
