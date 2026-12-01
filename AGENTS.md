# Reglas de proceso — blog-ai

## Regla FRONTERA (obligatoria en este repo y en blog-api)

Toda ruta HTTP **nueva o modificada** lleva justo encima del handler una línea de
comentario, en el idioma del archivo, con este formato exacto:

`FRONTERA: vacío → <qué recibe el cliente cuando no hay nada que devolver>`

Ejemplos válidos:

```python
# FRONTERA: vacío → [] (sin fragmentos para ese post)
@app.get("/posts/{post_id}/fragmentos")
```

```ts
// FRONTERA: vacío → lista [] de resultados
router.post('/buscar', [BusquedaController, 'buscar'])
```

Comprobación: `grep -n "FRONTERA:" <archivo tocado>` — si una ruta añadida o
modificada en el diff no tiene su línea encima, la regla está incumplida.

La regla aplica también cuando el trabajo toque el repositorio hermano `blog-api`
(carpetas hermanas: `../blog-api`): allí se escribe con `//` en TypeScript.
