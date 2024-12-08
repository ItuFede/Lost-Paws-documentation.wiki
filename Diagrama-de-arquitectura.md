# UserPetInfo

![image](https://github.com/user-attachments/assets/0de62872-14ac-485d-9222-23f4a0892566)

## **1. Frontend (Cliente)**
- **Dispositivo móvil**: Representa la interfaz de usuario en un teléfono móvil, donde los usuarios interactúan con la aplicación.
- **Componente `<UserPetInfo />`**: Es un componente que muestra información del animal del usuario.
- **Archivo `services/api.js`**: Contiene la lógica para realizar llamadas a las APIs del backend.
- **Función `getUserPetsInfo()`**: Realiza una petición para obtener la información de las mascotas del usuario desde el backend.

---

## **2. Backend (AWS Cloud)**
- **Amazon Cognito**: Servicio de autenticación y autorización de usuarios, que asegura que solo los usuarios válidos puedan acceder a las funcionalidades de la aplicación.
- **CloudWatch (Logs)**: Herramienta de monitoreo que recopila registros de las funciones Lambda para depuración y auditoría.
- **API Gateway**: Gestiona las solicitudes HTTP y redirige las peticiones a las funciones Lambda correspondientes.
  - **Endpoint `/auth`**: Punto de entrada para manejar la autenticación del usuario.
  - **Endpoint `GET /user/pet`**: Punto de entrada para recuperar información de las mascotas del usuario.
- **Funciones Lambda**:
  - **Autenticación (`/auth`)**: Función que verifica las credenciales de los usuarios utilizando Amazon Cognito.
  - **GET `/user/pet`**: Función que interactúa con la base de datos para recuperar información de las mascotas del usuario.
- **Layers (Capas)**: Componentes reutilizables que contienen lógica compartida, como bibliotecas o utilidades, utilizadas por las funciones Lambda.

---

## **3. Database**
- **Tabla DynamoDB (`pets`)**: Almacena información relacionada con las mascotas.
- **Bucket S3 (`Images`)**: Contiene imágenes relacionadas con las mascotas.

---