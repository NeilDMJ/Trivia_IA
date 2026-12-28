# Trivia IA

Trivia web de ingeniería en computación con preguntas de opción múltiple generadas por IA. Cada pregunta incluye una explicación de la respuesta y la página lleva la cuenta de aciertos y errores.

**Demo:** https://trivia-ia.vercel.app

## Temas

- Algoritmos y lógica
- Arquitectura y hardware
- Redes y web
- Sistemas y datos
- IA y cómputo avanzado

## Tecnologías

JavaScript, Bootstrap, Node.js y Express, con la API de Gemini.

## Ejecutar en local

```bash
git clone https://github.com/NeilDMJ/Trivia_IA.git
cd Trivia_IA
npm install
```

Crea un archivo `.env`:

```
GEMINI_API_KEY=tu_clave
```

Inicia el servidor y abre http://localhost:3000:

```bash
npm start
```

## Limitaciones

- Solo funciona con el modelo predeterminado (Gemini 2.0 Flash). Elegir uno en el menú impide generar preguntas; basta con recargar la página.
- El tema se elige al azar en cada pregunta, aunque se seleccione otro en el menú.
- Los endpoints `/api/gemini` y `/api/chatgpt` no tienen autenticación ni límite de uso. Agrégalos antes de desplegar tu propia copia.

## Estructura

```
public/        interfaz
api/index.js   servidor para Vercel
server.js      servidor local
```
