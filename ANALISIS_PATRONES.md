# Análisis de Patrones de Diseño - Clínica Veterinaria

## Introducción

Este documento presenta un análisis detallado de los problemas identificados en el enunciado del trabajo práctico y los patrones de diseño que se proponen para resolverlos de manera elegante y mantenible.

---

## Problemas Identificados y Soluciones

### 1. Comportamiento de las Mascotas según Estado

#### Problema
El enunciado establece que las mascotas tienen diferentes estados (Feliz, Enfermo, Hambriento, Sediento) y que su comportamiento cambia según el estado actual y la acción que realiza el doctor:

- Si está hambrienta y le doy de comer → se pone feliz
- Si está sediento y le doy de tomar → se pone feliz
- Si está enfermo y le doy medicina → se pone feliz
- Si está feliz y le doy de comer → se pone enfermo
- Si la acción no corresponde al estado → el estado no cambia

Este comportamiento presenta varios desafíos:
- **Múltiples condicionales**: Sin un patrón adecuado, se generaría código con muchos `if-else` anidados
- **Transiciones de estado complejas**: Las reglas de cambio de estado están acopladas al estado actual
- **Mantenibilidad**: Agregar nuevos estados o modificar comportamientos sería costoso
- **Violación del principio Open/Closed**: Cualquier cambio requeriría modificar código existente

#### Solución: State Pattern

**¿Por qué State Pattern?**
- Encapsula el comportamiento específico de cada estado en clases separadas
- Cada estado conoce sus propias transiciones válidas
- Elimina la necesidad de condicionales complejos
- Facilita agregar nuevos estados sin modificar código existente
- Hace explícitas las transiciones de estado permitidas

**Cómo resuelve el problema:**
1. Cada estado (Feliz, Enfermo, Hambriento, Sediento) se implementa como una clase que implementa una interfaz `EstadoMascota`
2. Cada clase de estado define cómo responde a las acciones (comer, beber, medicina)
3. La clase `Mascota` mantiene una referencia al estado actual
4. Cuando se ejecuta una acción, se delega al estado actual, que decide la transición
5. Las transiciones se realizan cambiando la referencia al estado en la mascota

**Beneficios:**
- Código más limpio y mantenible
- Fácil extensión con nuevos estados
- Lógica de transiciones centralizada en cada estado
- Cumple con el principio de responsabilidad única

**Clases necesarias:**
- `EstadoMascota` (interfaz): Define los métodos que deben implementar todos los estados
- `EstadoFeliz` (clase concreta): Implementa el comportamiento cuando la mascota está feliz
- `EstadoEnfermo` (clase concreta): Implementa el comportamiento cuando la mascota está enferma
- `EstadoHambriento` (clase concreta): Implementa el comportamiento cuando la mascota está hambrienta
- `EstadoSediento` (clase concreta): Implementa el comportamiento cuando la mascota está sedienta
- `Mascota` (clase): Mantiene referencia al estado actual y delega acciones al estado
  - Atributos: `estadoActual: EstadoMascota`
  - Métodos: `darDeComer()`, `darDeTomar()`, `darMedicina()`, `cambiarEstado(EstadoMascota)`

**Nota:** La clase `Mascota` también participa en el Observer Pattern (ver sección siguiente).

---

### 2. Sistema de Notificaciones en Tiempo Real

#### Problema
El sistema debe notificar a múltiples observadores cuando cambia el estado de una mascota:

- Los dueños deben recibir notificaciones sobre el estado de sus mascotas
- Los doctores que hacen seguimiento también deben recibir notificaciones
- Las notificaciones deben ser en tiempo real (por ejemplo, cuando una mascota enferma se recupera)
- El sistema debe permitir agregar/quitar observadores dinámicamente

Desafíos:
- **Acoplamiento**: Si la mascota conoce directamente a todos sus observadores, se crea un acoplamiento fuerte
- **Extensibilidad**: Agregar nuevos tipos de observadores requeriría modificar la clase Mascota
- **Múltiples observadores**: Una mascota puede tener múltiples dueños y múltiples doctores siguiéndola
- **Notificaciones selectivas**: No todos los observadores necesitan todas las notificaciones

#### Solución: Observer Pattern

