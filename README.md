# 📖 Guía de Mantenimiento y Actualizaciones: Instructivo Agora C-Digital

Este documento sirve como referencia técnica para programadores y administradores que deseen realizar futuras actualizaciones, agregar nuevos pasos o personalizar las características del instructivo interactivo.

---

## 📂 Estructura del Proyecto

El proyecto está diseñado como una **Single Page Application (SPA)** autocontenida:
- **`index.html`**: Contiene la estructura (HTML5), los estilos visuales (CSS3) y la lógica de control (JavaScript).
- **Imágenes (`*.png`)**: Las capturas de pantalla de la plataforma (`1.png` a `32.png`) ubicadas en el mismo directorio que se cargan de forma relativa.

---

## 🎨 Personalización Estética (Variables CSS)

Los colores, fuentes y transiciones se manejan mediante **Variables CSS** definidas en la pseudoclase `:root` en `index.html`. Si deseas cambiar el color principal (actualmente **Verde Pastel**) por otro, solo debes modificar estos valores:

```css
:root {
    --bg-dark: #060a08;         /* Fondo ultra oscuro base */
    --bg-card: rgba(12, 24, 17, 0.45); /* Fondo de tarjetas translúcidas */
    
    /* Verde Pastel Tecnológico Principal */
    --pastel-green: #86efac;     /* Color de acento principal */
    --pastel-green-glow: rgba(134, 239, 172, 0.35); /* Brillo neón */
    --pastel-green-dim: #2e6241;  /* Borde apagado */
    --pastel-green-dark: #143520; /* Botones apagados / Fondos de iconos */
    
    /* Tipografías */
    --font-title: 'Outfit', sans-serif;
    --font-body: 'Inter', sans-serif;
}
```

*Tip: Si deseas cambiar al color Azul Pastel, puedes sustituir `--pastel-green` por `#a5f3fc` (Cian) o `#93c5fd` (Azul).*

---

## 📝 Modificación y Adición de Pasos (Base de Datos JS)

Todos los pasos del instructivo se definen en el array de objetos `stepsData` ubicado dentro de la etiqueta `<script>` en `index.html`. Cada objeto sigue la siguiente interfaz:

```javascript
{
    id: 1,                          // Número correlativo de paso
    img: "1.png",                   // Nombre exacto del archivo de imagen
    category: "Inscripción",        // Categoría para los filtros ("Inscripción", "Plataforma", "Estudio", "Evaluación", "Continuidad")
    title: "Título descriptivo",     // Título corto del paso
    desc: "Descripción HTML...",    // Explicación pedagógica detallada (soporta HTML)
    summary: [                      // Array con 3 puntos clave para el panel 'Ficha'
        "Idea clave 1",
        "Idea clave 2",
        "Idea clave 3"
    ]
}
```

### Para añadir un nuevo paso:
1. Copia la nueva captura de pantalla en la misma carpeta (ej. `33.png`).
2. Agrega un objeto nuevo al final del array `stepsData` incrementando el `id` a `32` y asignando la imagen `33.png`.
3. El timeline y la navegación se recalcularán automáticamente en el navegador.

---

## ⚡ Modificar Preguntas del Quiz Interactiva

El simulador de quiz se activa dinámicamente en el paso **25** (que corresponde al quiz evaluativo de Agora). Si deseas cambiar las preguntas o respuestas para adaptarlas a otro diplomado, edita el array `quizQuestions` en `index.html`:

```javascript
const quizQuestions = [
    {
        question: "¿Cuál es la pregunta que deseas hacer?",
        options: [
            "Opción A",
            "Opción B (Correcta)",
            "Opción C",
            "Opción D"
        ],
        correct: 1, // Índice de la opción correcta (0 para A, 1 para B, 2 para C, 3 para D)
        feedback: "Explicación educativa que se mostrará al alumno tras responder."
    }
];
```

---

## 🏆 Configuración de Insignias y Logros (Badges)

Los logros se definen en `initialBadges`. Si agregas nuevos retos, puedes declararlos en ese array y programar su desbloqueo en la función `checkAndUnlockNavigationBadges(stepId)` agregando condiciones basadas en el paso que el estudiante está visualizando.

---

## 💾 Persistencia de Datos (LocalStorage)

La aplicación utiliza el almacenamiento web local (`localStorage`) para persistir:
1. **`agora_completed_steps`**: Lista de IDs de los pasos marcados como leídos.
2. **`agora_unlocked_badges`**: Logros desbloqueados por el usuario.
3. **`agora_student_notes`**: Las notas ingresadas en el panel lateral de apuntes.
4. **`agora_streak_count`** y **`agora_last_visit`**: Contador y última fecha de visita para simular la racha diaria de ingreso.

*Para resetear la aplicación y probar desde cero, abre la Consola de Desarrollador del navegador (F12) y ejecuta: `localStorage.clear(); location.reload();`*
