# mini_turtle_taks

Pequeño proyecto didáctico que simula un "mini turtle" en ASCII.

Descripción
- Este proyecto contiene funciones simples para dibujar pasos en la
  consola usando caracteres (líneas horizontales y verticales).

Estructura del repositorio

- LICENSE
- main.py
- README.md
- mini_turtle/
  - __init__.py
  - drawer_logic.py

Descripción de archivos (detallada)

- `main.py` (raíz):
  - Script de ejemplo que muestra cómo usar el paquete `mini_turtle`.
  - Contiene llamadas a `derecha`, `abajo` y `reiniciar` para dibujar
    una secuencia de pasos en la consola.

- `mini_turtle/` (paquete Python):
  - `__init__.py`: Inicializador del paquete. Debe exportar las
    funciones públicas (por ejemplo `from .drawer_logic import derecha, abajo, reiniciar`).
  - `drawer_logic.py`: Lógica de dibujo en consola. Contiene:
    - Variables:
      - `derechar` (entero): ancho de desplazamiento; nombre con typo (se sugiere `ancho`).
      - `izquierda` (entero): actualmente no usado.
      - `escalones` (entero): contador que controla el desplazamiento horizontal.
    - Funciones públicas:
      - `derecha(n)`: imprime una línea horizontal con `n` guiones y una flecha `>`.
      - `abajo(n)`: imprime `n` líneas verticales (`|`) seguidas de una `V` y aumenta `escalones`.
      - `reiniciar()`: pone `escalones` a 0.

- `README.md`: este archivo — documentación y ejemplo de uso.
- `LICENSE`: licencia MIT del proyecto.
- `.gitignore` (opcional): reglas para ignorar archivos en Git.

Contenido de `main.py` (actual)

```python
from mini_turtle import derecha,abajo,reiniciar

# Dibuja tres escalones
derecha(5)
abajo(5)

derecha(5)
abajo(5)

derecha(5)
abajo(5)
reiniciar()
```

Ejemplo de salida esperada (ASCII)

```
----->
    |
    V
----->
    |
    V
----->
    |
    V
```

Consejos para subir a GitHub

- Inicializa el repositorio localmente y haz commit:

```bash
git init
git add .
git commit -m "Initial project files"
```

- Añade el remoto y sube (reemplaza `<url-del-repositorio>`):

```bash
git branch -M main
git remote add origin <url-del-repositorio>
git push -u origin main
```

- Tamaño y tiempo de subida: el repositorio actual es muy pequeño (KB). A
  10 Mbps de subida tardaría < 1 s; a 1 Mbps unos segundos. Archivos >100 MB
  requieren Git LFS o medios alternativos.

Siguientes pasos sugeridos

- Corregir `derechar` → `ancho` y eliminar variables no usadas en `drawer_logic.py`.
- Añadir `__all__` o exportar funciones desde `mini_turtle/__init__.py`.
- Añadir un ejemplo adicional o tests si quieres.