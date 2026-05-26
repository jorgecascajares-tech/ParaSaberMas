# Para Saber Más — Digitalización en Hostelería

Sitio web estático con recursos, referencias y documentación sobre digitalización en el sector hostelero.

## 🚀 Publicar en GitHub Pages

1. **Crear un repositorio** en [github.com](https://github.com) (ej: `recursos-hosteleria`)
2. **Subir los archivos** — solo necesitas `index.html`:
   ```bash
   git init
   git add index.html
   git commit -m "Primer commit"
   git branch -M main
   git remote add origin https://github.com/TU_USUARIO/TU_REPO.git
   git push -u origin main
   ```
3. **Activar GitHub Pages**: Ve a *Settings → Pages → Source → Deploy from branch → main → / (root)* → Save
4. Tu sitio estará disponible en: `https://TU_USUARIO.github.io/TU_REPO/`

## 📂 Estructura
```
/
└── index.html   ← todo el sitio en un solo archivo
└── README.md    ← este archivo
```

## ✏️ Personalizar
- Edita `index.html` directamente para añadir o quitar recursos
- Cada tarjeta es un `<article class="card" data-category="...">` con categorías: `casos`, `podcast`, `libro`, `informe`
