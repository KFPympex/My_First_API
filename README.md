# My_First_API

Primera API con [FastAPI](https://fastapi.tiangolo.com): parámetros en la ruta y en la consulta.

| Método | Ruta | Respuesta |
| -- | -- | -- |
| GET | `/inicio` | `{"Hello": "World"}` |
| GET | `/items/{item_id}?q=texto` | El ID y el texto recibidos |
| GET | `/parametros/{nombre}` | El nombre recibido |
| GET | `/incremento/{numero}` | El número más uno |
| GET | `/suma?num1=5&num2=10` | La suma |

## Uso

```shell
python -m venv .venv
source .venv/bin/activate      # En Windows: .venv\Scripts\activate
pip install -r requirements.txt
fastapi dev main.py            # Ctrl+C para salir
```

La documentación interactiva está en `http://localhost:8000/docs`.
