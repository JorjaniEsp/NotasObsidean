<div align="center">

# 📚 Notas de Obsidian

**Nuestro vault compartido: ordenado por temas, fácil de navegar y de mantener.**

![Obsidian](https://img.shields.io/badge/Obsidian-7C3AED?style=for-the-badge&logo=obsidian&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![Markdown](https://img.shields.io/badge/Markdown-000000?style=for-the-badge&logo=markdown&logoColor=white)

</div>


## 🗂️ Estructura

Cada carpeta del repositorio es un **tema**. Las notas y los lienzos (Canvas y Excalidraw) viven dentro de la carpeta del tema al que pertenecen.

```
📦 notas-obsidian
 ┣ 📁 Funcional
 ┃ ┣ 📄 README.md
 ┃ ┣ 📝 notas.md
 ┃ ┗ 🎨 diagrama.excalidraw.md
 ┣ 📁 Genericos
 ┃ ┣ 📄 README.md
 ┃ ┗ 📝 apuntes.md
 ┣ 📁 Resources        ← 🖼️ todas las imágenes
 ┗ 📄 README.md
```

## 🖼️ Imágenes

Todas las imágenes, ya sean pegadas en una nota o dentro de un lienzo de Excalidraw, se guardan en la carpeta **`Resources`**.

> [!TIP]
> Así los temas quedan limpios y los archivos pesados en un solo lugar.

## ➕ Crear una carpeta nueva

¿Necesitan una temática diferente? Sigan estos pasos:

| Paso | Qué hacer |
|:----:|-----------|
| 1️⃣ | Crear la carpeta con un nombre claro que describa el tema |
| 2️⃣ | Añadir dentro un `README.md` que explique de qué trata esa sección |
| 3️⃣ | Guardar las notas y lienzos del tema en esa carpeta |

## 🚀 Cómo empezar

1. Clonar el repositorio:
   ```bash
   git clone https://github.com/JorjaniEsp/NotasObsidean.git
   ```
2. Abrir la carpeta como vault desde Obsidian (**Abrir carpeta como bóveda**).

## ✅ Buenas prácticas

- 🔄 Hacer `git pull` antes de empezar a editar, para evitar conflictos.
- 💬 Hacer commits pequeños y con mensajes claros.
- ⬆️ Hacer `git push` al terminar.

> [!IMPORTANT]
> No suban claves, tokens ni datos personales en las notas.

---

## ⚙️ Extra: que las imágenes caigan solas en `Resources`

Se configura **una sola vez** y queda guardado en el repo, así el resto del equipo no tiene que hacer nada.

1. Abrir **Ajustes** (⚙️ abajo a la izquierda) → **Archivos y enlaces**.
2. En **Ubicación predeterminada para nuevos adjuntos**, elegir **En la carpeta especificada abajo**.
3. En el campo de la carpeta de adjuntos, escribir `Resources` (el texto gris es solo un ejemplo, hay que escribirlo).
4. Subir el cambio:
   ```bash
   git add .obsidian/app.json
   git commit -m "Configurar carpeta de adjuntos en Resources"
   git push
   ```

> [!NOTE]
> Quien ya tenga el vault abierto debe hacer `git pull` y reiniciar Obsidian.

### 🎨 Excalidraw

Pegar una imagen en un dibujo y comprobar en qué carpeta queda el archivo. Si no cae en `Resources`, moverla a mano.

---

<div align="center">

Hecho con 💜 y mucho café ☕

</div>
