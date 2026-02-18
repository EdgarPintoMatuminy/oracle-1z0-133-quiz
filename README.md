# 🎓 Oracle 1z0-133 Quiz

[![Oracle](https://img.shields.io/badge/Oracle-1z0--133-red)](https://education.oracle.com/oracle-weblogic-server-12c-administration-i/pexam_1Z0-133)
[![PWA](https://img.shields.io/badge/PWA-Progressive%20Web%20App-blue)](https://web.dev/progressive-web-apps/)
[![License](https://img.shields.io/badge/License-Personal%20Use-green.svg)]()

> **Aplicación web interactiva para preparar la certificación Oracle WebLogic Server 12c: Administration I (1z0-133)**

Desarrollado por **Edgar Pinto Matuminy**

---

## 🌐 Demo en Vivo

🔗 **[Ver aplicación funcionando](https://edgarpinto.github.io/oracle-1z0-133-quiz/)**

---

## 📸 Capturas de Pantalla

| Pantalla de Inicio | Modo Quiz | Estadísticas |
|:---:|:---:|:---:|
| ![Home](docs/screenshot-home.png) | ![Quiz](docs/screenshot-quiz.png) | ![Stats](docs/screenshot-stats.png) |

---

## ✨ Características

### 🎮 Modos de Estudio
- **📖 Práctica Normal** - Estudia a tu ritmo con feedback inmediato
- **⏱️ Modo Examen** - Cronómetro, sin retroceso, simula presión real
- **🃏 Flashcards** - Tarjetas que se voltean con repetición espaciada
- **🎯 Simulacro Real** - 70 preguntas, 105 minutos (como el examen oficial)

### ⚙️ Configuración Flexible
- ✅ Rango de preguntas personalizable (1-127)
- ✅ Orden aleatorio de preguntas y respuestas
- ✅ Filtro por temas específicos
- ✅ Solo preguntas incorrectas anteriores
- ✅ Solo preguntas marcadas (bookmarks)
- ✅ Temporizador por pregunta (90 segundos)

### 🔊 Sistema de Sonidos
- ✅ Acierto - Melodía de 3 notas ascendentes
- ❌ Error - 2 notas graves descendentes
- 🔘 Clics y navegación con feedback auditivo
- 🎉 Celebración al completar quiz

### 💾 Persistencia de Datos
- Progreso del quiz actual
- Historial de intentos (últimos 50)
- Preguntas históricamente incorrectas
- Preguntas marcadas (bookmarks)
- Notas personales por pregunta
- Racha diaria de estudio

### 📊 Estadísticas Completas
- Total de intentos, promedio y mejor puntuación
- Gráfica de evolución (últimos 10 intentos)
- Análisis por temas con barras de progreso
- Mapa visual de progreso
- Predicción de preparación

### 📱 PWA (Progressive Web App)
- ✅ Instalable en Android/iOS
- ✅ Funciona completamente offline
- ✅ Service Worker incluido
- ✅ Sincronización en segundo plano

---

## 🚀 Instalación Local

### Opción 1: Clonar el repositorio

```bash
git clone https://github.com/edgarpinto/oracle-1z0-133-quiz.git
cd oracle-1z0-133-quiz
```

### Opción 2: Descargar ZIP

1. Descarga el repositorio como ZIP
2. Extrae los archivos
3. Abre `index.html` en tu navegador

---

## 📋 Uso

### Iniciar Quiz

1. Abre `index.html` en tu navegador
2. Selecciona un **modo de estudio**
3. Configura el **rango de preguntas** (opcional)
4. Haz clic en **"Iniciar Quiz"**

### Atajos de Teclado

| Tecla | Acción |
|-------|--------|
| `A-F` | Seleccionar opción |
| `→` | Siguiente pregunta |
| `←` | Pregunta anterior |
| `M` | Marcar/Desmarcar pregunta |
| `Enter` | Verificar respuesta |

### Instalar como App (PWA)

**Android (Chrome):**
1. Abre la app en Chrome
2. Toca el menú ⋮ → "Agregar a pantalla de inicio"

**iOS (Safari):**
1. Abre la app en Safari
2. Toca Compartir → "Agregar a pantalla de inicio"

**Desktop (Chrome/Edge):**
1. Abre la app
2. Haz clic en el icono ➕ en la barra de direcciones

---

## 📚 Contenido del Quiz

| Tema | Preguntas |
|------|-----------|
| Clusters | ~25 |
| Node Manager | ~20 |
| JDBC / Data Sources | ~25 |
| Seguridad | ~15 |
| Deployment | ~15 |
| Dominios y Configuración | ~15 |
| Monitorización y Diagnóstico | ~15 |
| JVM y Rendimiento | ~10 |
| **Total** | **127** |

---

## 🛠️ Tecnologías

- **HTML5** - Estructura semántica
- **CSS3** - Estilos, Grid, Flexbox, Animaciones
- **JavaScript ES6+** - Lógica del quiz
- **Web Audio API** - Sistema de sonidos
- **LocalStorage API** - Persistencia de datos
- **Service Worker** - Funcionamiento offline

---

## 📁 Estructura del Proyecto

```
oracle-1z0-133-quiz/
├── index.html          # Aplicación principal (HTML+CSS+JS)
├── manifest.json       # Configuración PWA
├── pwabuilder-sw.js    # Service Worker
├── README.md           # Este archivo
├── LICENSE             # Licencia de uso
└── docs/               # Documentación adicional
    └── screenshots/    # Capturas de pantalla
```

---

## 🎯 Roadmap

- [x] 127 preguntas del examen
- [x] 4 modos de estudio
- [x] Sistema de sonidos
- [x] Estadísticas y análisis
- [x] PWA completa
- [x] Atajos de teclado
- [ ] Modo multijugador
- [ ] Sincronización en la nube
- [ ] App móvil nativa
- [ ] Más idiomas

---

## 🤝 Contribuir

¡Las contribuciones son bienvenidas! Si tienes:

- Nuevas preguntas del examen
- Correcciones de respuestas
- Mejoras de código
- Traducciones

Por favor abre un **Pull Request** o crea un **Issue**.

### Formato para nuevas preguntas

```javascript
{
    id: 128,
    question: "Texto de la pregunta",
    options: [
        { letter: "A", text: "Opción A" },
        { letter: "B", text: "Opción B" },
        // ...
    ],
    correct: ["A", "C"],  // Una o más respuestas correctas
    explanation: "Explicación detallada",
    topic: "clusters",    // clusters, nodemanager, jdbc, security, deployment, domains, monitoring, jvm
    difficulty: "medium"  // easy, medium, hard
}
```

---

## 📄 Licencia

Este proyecto es para **uso personal y educativo**.

El contenido de las preguntas pertenece a **Oracle Corporation**.

---

## 👨‍💻 Autor

**Edgar Pinto Matuminy**

- GitHub: [@edgarpinto](https://github.com/edgarpinto)
- LinkedIn: [linkedin.com/in/edgarpinto](https://linkedin.com/in/edgarpinto)

---

## ⭐ Apoya el Proyecto

Si te ha servido para preparar el examen, ¡dale una estrella ⭐ al repositorio!

---

<p align="center">
  <strong>¡Buena suerte con tu certificación! 🎓</strong>
</p>

<p align="center">
  <img src="https://img.icons8.com/color/96/oracle-logo.png" alt="Oracle" width="60">
</p>
