# Arquitectura

## Modelo de datos
```json
{
  "id": "1",
  "tipo": "gasto",
  "monto": 85.50,
  "categoria": "comida",
  "fecha": "2026-12-26",
  "descripcion": "Comida corrida"
}
```

## Responsabilidad de cada módulo
| Archivo | Responsabilidad |
|---------|-----------------|
| `storage.js` | Leer y escribir en `localStorage` |
| `movimientos.js` | Alta, baja, cambios, filtros y totales |
| `ui.js` | Mostrar la lista y el resumen |
| `app.js` | Conectar el formulario con la lógica |

## Flujo
Formulario → `app.js` → `movimientos.js` → `storage.js` → `ui.js`
