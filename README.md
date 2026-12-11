<div align="center">

# ⚡ VortexDash Lite

**Gestor multi-cuenta ligero para Flyff Universe con macros, espejo de teclas, ahorro de CPU y actualización automática desde GitHub.**

![Versión](https://img.shields.io/badge/Versión-v5.3.4-2ecc71?style=for-the-badge)
![Plataforma](https://img.shields.io/badge/Plataforma-Windows%20%7C%20C%23%20WinForms-007acc?style=for-the-badge)
![Actualizaciones](https://img.shields.io/badge/Auto--Update-GitHub%20Releases-8e44ad?style=for-the-badge)

</div>

---

## 🖼️ Vista previa

> 💡 *Tip:* Sube tus capturas a una carpeta `assets/` o `screenshots/` dentro del repositorio y reemplaza las rutas de abajo para que se vean al instante en la portada.

| Ventana principal (`VortexDash Lite v5.3.4`) | Configuración de macros y espejo |
| :---: | :---: |
| `![Ventana Principal](assets/captura-principal.png)` | `![Configuración Macros](assets/captura-macros.png)` |

---

## 🌟 ¿Por qué usar VortexDash Lite?

Pensado para jugar con múltiples cuentas en **Flyff Universe** sin saturar el equipo, manteniendo una interfaz directa, rápida y sin dependencias JSON pesadas que generen avisos innecesarios:

* **Multi-cuenta organizada:** Abre y alterna entre cuentas con pestañas persistentes guardadas en `cuentas_activas.json`.
* **Modo ahorro de CPU:** Reduce el consumo en cuentas inactivas al cambiar de pestaña y silencia automáticamente el audio a partir de la Cuenta 2.
* **Automatización / Buff Party:** Configura teclas y *delays* (en milisegundos) por cuenta, guardando tus ajustes en `config_acciones.json`.
* **AutoCura y AutoBuff:** Ejecución secuencial configurable por tecla, *delay* y repeticiones para mantener el ritmo sin complicaciones.
* **Espejo y atajos rápidos:** Replica teclas hacia una cuenta espejo y dispara acciones rápidas con atajos como `Shift + 1`, `Shift + 2` y `Shift + 3`.
* **Actualización automática gratuita:** Consulta la última *release* en GitHub, avisa cuando hay una versión nueva y descarga el `.exe` para actualizarlo sin salir del flujo.

---

## 📥 Descarga e instalación

1. Ve a la pestaña **Releases** de este repositorio (`https://github.com/ikuma93/VortexDash/releases`).
2. Descarga **`VortexDash.exe`** de la versión más reciente.
3. Colócalo en una carpeta dedicada (si ya vienes de versiones anteriores, conserva tu carpeta `Perfiles` y tus archivos `.json` de configuración).
4. Ejecuta **`VortexDash.exe`** y comprueba que el título muestre **VortexDash Lite v5.3.4**.

---

## 🛠️ Compilación en Visual Studio

1. Abre la solución en **Visual Studio** y verifica que `Form1.cs` esté configurado con la versión deseada (`VersionActualApp = "5.3.4"`).
2. Selecciona la configuración **Release**.
3. Compila o publica el proyecto para obtener el ejecutable final (`VortexDash.exe`).

---

## 📌 Notas

* Proyecto enfocado en comodidad multi-cuenta y productividad dentro del juego.
* Si encuentras algún fallo o tienes sugerencias, abre un **Issue** en este repositorio indicando tu versión de Windows y los pasos para reproducirlo.
