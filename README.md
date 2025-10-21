# Yes No App

Aplicación móvil construida con Flutter que simula una conversación tipo chat. El flujo consiste en que la persona usuaria envía mensajes y la app responde automáticamente con un "sí" o "no" (acompañado de un gif) basado en la API pública [yesno.wtf](https://yesno.wtf/).

Puedes descargar la aplicación desde [este enlace](https://drive.google.com/file/d/1P50OqJZusenJDZQaOm2Wm1yyzB74Pg1l/view?usp=sharing).

## Contenido
- **Características principales**
- **Arquitectura y organización**
- **Requisitos previos**
- **Ejecución del proyecto**
- **Estructura de directorios**
- **Personalización y mejoras sugeridas**

## Características principales
- **Chat interactivo** que muestra los mensajes enviados y las respuestas automáticas.
- **Desplazamiento automático** al final de la conversación mediante `chatScrollController` en `lib/presentation/providers/chat_provider.dart`.
- **Consumo de API** con `dio` (`lib/config/helpers/get_yes_no_answer.dart`) para obtener respuestas aleatorias "yes"/"no" con imagen.
- **Gestión de estado** utilizando `Provider` y `ChangeNotifier` para reconstruir la interfaz al recibir nuevos mensajes.

## Arquitectura y organización
- **Presentación (`lib/presentation/`)**: Contiene pantallas (`chat/`), widgets reutilizables y proveedores de estado.
- **Dominio (`lib/domain/`)**: Define entidades como `Message` que representan los datos del chat.
- **Infraestructura (`lib/infrastructure/`)**: Modelos y adaptadores que transforman la respuesta de la API en entidades de dominio.
- **Configuración (`lib/config/`)**: Helpers y temas globales, como `GetYesNoAnswer` y `AppTheme` (`lib/config/theme/app_theme.dart`).

## Requisitos previos
- [Flutter](https://flutter.dev/docs/get-started/install) 3.x o superior.
- SDK de Dart compatible con la versión especificada en `pubspec.yaml` (`>=2.19.1 <3.0.0`).
- Dispositivo físico o emulador configurado (Android, iOS, web o desktop según soporte de Flutter).

## Ejecución del proyecto
```bash
flutter pub get
flutter run
```
Por defecto se inicia con la clase `MyApp` definida en `lib/main.dart`, la cual registra `ChatProvider` y muestra `ChatScreen` como vista principal.

## Estructura de directorios destacada
```
lib/
├─ config/
│  ├─ helpers/get_yes_no_answer.dart
│  └─ theme/app_theme.dart
├─ domain/
│  └─ entities/message.dart
├─ infrastructure/
│  └─ models/yes_no_model.dart
└─ presentation/
   ├─ providers/chat_provider.dart
   ├─ screens/chat/chat_screen.dart
   └─ widgets/
      ├─ chat/
      │  ├─ her_message_bubble.dart
      │  └─ my_message_bubble.dart
      └─ shared/message_field_box.dart
```

## Personalización y mejoras sugeridas
- **Cambiar estilos** desde `AppTheme` para adaptar colores y tipografía.
- **Localización** del texto de la interfaz y respuestas para soportar múltiples idiomas.
- **Persistencia** de las conversaciones (por ejemplo, usando SQLite o Hive).
- **Pruebas unitarias** para `ChatProvider` y los helpers de red.

---

¡Disfruta construyendo y extendiendo Yes No App!
