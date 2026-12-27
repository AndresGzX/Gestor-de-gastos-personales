# Gestor de gastos

Aplicación web para registrar ingresos y gastos personales y consultar el saldo disponible.

> Estado: en desarrollo. Por ahora contiene la estructura base y la documentación (Primera versión - Documentación). 

## Primeras funciones planeadas.
- [ ] Registrar ingresos y gastos
- [ ] Editar y eliminar movimientos
- [ ] Filtrar por categoría y tipo
- [ ] Ver ingresos, gastos y saldo
- [ ] Guardar los datos en `localStorage`

## Tecnologías previstas.
HTML5, CSS3 y JavaScript, sin dependencias.

## Cómo ejecutarlo
1. Clona el repositorio: `git clone https://github.com/AndresGzX/gestor-gastos.git`
2. Abre `index.html` en tu navegador.

## Estructura
```
gestor-gastos/
├── index.html          Página principal
├── css/styles.css      Estilos
├── js/
│   ├── storage.js      Lectura y guardado de datos
│   ├── movimientos.js  Lógica y cálculos
│   ├── ui.js           Dibujo de la interfaz
│   └── app.js          Inicio y eventos
├── docs/
│   ├── requisitos.md
│   └── arquitectura.md
├── assets/capturas/    Imágenes para el README
└── .gitignore
```

## Documentación
- [Requisitos](docs/requisitos.md)
- [Arquitectura](docs/arquitectura.md)