**¿Por qué Observer Pattern?**
- Desacopla el sujeto (Mascota) de sus observadores (Dueños, Doctores)
- Permite agregar/quitar observadores sin modificar el sujeto
- Define una comunicación uno-a-muchos entre objetos
- Facilita la extensión con nuevos tipos de observadores

**Cómo resuelve el problema:**
1. `Mascota` actúa como `Subject` (Observable)
2. `Dueño` y `Doctor` implementan la interfaz `Observer`
3. Cuando el estado de la mascota cambia, notifica a todos sus observadores registrados
4. Cada observador decide cómo procesar la notificación (enviar email, mostrar alerta, etc.)
5. Los observadores se registran/dan de baja dinámicamente

**Beneficios:**
- Bajo acoplamiento entre mascota y observadores
- Fácil agregar nuevos tipos de observadores
- Notificaciones automáticas sin intervención manual
- Cumple con el principio de inversión de dependencias

**Clases necesarias:**
- `Subject` o `Observable` (interfaz): Define métodos para registrar, quitar y notificar observadores
  - Métodos: `registrarObserver(Observer)`, `quitarObserver(Observer)`, `notificarObservers()`
- `Observer` (interfaz): Define el método que se ejecuta cuando hay una notificación
  - Métodos: `actualizar(Mascota, String)` o similar
- `Mascota` (clase): Implementa `Subject`, mantiene lista de observadores y los notifica cuando cambia su estado
  - Atributos: `observers: List<Observer>`
  - Métodos: `registrarObserver(Observer)`, `quitarObserver(Observer)`, `notificarObservers()`
- `Dueño` (clase): Implementa `Observer`, recibe notificaciones sobre sus mascotas
  - Atributos: `nombre: String`, `apellido: String`, `dni: String`, `email: String`, `celular: String`
  - Métodos: `actualizar(Mascota, String)` (envía email con la notificación)
- `Doctor` (clase): Implementa `Observer`, puede hacer seguimiento de mascotas y recibir notificaciones
  - Atributos: `nombre: String`, `apellido: String`, `dni: String`, `email: String`, `celular: String`, `especialidad: String`
  - Métodos: `actualizar(Mascota, String)` (envía email con la notificación)
  - **Nota:** `Doctor` también usa Strategy Pattern para los criterios de atención

**Nota:** La clase `Mascota` participa tanto en State Pattern como en Observer Pattern. La clase `Doctor` también participa en Strategy Pattern.

---

### 3. Criterios de Atención Variables

#### Problema
El enunciado establece que:
- Los doctores tienen distintos criterios para atender mascotas según los síntomas
- El sistema debe permitir que el doctor cambie el criterio de atención "a demanda"
- Los criterios deben ser **únicos y compartidos por todos los doctores** de la veterinaria

Desafíos:
- **Estrategias intercambiables**: Necesidad de cambiar el algoritmo de atención en tiempo de ejecución
- **Compartición global**: Todos los doctores deben usar el mismo criterio activo
- **Consistencia**: Si un doctor cambia el criterio, todos deben ver el cambio
- **Extensibilidad**: Debe ser fácil agregar nuevos criterios de atención

#### Solución: Strategy Pattern + Singleton Pattern

**¿Por qué Strategy Pattern?**
- Define una familia de algoritmos (criterios de atención) encapsulados
- Permite intercambiar algoritmos en tiempo de ejecución
- Hace los algoritmos intercambiables de forma independiente de los clientes que los usan
- Facilita agregar nuevos criterios sin modificar código existente

**¿Por qué Singleton Pattern?**
- Garantiza que existe una única instancia del gestor de criterios
- Asegura que todos los doctores compartan el mismo criterio activo
- Cuando un doctor cambia el criterio, todos los demás doctores ven el cambio inmediatamente
- Centraliza la gestión de los criterios disponibles

**Cómo resuelve el problema:**
1. Se define una interfaz `CriterioAtencion` (Strategy)
2. Cada criterio concreto (por síntomas, por urgencia, por tipo de animal, etc.) implementa esta interfaz
3. Se crea un `GestorCriteriosAtencion` como Singleton que:
   - Mantiene el conjunto de criterios disponibles
   - Mantiene el criterio activo actual
   - Permite cambiar el criterio activo
