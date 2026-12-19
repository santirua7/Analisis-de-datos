Link google sheets: https://docs.google.com/spreadsheets/d/1AACoxdXQ0FaFgPSiB5mSFxGK-Zv_naptzKVpA99_VsE/edit?usp=sharing

link data studio: https://datastudio.google.com/s/laJEXHNJgms

link de google forms: https://forms.gle/gC6iaEkbJ9LB664V8


## Diccionario de Datos — Riwi Asistencia

| Hoja          | Columna           | Tipo de dato          | Descripción                                   | Ejemplo               |
| :---          | :---              | :---                  | :---                                          | :---                  |
| `Coders`      | `CoderID`         | Texto (PK)            | Identificador único del coder                 | `COD-001`             |
| `Coders`      | `Nombre`          | Texto                 | Nombre ficticio del coder                     | `Camila Restrepo`     |
| `Coders`      | `ClanID`          | Texto (FK)            | Referencia al clan asignado                   | `CLN-08`              |
| `Coders`      | `Estado_Coder`    | Texto                 | Estado activo/inactivo del estudiante         | `Activo`              |
| `Clanes`      | `ClanID`          | Texto (PK)            | Identificador único del clan                  | `CLN-08`              |
| `Clanes`      | `Nombre_Clan`     | Texto                 | Nombre del clan o cohorte                     | `Nakamoto`            |
| `Clanes`      | `Jornada`         | Texto                 | Franja horaria de formación                   | `Mañana`              |
| `Sesiones`    | `SesionID`        | Texto (PK)            | Identificador único de la sesión              | `SES-045`             |
| `Sesiones`    | `Fecha`           | Fecha (`YYYY-MM-DD`)  | Fecha de la clase o sesión                    | `2026-11-18`          |
| `Sesiones`    | `Tema`            | Texto                 | Contenido principal abordado                  | `Modelado en Sheets`  |
| `Asistencias` | `RegistroID`      | Texto (PK)            | Identificador único del registro              | `REG-0001`            |
| `Asistencias` | `Marca_temporal`  | Fecha/Hora            | Captura automática de Google Forms            | `2026-11-18 08:02:11` |
| `Asistencias` | `CoderID`         | Texto (FK / Lista)    | Coder seleccionado en lista desplegable       | `COD-001`             |
| `Asistencias` | `SesionID`        | Texto (FK / Lista)    | Sesión asociada al registro                   | `SES-045`             |
| `Asistencias` | `Estado`          | Texto (Lista)         | Estado de asistencia simulado/enviado         | `Presente`            |
| `Asistencias` | `Justificacion`   | Texto                 | Motivo obligatorio si `Estado = Ausente`      | `Cita médica`         |
| `Asistencias` | `Clan`            | Texto (Calculada)     | Clan obtenido vía `BUSCARX` desde `Coders`    | `Nakamoto`            |
| `Catalogos`   | `Estados`         | Texto                 | Lista base de estados válidos                 | `Ausente`             |
| `Catalogos`   | `Roles`           | Texto                 | Catálogo auxiliar de roles/perfiles           | `Coder`               |