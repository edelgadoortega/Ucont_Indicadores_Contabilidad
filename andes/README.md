# Andes: el comité decide

Simulador educativo en español para el Tema 1 de gestión estratégica. Incluye seis fases, cuaderno completo, rutas A/B/C, recursos independientes, incidentes, revisión de decisiones, puntuación por alias e informes para la sesión 2. Caso ficticio; no predice resultados empresariales.

## Abrir y ejecutar

La entrega incluye `andes-simulador.html`: se puede abrir directamente en un navegador moderno, sin internet. Los datos se guardan en el navegador cuando este permite almacenamiento local; conserva copias JSON. El guardado de archivos `file://` depende del navegador: para uso estable y compartido, utiliza localhost o GitHub Pages.

Para trabajar con las fuentes, requiere Node.js 22 o superior. No hay dependencias que instalar. Desde esta carpeta:

```sh
node tools/serve.mjs
```

Abre `http://127.0.0.1:4173`. Detén el servidor con Ctrl+C. Los módulos originales de `public/` deben servirse por HTTP. El archivo construido `dist/index.html` es autónomo.

```sh
node --test tests/engine.test.mjs
node tools/build.mjs
```

Con npm instalado también sirven `npm start`, `npm test` y `npm run build`. La construcción solo usa archivos locales y genera `dist/`.

## Publicar en GitHub Pages

1. Crea un repositorio en GitHub y sube el contenido de esta carpeta, incluida `.github/workflows/pages.yml`, a la rama `main`.
2. En **Settings → Pages → Build and deployment**, selecciona **GitHub Actions**.
3. Ejecuta el flujo **Publicar Andes en GitHub Pages**, o realiza un nuevo commit en `main`.
4. El flujo prueba el motor, construye `dist/` y publica únicamente esa carpeta. La URL se informa en el despliegue de GitHub.

Si prefieres un repositorio exclusivamente estudiantil, sube solo el contenido de `dist/` y activa Pages desde la raíz de la rama. Mantén `tools/`, las instrucciones docentes y las pruebas en tu copia privada. No se ha creado un repositorio ni publicado un sitio desde esta entrega.

## Archivos

- `public/data.mjs`: registros fijos, microdecisiones, catálogo y rúbrica base.
- `public/engine.mjs`: contabilidad, validación, estados, puntuación, importación y revisiones.
- `public/app.mjs`, `style.css`, `index.html`: interfaz adaptable, expediente, formularios y guardado.
- `public/cuaderno.html`: anexo íntegro, notas, ocho evidencias y cuatro hojas. No depende de PDF.
- `public/report.mjs`: informe HTML imprimible que escapa los textos introducidos.
- `tools/revision-docente.html`: utilidad local de revisión, excluida del despliegue.
- `rubrica.json`: rúbrica editable para la utilidad docente.
- `INSTRUCCIONES-DOCENTE.md`: guía breve de uso de esta aplicación.
- `tests/engine.test.mjs`: pruebas de reglas y recorridos completos del motor.
- `VERIFICACION.md`: resultados reales y límites de verificación.

## Evaluación y datos

Los criterios suman 70 puntos automáticos y 30 docentes. Un indicador propio transfiere dos puntos de comprobación a revisión humana; no reduce el máximo. En equipo se comparten los criterios grupales y se calcula una salida por alias. Los pendientes no se convierten en cero. La nota final sobre 20 aparece cuando todas las fases están confirmadas y la revisión está completa.

Las seis fases admiten borradores. Cambiar un antecedente marca las fases dependientes como «requiere revisión», conserva sus textos y retira su crédito vigente. Toda edición cambia la versión y retira las evaluaciones docentes activas: el docente debe devolver una evaluación de la nueva versión. El historial conserva los intentos confirmados y sus instantáneas. Volver a confirmar no acumula puntos.

La copia JSON se valida y recalcula al importar. Por seguridad y trazabilidad, las evaluaciones docentes se importan por separado para la partida y versión exactas; quedan en la bitácora y no son credenciales oficiales. El almacenamiento es local, no confidencial ni inviolable. No hay servidor de cuentas, colaboración remota, analítica ni llamadas a IA.

Para editar los descriptores docentes, cambia `rubrica.json`. Si cambias pesos o identificadores, modifica también `RUBRIC` en `public/data.mjs` y ajusta las pruebas para mantener el total acordado de 100. La app rechaza puntuaciones por encima de sus máximos.

## Alcance del modelo

La contabilidad verifica soles y horas, no rentabilidad ni probabilidades. A/B reservan paquetes; C exige partidas, tramo, renuncias, fundamento y registro de revisión técnica humana. No se autentica la identidad del revisor. La agenda temporal y la coherencia técnica se revisan cualitativamente; la app solo valida sus totales numéricos. Detener una prueba no libera automáticamente la reserva. Las metas son propuestas, no soluciones únicas. No se construye el mapa estratégico ni se clasifican perspectivas BSC.

No se recibió una copia PDF del caso; todo su contenido está disponible en HTML. No se incluye la guía docente original ni soluciones abiertas modelo en el sitio construido.