4. Los doctores consultan el Singleton para obtener el criterio activo
5. Al atender una mascota, el doctor usa el criterio obtenido del Singleton

**Beneficios:**
- Criterios intercambiables sin modificar código de doctores
- Garantía de consistencia global (todos usan el mismo criterio)
- Fácil extensión con nuevos criterios
- Separación de responsabilidades: Strategy define algoritmos, Singleton garantiza unicidad

**Clases necesarias:**

**Strategy Pattern:**
- `CriterioAtencion` (interfaz): Define el método para atender una mascota
  - Métodos: `atender(Mascota, List<Sintoma>): Tratamiento` o similar
- `CriterioPorSintomas` (clase concreta): Implementa atención basada en síntomas
- `CriterioPorUrgencia` (clase concreta): Implementa atención basada en urgencia
- `CriterioPorTipoAnimal` (clase concreta): Implementa atención basada en tipo de animal
- (Otras estrategias concretas según se requieran)

**Singleton Pattern:**
- `GestorCriteriosAtencion` (clase Singleton): Gestiona los criterios disponibles y el criterio activo
  - Atributos estáticos: `instancia: GestorCriteriosAtencion` (única instancia)
  - Atributos: `criteriosDisponibles: Map<String, CriterioAtencion>`, `criterioActivo: CriterioAtencion`
  - Métodos estáticos: `getInstance(): GestorCriteriosAtencion`
  - Métodos: `obtenerCriterioActivo(): CriterioAtencion`, `cambiarCriterioActivo(String)`, `agregarCriterio(String, CriterioAtencion)`

**Clases que usan el patrón:**
- `Doctor` (clase): Consulta el Singleton para obtener el criterio activo y lo usa al atender
  - Métodos: `atenderMascota(Mascota)` (usa `GestorCriteriosAtencion.getInstance().obtenerCriterioActivo()`)

**Nota:** La clase `Doctor` participa en Observer Pattern (como Observer) y usa Strategy Pattern (usa los criterios). `GestorCriteriosAtencion` participa en Singleton Pattern y gestiona Strategies.

---

### 4. Facturación: Tratamientos Individuales y Paquetes

#### Problema
El sistema debe facturar:
- Tratamientos individuales (por ejemplo, "Vacunar")
- Paquetes de tratamientos (por ejemplo, "Tiene un año" que incluye vacunar, masajes, etc.)
- Ambos deben poder calcularse de la misma manera para la facturación
- Los paquetes pueden contener otros paquetes (composición recursiva)

Desafíos:
- **Estructura jerárquica**: Tratamientos simples y compuestos deben tratarse uniformemente
- **Recursión**: Los paquetes pueden contener otros paquetes
- **Operaciones uniformes**: Calcular costo, mostrar descripción, etc. debe funcionar igual para ambos
- **Extensibilidad**: Debe ser fácil agregar nuevos tipos de tratamientos o paquetes

#### Solución: Composite Pattern

**¿Por qué Composite Pattern?**
- Permite componer objetos en estructuras de árbol para representar jerarquías parte-todo
- Permite tratar objetos individuales y composiciones de manera uniforme
- Facilita operaciones recursivas sobre la estructura
- Simplifica el código cliente que no necesita distinguir entre hojas y composiciones

**Cómo resuelve el problema:**
1. Se define una clase abstracta `Tratamiento` (Component)
2. `TratamientoIndividual` (Leaf) representa tratamientos simples como "Vacunar"
3. `PaqueteTratamiento` (Composite) representa paquetes que contienen otros tratamientos
4. Ambos implementan métodos comunes como `calcularCosto()`, `obtenerDescripcion()`, etc.
5. `PaqueteTratamiento` delega estas operaciones a sus hijos y las combina
6. La facturación puede tratar cualquier `Tratamiento` de manera uniforme

**Beneficios:**
- Código cliente simplificado (no distingue entre individual y paquete)
- Fácil agregar nuevos tipos de tratamientos
- Soporte natural para composición recursiva
- Operaciones uniformes sobre toda la estructura

**Clases necesarias:**
- `Tratamiento` (clase abstracta o interfaz - Component): Define la interfaz común para tratamientos individuales y paquetes
  - Métodos: `calcularCosto(): double`, `obtenerDescripcion(): String`, `obtenerDuracion(): int` (ejemplos)
