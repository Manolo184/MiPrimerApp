[README.md](https://github.com/user-attachments/files/22980221/README.md)
# 📱 Proyecto Android: Aplicación de Intents

## 🧩 Resumen del Proyecto
Este proyecto corresponde a una aplicación Android desarrollada en **Java** dentro de **Android Studio**, cuyo propósito es demostrar el uso práctico de **Intents implícitos y explícitos**.  
La aplicación integra distintas funcionalidades del sistema como cámara, contactos, correo electrónico, SMS, y configuración, brindando una experiencia interactiva y moderna.

### ▪️ Versión del entorno
- **Android Studio:** Koala | 2025.1.1  
- **Android Gradle Plugin (AGP):** 8.7.0  
- **SDK objetivo:** Android 14 (API 34)  
- **Lenguaje:** Java  
- **Compatibilidad mínima:** Android 8.0 (API 26)

---

## ⚙️ Intents Implementados

### 🔹 Implícitos (5)
1. **Abrir sitio web** → `Intent.ACTION_VIEW` con URL.  
2. **Abrir contactos del dispositivo** → `Intent.ACTION_PICK` con `ContactsContract`.  
3. **Enviar correo electrónico** → `Intent.ACTION_SENDTO`.  
4. **Enviar SMS prellenado** → `Intent.ACTION_SENDTO` con URI `smsto:`.  
5. **Abrir configuración de Wi-Fi** → `Intent.ACTION_WIFI_SETTINGS`.

#### Pasos de prueba:
- Iniciar la aplicación.  
- Seleccionar una de las acciones desde el menú principal.  
- Confirmar que el sistema abre la app correspondiente (navegador, correo, SMS, etc.).  

---

### 🔹 Explícitos (3)
1. **Ir a Configuración** → Abre `ConfigActivity`.  
2. **Abrir Cámara interna de la app** → `CamaraActivity`.  
3. **Ver manual de ayuda** → `AyudaActivity` (desde Configuración).  

#### Pasos de prueba:
- Ingresar desde el menú principal.  
- Seleccionar el botón correspondiente.  
- Verificar que la nueva pantalla se abra correctamente.

---

## 🧠 Código clave

A continuación se muestran fragmentos esenciales utilizados dentro del proyecto (solo referencias; el código completo se encuentra en los archivos `.java`).

```java
// Ejemplo: Intent implícito para abrir un sitio web
Uri uri = Uri.parse("https://www.santotomas.cl");
Intent viewWeb = new Intent(Intent.ACTION_VIEW, uri);
startActivity(viewWeb);
```

```java
// Ejemplo: Intent explícito para abrir ConfigActivity
Intent intent = new Intent(HomeActivity.this, ConfigActivity.class);
startActivity(intent);
```

```java
// Ejemplo: Manejo de permisos de cámara para linterna
if (ContextCompat.checkSelfPermission(this, Manifest.permission.CAMERA)
        == PackageManager.PERMISSION_GRANTED) {
    alternarluz();
} else {
    permisoCamaraLauncher.launch(Manifest.permission.CAMERA);
}
```

---

## 🧭 Capturas de pantalla



<p align="center">
  <img width="300" src="https://github.com/user-attachments/assets/c1495013-9390-4045-acdf-bb87cc6db07c" alt="Menú Principal" />
  <img width="300" src="https://github.com/user-attachments/assets/f018d47d-3081-421f-9388-90f6acd6ffd4" alt="Configuración" />
  <img width="300" src="https://github.com/user-attachments/assets/8c06a93e-0e7c-4f4b-b381-ba3a64104208" alt="Cámara" />
  <img width="300" src="https://github.com/user-attachments/assets/304568e7-cf97-4a13-b4c1-a1cdcafd6597" alt="Ayuda" />
</p>

```

---

## 🧩 Compilación y ejecución

### Opción 1: Ejecutar desde Android Studio
1. Clonar o descargar el repositorio.  
2. Abrir el proyecto con Android Studio.  
3. Sincronizar dependencias (`Sync Project with Gradle Files`).  
4. Ejecutar en un emulador o dispositivo físico (Android 8.0 o superior).

### Opción 2: Instalar el APK debug
El archivo APK generado se encuentra en:  
`/app/build/outputs/apk/debug/app-debug.apk`  

También se puede compilar manualmente desde Android Studio con **Build → Build APK(s)**.

---

## 🧩 Lecciones y mejoras futuras

Durante el desarrollo se aplicaron validaciones para permisos, control de cámara y navegación fluida.  
Como mejora futura se plantea integrar almacenamiento interno, soporte multilenguaje y un diseño adaptativo más completo para tablets.

---

**Autor:** Manuel Ibañez  
**Versión del proyecto:** 1.0  
**Fecha:** Octubre 2025  
