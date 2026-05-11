# ⚡ INICIO RÁPIDO - Axion Palette

## 🚀 Usa la App en 10 Segundos

### Opción 1: Super Rápido (Sin instalación)
```bash
# Solo abre el archivo en tu navegador
open index.html
```

### Opción 2: Servidor Local (Recomendado)
```bash
# Opción A: Python
python -m http.server 8000

# Opción B: Node.js
npx http-server

# Opción C: Live Server
npx live-server

# Luego abre en tu navegador:
http://localhost:8000
```

---

## 🎨 Uso Básico

1. **Elige una paleta** → Click en cualquier botón (Aurora, Emerald, etc)
2. **Personaliza** → Click en colores para bloquearlos 🔒
3. **Genera random** → Click en "🎨 Generar Nueva"
4. **Copia colores** → Click en "Copiar" de cada color
5. **Exporta** → Elige formato (JSON, CSS, Tailwind, Figma)

---

## 📦 Estructura del Proyecto

```
axion-palette/
├── index.html          ← La app completa (todo aquí)
├── README.md          ← Documentación completa
├── QUICK_START.md     ← Este archivo
├── package.json       ← Metadata del proyecto
└── .gitignore         ← Para Git
```

---

## 🎯 Características Principales

✅ **16 paletas prediseñadas**  
✅ **Generador random infinito**  
✅ **Bloquear colores individuales**  
✅ **Exportar en 4 formatos**  
✅ **Guarda automáticamente (localStorage)**  
✅ **100% local, sin servidores**  
✅ **Responsive (móvil + desktop)**  

---

## 📤 Cómo Exportar

### JSON
```json
{
  "name": "Aurora",
  "colors": [
    { "name": "Primario", "hsl": "...", "hex": "#0a0e27" },
    ...
  ]
}
```

### CSS Variables
```css
:root {
  --color-primary: #0a0e27;
  --color-secondary: #1a3a52;
  --color-accent: #2d5f7d;
  --color-dark: #4a9dba;
  --color-light: #7dd3c0;
}
```

### Tailwind Config
```js
module.exports = {
  theme: {
    extend: {
      colors: {
        'primary': '#0a0e27',
        'secondary': '#1a3a52',
        ...
      }
    }
  }
}
```

### Figma
```
Colors:

Primario: #0a0e27
Secundario: #1a3a52
Acento: #2d5f7d
...
```

---

## 🔧 Desarrollo

Si quieres modificar o mejorar el código:

1. Abre `index.html` en tu editor favorito
2. Todo está en un solo archivo (HTML, CSS, JS)
3. Los cambios se ven al recargar la página

**Secciones:**
- Lines 1-200: HTML
- Lines 200-300: CSS
- Lines 300+: JavaScript

---

## 🚀 Subir a GitHub

```bash
git init
git add .
git commit -m "Initial commit: Axion Palette v1.0"
git branch -M main
git remote add origin https://github.com/TU_USUARIO/axion-palette.git
git push -u origin main
```

---

## 💡 Tips

- **Copia rápido:** Presiona en un color y luego "Copiar"
- **Bloquea colores:** Click en la tarjeta del color
- **Guarda automático:** localStorage lo hace por ti
- **Prueba móvil:** La app es 100% responsive

---

## ❓ Troubleshooting

**P: ¿Por qué no puedo copiar?**  
R: Asegúrate que tu navegador permita acceso al portapapeles. Si sigue sin funcionar, usamos un fallback automático.

**P: ¿Dónde se guardan mis paletas?**  
R: En el `localStorage` de tu navegador. Si limpias el cache, se pierden. Exporta si quieres guardarlas.

**P: ¿Puedo usar esto comercialmente?**  
R: Sí, es MIT. Úsalo donde quieras.

**P: ¿Funciona sin internet?**  
R: Sí, 100% offline. Todo es local.

---

## 🎓 Aprende

Este proyecto es **código abierto**. Revisa el HTML y aprende:
- Cómo trabajar con `localStorage`
- Cómo convertir entre formatos de color (HSL ↔ HEX)
- Cómo hacer UIs responsivas sin frameworks
- Cómo trabajar con la Clipboard API

---

## 💙 Hecho por Axion Labs

Desarrolladores de Chiapas con sueños grandes 🚀

---

**¿Necesitas ayuda?** → Revisa README.md para más info.

*Última actualización: Mayo 2026*