- `TratamientoIndividual` (clase concreta - Leaf): Representa un tratamiento simple
  - Atributos: `nombre: String`, `costo: double`, `duracion: int`, `descripcion: String`
  - Métodos: Implementa todos los métodos de `Tratamiento`
- `PaqueteTratamiento` (clase concreta - Composite): Representa un paquete que contiene otros tratamientos
  - Atributos: `nombre: String`, `tratamientos: List<Tratamiento>`
  - Métodos: `calcularCosto()` (suma costos de hijos), `obtenerDescripcion()` (combina descripciones), `agregarTratamiento(Tratamiento)`, `quitarTratamiento(Tratamiento)`
- `Factura` (clase): Utiliza `Tratamiento` de manera uniforme sin distinguir entre individual y paquete
  - Atributos: `tratamientos: List<Tratamiento>`, `fecha: Date`, `mascota: Mascota`
  - Métodos: `calcularTotal(): double` (itera sobre tratamientos y suma costos)

---

### 5. Creación de Fichas Médicas

#### Problema
- Al ingresar una mascota, se debe verificar si tiene ficha médica
- Si no tiene, se debe crear una nueva y asignarla
- La ficha incluye el historial clínico completo
- El dueño puede solicitar el historial en cualquier momento

Desafíos:
- **Lógica de creación compleja**: Verificar existencia, crear si no existe, asignar
- **Encapsulación**: La lógica de creación no debería estar en el cliente
- **Consistencia**: Asegurar que todas las fichas se crean de la misma manera
- **Extensibilidad**: Si cambian los requisitos de creación, debe ser fácil modificar

#### Solución: Factory Method Pattern o Simple Factory

**¿Por qué Factory Pattern?**
- Encapsula la lógica de creación de objetos
- Centraliza la verificación y creación de fichas médicas
- Oculta los detalles de construcción al cliente
- Facilita modificar la lógica de creación sin afectar el cliente

**Cómo resuelve el problema:**
1. Se crea una clase `FichaMedicaFactory` que encapsula la lógica de creación
2. El método `obtenerFichaMedica(mascota)` verifica si existe, y si no, crea una nueva
3. El cliente (sistema de ingreso) solo llama al factory sin conocer los detalles
4. El factory garantiza que todas las fichas se crean de manera consistente

**Beneficios:**
- Separación de responsabilidades
- Código cliente más limpio
- Fácil modificar la lógica de creación
- Reutilización de la lógica de creación

**Clases necesarias:**
- `FichaMedica` (clase): Representa la ficha médica de una mascota
  - Atributos: `mascota: Mascota`, `historialClinico: List<RegistroClinico>`, `fechaCreacion: Date`
  - Métodos: `agregarRegistro(RegistroClinico)`, `obtenerHistorial(): List<RegistroClinico>`
- `RegistroClinico` (clase): Representa un registro en el historial (visita, tratamiento, etc.)
  - Atributos: `fecha: Date`, `tipo: String`, `descripcion: String`, `doctor: Doctor`
- `FichaMedicaFactory` (clase - Factory): Encapsula la lógica de creación/obtención de fichas médicas
  - Atributos: `fichasExistentes: Map<Mascota, FichaMedica>` (opcional, para cache)
  - Métodos: `obtenerFichaMedica(Mascota): FichaMedica` (verifica si existe, si no crea una nueva)
- `SistemaIngreso` o clase similar (cliente): Usa el factory para obtener/crear fichas médicas

---

### 6. Collar Antipulgas: Diferentes Marcas

#### Problema
- Las mascotas reciben collares antipulgas de diferentes marcas ("Antipulg", "PulgByeBye", "YaNo Mepica")
- El doctor debe colocar el collar que la veterinaria esté usando ese día
- El doctor no debe preocuparse por la marca específica del collar

Desafíos:
- **Desacoplamiento**: El doctor no debe conocer las marcas específicas
- **Variabilidad**: Diferentes marcas pueden tener diferentes implementaciones
- **Selección centralizada**: La marca del día debe ser única y compartida
- **Extensibilidad**: Fácil agregar nuevas marcas

#### Solución: Factory Pattern + Singleton Pattern

**¿Por qué Factory Pattern?**
- Encapsula la creación de collares según la marca
- Oculta los detalles de implementación de cada marca al doctor
- Permite agregar nuevas marcas sin modificar el código del doctor

