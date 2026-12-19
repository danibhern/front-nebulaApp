# Nebula App · Frontend (Android)

![Kotlin](https://img.shields.io/badge/Kotlin-1.9-7F52FF?style=flat&logo=kotlin&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack_Compose-Material3-4285F4?style=flat&logo=jetpackcompose&logoColor=white)
![Hilt](https://img.shields.io/badge/Dagger_Hilt-2.48-E02725?style=flat&logo=dagger&logoColor=white)
![Room](https://img.shields.io/badge/Room-2.6-1F8BCC?style=flat&logo=sqlite&logoColor=white)
![Retrofit](https://img.shields.io/badge/Retrofit-2.9-4A154B?style=flat&logo=retrofit&logoColor=white)

App móvil **Nebula** para Android: cafetería con catálogo de productos, carrito
de compras, registro de usuarios, reservas y contacto. Construida con
**Kotlin + Jetpack Compose**, arquitectura por capas (repositorios + Room
local), inyección de dependencias con **Hilt** y consumo de API REST con
**Retrofit**.

> 📱 **Parte del ecosistema Nebula.** Este repositorio es el cliente Android;
> el backend que la alimenta está en
> [back-nebulaApp](https://github.com/danibhern/back-nebulaApp).

---

## 🏗️ Arquitectura del ecosistema Nebula

```
┌───────────────────────────┐        ┌───────────────────────────┐
│  FRONTEND (este repo)     │  HTTP  │  BACKEND                  │
│  Android · Kotlin         │ ─────▶ │  Spring Boot 4 (Java 21)  │
│  Compose + Hilt + Retrofit│        │  JWT + H2 + JPA           │
│  Room (cache local)       │        │  Puerto 9090              │
└───────────────────────────┘        └───────────────────────────┘
```

- **El frontend** consume la API REST del backend (`ApiService` con Retrofit)
  y mantiene un caché local con **Room** (usuarios, productos, carrito).
- **El backend** ([back-nebulaApp](https://github.com/danibhern/back-nebulaApp))
  expone endpoints de autenticación (JWT), productos, carrito, reservas y
  contacto, con base de datos **H2** en memoria.

---

## 📁 Estructura

```
front-nebulaApp/
├── app/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/example/appnebula/
│   │   │   │   ├── MainActivity.kt        # Punto de entrada
│   │   │   │   ├── data/
│   │   │   │   │   ├── AuthRepository.kt  # Lógica de autenticación
│   │   │   │   │   ├── SessionManager.kt  # Sesión de usuario
│   │   │   │   │   ├── local/             # Room: AppDatabase, UserDao, User
│   │   │   │   │   └── repository/        # Cart, Contact, Product, Reserva, User
│   │   │   │   ├── model/                 # CartItem, Product, Post, auth, contacto, reserva
│   │   │   │   ├── network/               # ApiClient, ApiService (Retrofit)
│   │   │   │   └── ui/
│   │   │   │       ├── cart/              # Pantalla de carrito
│   │   │   │       ├── catalog/           # Catálogo de productos
│   │   │   │       ├── contact/           # Formulario de contacto
│   │   │   │       ├── home/              # Inicio + Splash
│   │   │   │       ├── login/             # Inicio de sesión
│   │   │   │       ├── payment/           # Pantalla de pago
│   │   │   │       ├── registro/          # Registro + cámara
│   │   │   │       ├── reserva/           # Reservas
│   │   │   │       ├── navigation/        # Navegación Compose
│   │   │   │       └── theme/             # Tema Material3
│   │   │   └── AndroidManifest.xml
│   │   ├── androidTest/                   # Tests instrumentados (Espresso)
│   │   └── test/                          # Tests unitarios (JUnit + MockK)
│   ├── build.gradle.kts                   # Configuración del módulo
│   └── proguard-rules.pro
├── build.gradle.kts
├── settings.gradle.kts
└── gradle/
```

---

## 🛠️ Stack tecnológico

| Capa | Tecnología |
|---|---|
| Lenguaje | Kotlin (JVM 17) |
| UI | Jetpack Compose · Material3 · Navigation Compose |
| DI | Dagger Hilt 2.48 |
| Persistencia local | Room 2.6 (cache de usuarios/productos) |
| Red | Retrofit 2.9 · OkHttp · Gson |
| Maps | Google Maps Compose |
| Tests | JUnit4 · MockK · Espresso · Compose UI Test |

---

## 🚀 Instalación y ejecución

### Requisitos

- Android Studio (Koala o superior)
- JDK 17+
- Dispositivo o emulador Android (minSdk 26)

### Pasos

```bash
# 1. Clonar
git clone https://github.com/danibhern/front-nebulaApp.git
cd front-nebulaApp

# 2. Abrir en Android Studio
#    File → Open → selecciona la carpeta del proyecto

# 3. Sincronizar Gradle y ejecutar
./gradlew :app:installDebug
```

O desde Android Studio: `Run → Run 'app'`.

### Configuración de API

La URL del backend se configura en `network/ApiClient.kt`. Asegúrate de que
apunte al backend de [back-nebulaApp](https://github.com/danibhern/back-nebulaApp)
(por defecto `http://10.0.2.2:9090` desde el emulador).

---

## 🧪 Pruebas

```bash
# Tests unitarios (JUnit + MockK)
./gradlew test

# Tests instrumentados (Espresso + Compose UI)
./gradlew connectedAndroidTest
```

---

## 🔐 Seguridad

- Sesión de usuario manejada con `SessionManager` y tokens JWT emitidos por el
  backend.
- Credenciales y claves **no** se suben al repositorio.

---

## 📄 Licencia

MIT — ver archivo [LICENSE](LICENSE) si se agrega.