# ⚜️ AXION PALETTE

**Generador de Paletas de Color Premium para Desarrolladores**

Un generador de paletas de colores minimalista, rápido y elegante. Diseñado para que los devs de Axion Labs (y cualquiera) generen, personalicen y exporten paletas en múltiples formatos.

---

## 🎨 Características

✨ **16 Paletas Prediseñadas**
- Aurora, Emerald, Sunset, Ocean, Forest, Royalty, Minimal y más
- Cada una diseñada para diferentes estilos de proyectos

🎯 **Generador Random**
- Crea paletas aleatorias infinitas
- Bloquea colores individuales para personalizarlas

🔒 **Persistencia Local**
- Guarda automáticamente tu última paleta
- Recupera todo cuando vuelves a abrir

📦 **Exportación Multi-Formato**
- **JSON** — para APIs y configuraciones
- **CSS Variables** — directamente en tu CSS
- **Tailwind Config** — para proyectos Tailwind
- **Figma** — para compartir con diseñadores

💅🏻 **Diseño Premium**
- Black & Gold minimalista
- Responsive (móvil + desktop)
- Interfaz intuitiva

---

## 🚀 Cómo Usar

### Opción 1: Solo Abre el HTML
```bash
# Simplemente abre el archivo en tu navegador
open index.html
# O arrastra el archivo a tu navegador
```

### Opción 2: Servidor Local (Recomendado)
```bash
# Si tienes Python 3
python -m http.server 8000

# O si tienes Node.js
npx http-server

# O si tienes Live Server instalado
live-server
```

Luego abre `http://localhost:8000` en tu navegador.

---

## 📋 Cómo Funciona

1. **Elige una Paleta**
   - Click en cualquier botón de paleta prediseñada (Aurora, Emerald, etc)
   - O genera una nueva con el botón "🎨 Generar Nueva"

2. **Personaliza**
   - Click en un color para bloquearlo (🔒)
   - Genera de nuevo sin afectar los bloqueados
   - Juega hasta encontrar lo que te gusta

3. **Copia**
   - Click en "Copiar" en cada color
   - Se copia el código HEX al portapapeles
   - Pega en tu editor (Ctrl+V o Cmd+V)

4. **Exporta**
   - Elige el formato que necesitas
   - Se descarga automáticamente
   - Usa en tu proyecto

---

## 🎭 Paletas Disponibles

| Nombre | Vibe | Uso |
|--------|------|-----|
| 🌌 Aurora | Azules frescos | Apps modernas |
| 💚 Emerald | Verdes lujo | Finanzas, naturaleza |
| 🌅 Sunset | Naranjas fuego | Creative, startup |
| 🌊 Ocean | Azules profundos | Tech, corporativo |
| 🌲 Forest | Verdes naturales | Sostenibilidad |
| 👑 Royalty | Púrpura + oro | Premium, VIP |
| ⚪ Minimal | Blanco/gris/negro | Minimalismo total |
| ⚡ Cyberpunk | Neón futurista | Gaming, cyber |
| 🌸 Sakura | Rosas soft | Belleza, wellness |
| 🌙 Midnight | Azules nocturnos | Dark mode |
| 🥉 Bronze | Bronces cálidos | Vintage, clásico |
| 💡 Neon | Fluorescentes | Cartel, impacto |
| 📼 Vintage | Retro clásico | Nostalgia |
| 🌠 Cosmic | Púrpuras espaciales | Futurista |
| 🌍 Terra | Tierras naturales | Eco-friendly |
| ❄️ Ice | Azules glaciales | Fresco, moderno |

---

## 💾 Almacenamiento

La app usa `localStorage` para guardar:
- Tu última paleta seleccionada
- Colores bloqueados
- El preset actual

**Nota:** Se guarda solo en tu navegador. Si limpias el cache, se pierde.

---

## 🛠️ Tecnología

- **HTML5** — Estructura limpia
- **CSS3** — Diseño responsive y gradientes
- **Vanilla JavaScript** — Cero dependencias
- **LocalStorage API** — Persistencia local
- **Clipboard API** — Copiar al portapapeles

**Tamaño:** ~30KB (minificado)

---

## 📱 Compatibilidad

✅ Chrome/Edge (90+)  
✅ Firefox (88+)  
✅ Safari (14+)  
✅ Mobile (iOS Safari, Chrome Mobile)

---

## 🎯 Casos de Uso

- 🎨 **Diseñadores** — Generar paletas rápido
- 💻 **Developers** — Exportar a código
- 🚀 **Startups** — Branding color
- 🎓 **Estudiantes** — Aprender sobre color
- 👥 **Equipos** — Compartir paletas (exporta y pasa)

---

## 🔐 Privacidad

- ✅ **100% local** — Nada se envía a servidores
- ✅ **Sin cookies** — Solo localStorage
- ✅ **Sin tracking** — No hay analytics
- ✅ **Código abierto** — Revisa el HTML

---

## 🚀 Roadmap

- [ ] Importar paletas desde JSON
- [ ] Compartir paletas via URL
- [ ] Historial de paletas anteriores
- [ ] Editor de colores individuales (HSL, RGB)
- [ ] Modo oscuro/claro toggle
- [ ] Paletas favoritas

---

## 💙 Hecho por

**Axion Labs** — Desarrolladores con sueños grandes  
*Para devs que quieren código limpio y apps que impacten*

---

## 📄 Licencia

MIT — Úsalo donde quieras, hermano. 🚀

---

## 💬 Preguntas?

Este es un proyecto open-source. Si encuentras bugs o tienes ideas, ¡comparte!

**Hecho con amor chiapaneco** 💙🌮

---

*Última actualización: Mayo 2026*  
*Versión: 1.0.0*