**¿Por qué Singleton Pattern?**
- Para el gestor de la marca del día (opcional pero recomendado)
- Garantiza que todos los doctores usen la misma marca del día
- Centraliza la configuración de la marca activa

**Cómo resuelve el problema:**
1. Se define una interfaz `CollarAntipulgas` con métodos comunes
2. Cada marca implementa esta interfaz (`CollarAntipulg`, `CollarPulgByeBye`, etc.)
3. Se crea un `CollarFactory` que, según la marca del día (obtenida de un Singleton), crea el collar apropiado
4. El doctor solo solicita "un collar" al factory, sin conocer la marca
5. Un `GestorMarcaCollar` (Singleton) mantiene la marca del día

**Beneficios:**
- Doctor desacoplado de las marcas específicas
- Fácil agregar nuevas marcas
- Consistencia en la marca usada (si se usa Singleton)
- Cumple con el principio de inversión de dependencias

**Clases necesarias:**

**Factory Pattern:**
- `CollarAntipulgas` (interfaz): Define métodos comunes para todos los collares
  - Métodos: `colocar(Mascota): void`, `obtenerMarca(): String`, `obtenerDuracion(): int` (ejemplos)
- `CollarAntipulg` (clase concreta): Implementa collar de marca "Antipulg"
- `CollarPulgByeBye` (clase concreta): Implementa collar de marca "PulgByeBye"
- `CollarYaNoMepica` (clase concreta): Implementa collar de marca "YaNo Mepica"
- `CollarFactory` (clase - Factory): Crea collares según la marca del día
  - Métodos: `crearCollar(): CollarAntipulgas` (consulta Singleton para obtener marca del día)

**Singleton Pattern:**
- `GestorMarcaCollar` (clase Singleton): Gestiona la marca de collar del día
  - Atributos estáticos: `instancia: GestorMarcaCollar` (única instancia)
  - Atributos: `marcaDelDia: String`
  - Métodos estáticos: `getInstance(): GestorMarcaCollar`
  - Métodos: `obtenerMarcaDelDia(): String`, `cambiarMarcaDelDia(String)`

**Clases que usan el patrón:**
- `Doctor` (clase): Usa el factory para obtener collares sin conocer la marca
  - Métodos: `colocarCollar(Mascota)` (usa `CollarFactory.crearCollar()`)

**Nota:** `CollarFactory` participa en Factory Pattern y consulta `GestorMarcaCollar` (Singleton). `Doctor` usa ambos patrones indirectamente.

---

### 7. Diferentes Tipos de Mascotas

#### Problema
- El sistema maneja diferentes tipos de mascotas: Perros, Gatos, Conejos
- Todas comparten características comunes (nombre, peso, estado, etc.)
- Pueden tener comportamientos específicos según el tipo

Desafíos:
- **Reutilización de código**: Evitar duplicación entre tipos
- **Extensibilidad**: Fácil agregar nuevos tipos de mascotas
- **Polimorfismo**: Tratar todos los tipos de manera uniforme cuando sea posible

#### Solución: Herencia Simple o Template Method Pattern

**¿Por qué Herencia Simple?**
- Las mascotas comparten muchas características comunes
- Permite definir comportamiento común en la clase base
- Facilita el polimorfismo

**¿Por qué Template Method (opcional)?**
- Si hay algoritmos con pasos comunes pero algunos pasos específicos por tipo
- Define el esqueleto del algoritmo en la clase base
- Permite que las subclases redefinan pasos específicos

**Cómo resuelve el problema:**
1. Se crea una clase abstracta `Mascota` con atributos y métodos comunes
2. `Perro`, `Gato`, `Conejo` extienden `Mascota`
3. Si hay comportamientos específicos, se sobrescriben en las subclases
4. El sistema puede tratar todas las mascotas de manera polimórfica

**Beneficios:**
- Reutilización de código común
- Fácil agregar nuevos tipos
- Polimorfismo natural
- Mantenimiento simplificado

