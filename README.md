# Ejemplo Práctico con CI/CD

Este documento explica el proceso completo de Integración Continua (CI) y Entrega Continua (CD) aplicado a un proyecto de Node.js. El objetivo es mostrar cómo se genera automáticamente un package mediante GitHub Actions. El flujo ejecuta las siguientes tareas: instalación de dependencias, ejecución de pruebas unitarias, construcción del proyecto y generación de un artefacto descargable. Todo el proceso es automático mediante GitHub Actions.

---

## Integración Continua (CI)

Cada vez que se realiza un push o se crea un pull request, el sistema ejecuta los siguientes pasos: instalación de dependencias del proyecto, ejecución de pruebas unitarias, verificación de que el build se genere correctamente y reporte de errores en caso de fallos.

---

## Entrega Continua (CD)

Cuando el proceso de CI se completa sin errores, se genera automáticamente un artefacto listo para distribución. En este proyecto, la etapa de CD produce un archivo comprimido que contiene el directorio `dist/`.

---

## Flujo de CI/CD Implementado

Cuando se realiza un push a la rama `main`, GitHub Actions se activa automáticamente y ejecuta los siguientes comandos:

npm install
npm test
npm run build


El comando de build genera la carpeta `dist/`. Finalmente, GitHub Actions comprime esta carpeta y genera un artefacto disponible para descargar desde la sección Actions > Artifacts.

---

## Estructura del Proyecto

src/
└── index.js

tests/
└── math.test.js

dist/ ← generado automáticamente por el build

.github/
└── workflows/
└── ci.yml ← archivo del pipeline

package.json
README.md


---

## Pruebas Unitarias

Las pruebas se encuentran en el archivo:

tests/math.test.js


Ejemplo de prueba:

```js
const sum = (a, b) => a + b;

test('la suma de 2 + 2 debe ser 4', () => {
    expect(sum(2, 2)).toBe(4);
});

Para ejecutar las pruebas manualmente se usa:

npm test

Construcción del Package

El comando:

npm run build

Genera la carpeta dist/ donde se ubican los archivos finales del package. Ejemplo del resultado:

dist/
└── index.js

Archivo de Workflow (CI/CD)

El archivo del pipeline se encuentra en:

.github/workflows/ci.yml

Contenido completo del workflow:

name: CI/CD Pipeline

on:
  push:
    branches: [ "main" ]

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout del código
        uses: actions/checkout@v3

      - name: Configurar Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'

      - name: Instalar dependencias
        run: npm install

      - name: Ejecutar pruebas
        run: npm test

      - name: Construir el paquete
        run: npm run build

      - name: Subir artefacto generado
        uses: actions/upload-artifact@v3
        with:
          name: build-dist
          path: dist/
