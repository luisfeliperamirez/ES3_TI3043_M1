# Módulo 1: Registro de Animales y Tutores (TI3043 - FB50-C1)

Prototipo funcional completo del **Módulo 1 (Registro de Animales y Tutores)** del Sistema Municipal de Tenencia Responsable de Mascotas de Antofagasta, desarrollado con Node.js, Express y MongoDB, integrado al servicio Núcleo para autenticación, validación de sesiones y consulta de usuarios.

## 1. Entregables, enlaces y commit de referencia

| Elemento | Detalle / Enlace |
|---|---|
| Módulo y sección | Módulo 1 — Registro de Animales y Tutores (TI3043 - FB50-C1) |
| Repositorio GitHub | https://github.com/luisfeliperamirez/ES3_TI3043_M1 |
| Prototipo en línea (URL) | https://es3-ti3043-m1.onrender.com |
| SHA del commit de la demo | f8584498f6fb063527d6cfdfce2de18a8f844884 |
| Video demo (máx. 4 min) | https://drive.google.com/file/d/1Cxko919lneQSrCZKMtXaO7ttt8ITmu9a/view?usp=sharing |
| Diapositivas de presentación | https://canva.link/ycu1pksu7shokuj |

## 2. Stack tecnológico y ejecución local

**Stack tecnológico:** Node.js (v18+), Express, MongoDB / Mongoose, HTML5, CSS3 y JavaScript (Fetch API), integrado con el servicio Núcleo de autenticación y catálogos.

1. Clonar el repositorio y entrar a la carpeta del proyecto:

   ```bash
   git clone https://github.com/luisfeliperamirez/ES3_TI3043_M1.git
   cd ES3_TI3043_M1
   ```

2. Instalar las dependencias del proyecto:

   ```bash
   npm install
   ```

3. Crear un archivo llamado `.env` en la raíz del proyecto. Abrir el archivo `copiar_en_env.txt` adjunto en la entrega, copiar su contenido y pegarlo dentro de `.env`.

4. Iniciar el servidor en modo producción o desarrollo:

   ```bash
   npm start
   # o
   npm run dev
   ```

5. Abrir `http://localhost:3000` en el navegador e iniciar sesión con un usuario de prueba del Núcleo.

## 3. Usuarios de prueba del Núcleo por perfil

| Perfil | RUT de prueba | Uso en el Módulo 1 |
|---|---|---|
| Vecino | `11111111-1` | Registro y consulta de ficha personal de tutor (HU-01), inscripción de mascotas propias (HU-02) y consulta de sus animales (HU-05). |
| Vecino (con prohibición) | `9876543-3` | Validación de bloqueo por prohibición de tenencia (RN-04, respuesta HTTP 409) en registro de tutor y asignación de mascotas. |
| Comunitario | `14444444-2` | Inscripción de animales comunitarios vinculados a un responsable mayor de edad y sector/junta de vecinos (HU-03). |
| Veterinario | `15555555-6` | Asociación de código de microchip único de 15 dígitos (HU-04) y registro de defunción de animales (HU-06). |
| Funcionario | `18888888-7` | Gestión integral de tutores, animales, microchips, defunciones (HU-06), cambio de tutor e inscripción oficial. |

## 4. Historias de usuario implementadas

| ID | Historia de usuario | Responsable (GitHub) | Estado |
|---|---|---|---|
| HU-01 | Como vecino tutor quiero ingresar mis datos personales en la plataforma municipal para poder inscribir a mis mascotas y acceder a los beneficios y operativos municipales. | `luisfeliperamirez` | Funciona |
| HU-02 | Como vecino tutor quiero registrar los datos de mi mascota para obtener un identificador único y vincularla a mi perfil. | `HGabriel-Academic` | Funciona |
| HU-03 | Como responsable de animal comunitario quiero inscribir a un animal del sector para formalizar su cuidado sin requerir contrato de propiedad. | `simon1234567891011121314` | Funciona |
| HU-04 | Como veterinario municipal quiero asociar un código de microchip a un animal para mantener su identificación física actualizada en la plataforma. | `nico-lol` | Funciona |
| HU-05 | Como sistema (módulo) quiero consultar los datos de un animal mediante su identificador para obtener su información estandarizada sin necesidad de acceder a su base de datos directamente. | `luisfeliperamirez` | Funciona |
| HU-06 | Como tutor o funcionario quiero registrar la defunción de un animal para reflejar su estado actual y que el sistema rechace futuros trámites. | `HGabriel-Academic` | Funciona |

## 5. Endpoints principales de la API REST (`/api/registro`)

| Método y ruta | Descripción | Perfiles autorizados |
|---|---|---|
| `GET /api/registro/sesion` | Valida el token Bearer contra el Núcleo y retorna el usuario activo. | Cualquier perfil autenticado |
| `POST /api/registro/tutores` | Registra o actualiza los datos municipales del tutor en Antofagasta (HU-01). | Vecino, funcionario, admin |
| `GET /api/registro/tutores/:rut` | Consulta la ficha del tutor, prohibición de tenencia y sus `animalIds`. | Todos (vecino solo el propio) |
| `POST /api/registro/animales` | Registra mascota con tutor (HU-02) o animal comunitario (HU-03) con ID `A-XXXXXX`. | Vecino, comunitario, funcionario, admin |
| `GET /api/registro/animales` | Lista animales con filtros (`tutorRut`, `responsableRut`, `estado`, `especie`) y paginación. | Todos (vecino/comunitario filtrados) |
| `GET /api/registro/animales/:animalId` | Consulta la ficha estandarizada de un animal por su identificador (HU-05). | Todos (vecino/comunitario solo los suyos) |
| `PATCH /api/registro/animales/:animalId/microchip` | Asocia microchip único de 15 dígitos y transiciona estado a `con_microchip` (HU-04). | Veterinario, funcionario |
| `PATCH /api/registro/animales/:animalId/inscribir` | Cambia el estado del animal de `con_microchip` a `inscrito`. | Funcionario, admin |
| `PATCH /api/registro/animales/:animalId/tutor` | Actualiza el tutor del animal registrando historial de tutores anteriores. | Funcionario, admin |
| `PATCH /api/registro/animales/:animalId/defuncion` | Registra defunción (`estado: fallecido`) sin eliminar el registro (HU-06). | Funcionario, veterinario, admin |