**Clases necesarias:**
- `Mascota` (clase abstracta): Define atributos y métodos comunes para todas las mascotas
  - Atributos: `nombre: String`, `peso: double`, `estadoActual: EstadoMascota`, `tieneVacuna: boolean`, `fichaMedica: FichaMedica`, `collar: CollarAntipulgas`
  - Métodos: `darDeComer()`, `darDeTomar()`, `darMedicina()`, `obtenerTipo(): String` (abstracto o implementado)
- `Perro` (clase concreta): Extiende `Mascota`, representa un perro
  - Métodos: `obtenerTipo(): String` (retorna "Perro")
- `Gato` (clase concreta): Extiende `Mascota`, representa un gato
  - Métodos: `obtenerTipo(): String` (retorna "Gato")
- `Conejo` (clase concreta): Extiende `Mascota`, representa un conejo
  - Métodos: `obtenerTipo(): String` (retorna "Conejo")

**Nota:** La clase `Mascota` es la misma que participa en State Pattern y Observer Pattern. Es la clase central del sistema.

---

## Resumen de Patrones Propuestos

| Patrón | Aplicación | Problema que Resuelve |
|--------|-----------|----------------------|
| **State** | Estados de mascotas (Feliz, Enfermo, Hambriento, Sediento) | Comportamiento variable según estado, transiciones complejas |
| **Observer** | Sistema de notificaciones a dueños y doctores | Notificaciones en tiempo real, múltiples observadores, bajo acoplamiento |
| **Strategy** | Criterios de atención de doctores | Algoritmos intercambiables, criterios configurables |
| **Singleton** | Gestor de criterios de atención, marca de collar del día | Unicidad global, criterios compartidos por todos |
| **Composite** | Facturación de tratamientos individuales y paquetes | Estructura jerárquica, operaciones uniformes |
| **Factory** | Creación de fichas médicas y collares antipulgas | Encapsulación de lógica de creación, desacoplamiento |
| **Herencia/Template Method** | Diferentes tipos de mascotas | Reutilización de código, polimorfismo |

---

## Interacciones entre Patrones

### State + Observer
- Cuando una mascota cambia de estado (State Pattern), notifica a sus observadores (Observer Pattern)
- El cambio de estado dispara las notificaciones automáticamente

### Strategy + Singleton
- El Singleton gestiona las estrategias disponibles y mantiene la estrategia activa
- Strategy define las estrategias; Singleton garantiza unicidad y compartición

### Factory + Singleton
- El Factory puede consultar un Singleton para obtener la configuración del día (marca de collar)
- El Singleton centraliza la configuración; el Factory la usa para crear objetos

### Composite + Factory
- El Factory puede crear tanto tratamientos individuales como paquetes
- Ambos implementan la misma interfaz del Composite Pattern

---

## Clases que Participan en Múltiples Patrones

Una característica importante del diseño propuesto es que varias clases participan simultáneamente en múltiples patrones de diseño. Esto es una práctica común y beneficiosa, ya que permite que las clases cumplan múltiples responsabilidades de manera desacoplada. A continuación se detallan estas clases:

### 1. `Mascota` (clase abstracta)

**Patrones en los que participa:**
- **State Pattern**: Mantiene una referencia al estado actual (`estadoActual: EstadoMascota`) y delega las acciones al estado
- **Observer Pattern**: Actúa como `Subject` (Observable), mantiene lista de observadores y los notifica cuando cambia su estado
- **Herencia/Template Method**: Es la clase base para `Perro`, `Gato`, `Conejo`

**Rol en cada patrón:**
- En State: Es el `Context` que mantiene el estado y delega comportamiento
- En Observer: Es el `Subject` que notifica cambios a sus observadores
- En Herencia: Es la clase base que define comportamiento común

**Beneficios de esta combinación:**
- Cuando cambia el estado (State Pattern), automáticamente notifica a los observadores (Observer Pattern)
- La clase centraliza la lógica de la mascota mientras delega responsabilidades específicas a otros componentes

---

### 2. `Doctor` (clase concreta)

**Patrones en los que participa:**
- **Observer Pattern**: Implementa `Observer`, puede hacer seguimiento de mascotas y recibir notificaciones
- **Strategy Pattern**: Usa los criterios de atención obtenidos del Singleton para atender mascotas
- **Factory Pattern**: Usa `CollarFactory` para obtener collares sin conocer la marca

