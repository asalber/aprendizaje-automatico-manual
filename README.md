# Manual de Aprendizaje Automático

Manual de aprendizaje automático, con especial atención a las redes neuronales y su aplicación a series temporales financieras. Está escrito con [Quarto](https://quarto.org) a partir de las [presentaciones del curso](https://github.com/asalber/aprendizaje-automatico-presentacion).

## Contenido

1. Introducción al aprendizaje automático.
2. Redes neuronales alimentadas hacia delante.
3. Redes neuronales recurrentes.
4. Apéndice: práctica para predecir la volatilidad del S&P 500.

## Compilación

```bash
quarto render
```

El libro se genera en la carpeta `docs` en formatos HTML, PDF y EPUB. Las figuras de los capítulos de redes neuronales están hechas con TikZ; sus fuentes (`.tex`) y el script `build.sh` para regenerarlas están en las carpetas de `img`.

## Autor

Alfredo Sánchez Alberca ([asalber@ceu.es](mailto:asalber@ceu.es))  
https://aprendeconalf.es
