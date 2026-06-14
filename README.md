# Desafío Veterinaria Node.js

Aplicación desarrollada en Node.js para registrar y consultar citas veterinarias mediante línea de comandos.

## Tecnologías utilizadas

- Node.js
- File System (fs)
- JSON
- CommonJS

## Estructura del proyecto

```plaintext
desafio-veterinaria-nodejs/
│
├── img/
│ ├── leer.png
│ └── registrar.png
├── citas.json
├── index.js
├── operaciones.js
└── README.md
```

## Funcionalidades

### Registrar una cita

```bash
node index.js registrar Benito "2 años" perro blanco vomitos
```

### Leer las citas registradas

```bash
node index.js leer
```

## Ejemplo de ejecución

### Registrar una cita

![Registrar](img/registrar.png)

### Consultar citas registradas

![Leer](img/leer.png)

## Autor

Sebastián Cabrera