**Rol en cada patrón:**
- En Observer: Es un `Observer` que recibe notificaciones sobre mascotas que sigue
- En Strategy: Es el `Client` que usa las estrategias (criterios de atención)
- En Factory: Es el `Client` que solicita objetos al factory

**Beneficios de esta combinación:**
- El doctor puede seguir mascotas (Observer) y usar criterios configurables (Strategy) sin conocer detalles de implementación
- Desacoplamiento total: el doctor no conoce marcas de collares, implementaciones de criterios, ni detalles de notificaciones

---

### 3. `GestorCriteriosAtencion` (clase Singleton)

**Patrones en los que participa:**
- **Singleton Pattern**: Es la clase Singleton que garantiza una única instancia
- **Strategy Pattern**: Gestiona las estrategias disponibles y mantiene la estrategia activa

**Rol en cada patrón:**
- En Singleton: Es la clase que implementa el patrón Singleton
- En Strategy: Actúa como un gestor/catalogo de estrategias

**Beneficios de esta combinación:**
- Garantiza que todos los doctores compartan el mismo criterio activo (Singleton)
- Centraliza la gestión de estrategias disponibles (Strategy)
- Permite cambiar el criterio globalmente afectando a todos los doctores

---

### 4. `CollarFactory` (clase Factory)

**Patrones en los que participa:**
- **Factory Pattern**: Crea instancias de collares según la marca del día
- **Singleton Pattern**: Consulta `GestorMarcaCollar` (Singleton) para obtener la marca del día

**Rol en cada patrón:**
- En Factory: Es el `Factory` que crea objetos `CollarAntipulgas`
- En Singleton: Es un `Client` que usa el Singleton para obtener configuración

**Beneficios de esta combinación:**
- El factory obtiene la configuración del día de forma centralizada (Singleton)
- El factory encapsula la creación sin conocer detalles de implementación de marcas

---

### 5. `Dueño` (clase concreta)

**Patrones en los que participa:**
- **Observer Pattern**: Implementa `Observer`, recibe notificaciones sobre sus mascotas

**Nota:** Aunque `Dueño` solo participa en Observer Pattern, es importante mencionarlo porque trabaja en conjunto con `Mascota` (que participa en múltiples patrones).

---

## Resumen de Participación de Clases en Patrones

| Clase | Patrones en los que participa | Rol principal |
|-------|------------------------------|---------------|
| `Mascota` | State, Observer, Herencia | Context (State), Subject (Observer), Clase base (Herencia) |
| `Doctor` | Observer, Strategy, Factory (cliente) | Observer, Client (Strategy), Client (Factory) |
| `GestorCriteriosAtencion` | Singleton, Strategy (gestor) | Singleton, Gestor de estrategias |
| `CollarFactory` | Factory, Singleton (cliente) | Factory, Client (Singleton) |
| `Dueño` | Observer | Observer |
| `EstadoFeliz`, `EstadoEnfermo`, etc. | State | ConcreteState |
| `CriterioPorSintomas`, etc. | Strategy | ConcreteStrategy |
| `TratamientoIndividual`, `PaqueteTratamiento` | Composite | Leaf, Composite |

---

## Consideraciones de Diseño

### Principios SOLID Aplicados

1. **Single Responsibility**: Cada patrón separa responsabilidades específicas
2. **Open/Closed**: Los patrones permiten extender funcionalidad sin modificar código existente
3. **Liskov Substitution**: Las subclases pueden sustituir a sus clases base
4. **Interface Segregation**: Interfaces específicas para cada rol (Observer, Strategy, etc.)
5. **Dependency Inversion**: Dependencias hacia abstracciones, no implementaciones concretas

### Ventajas del Diseño Propuesto

- **Mantenibilidad**: Código organizado y fácil de modificar
- **Extensibilidad**: Fácil agregar nuevos estados, observadores, criterios, etc.
- **Testabilidad**: Cada componente puede probarse de forma aislada
- **Reutilización**: Los patrones facilitan la reutilización de código
- **Claridad**: La estructura del código refleja claramente la estructura del dominio

---

## Conclusión

La aplicación de estos patrones de diseño permite resolver de manera elegante y mantenible todos los problemas identificados en el enunciado. Cada patrón aborda un aspecto específico del sistema, y su combinación resulta en una arquitectura robusta, extensible y fácil de mantener.

