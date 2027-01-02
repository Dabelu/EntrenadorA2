<p align="center"><img src="desktop/build/icon.png" width="96" alt=""></p>

# Entrenador A2

Entrenador sin conexión para el examen de drones A2 de AESA. Practicas por materias con la explicación de cada respuesta, repasas tus fallos y haces simulacros con el formato del examen.

*Offline trainer, in Spanish, for the Spanish A2 drone theory exam (EU open category).*

![Pantalla de inicio: tres drones, uno por materia, a la altura de las preguntas dominadas](docs/captura.png)

> **No es una app oficial ni usa preguntas de AESA.** Las preguntas son originales, escritas a partir del temario y del reglamento, y pueden tener errores. Si algo no cuadra, manda el texto legal.

## Descargar

En [Releases](https://github.com/Dabelu/EntrenadorA2/releases/latest):

- **Cualquier sistema:** `EntrenadorA2.html`. Ábrelo con el navegador; no necesita conexión ni instalación.
- **Windows:** `EntrenadorA2-Windows.zip`. Descomprime y abre el `.exe`, no se instala. No está firmado: si SmartScreen avisa, «Más información» y «Ejecutar de todas formas».
- **Mac:** `EntrenadorA2-Mac.dmg`, para Apple Silicon e Intel con macOS 13 o posterior. Ábrelo y arrastra la app a Aplicaciones. No está certificada por Apple, así que macOS la bloquea la primera vez: intenta abrirla, ve a Ajustes del Sistema > Privacidad y seguridad y pulsa «Abrir igualmente».
- **Linux:** el `.AppImage`. Dale permiso de ejecución y ábrelo.

El progreso se guarda en tu navegador o en tu equipo. No se envía a ningún sitio.

## Qué incluye

- **133 preguntas en 3 materias**, con explicación y referencia. De ellas, 15 cambian de datos cada vez.
- **Simulacros:** 30 preguntas en 30 minutos. Se aprueba con el 75 %: 23 de 30.
- **Repaso de fallos:** una pregunta fallada vuelve hasta que la aciertas dos veces seguidas.
- **Teclado:** `A`-`D` o `1`-`4` para responder, flechas para moverte.

## Sin confirmar

- AESA no publica cómo reparte las preguntas entre materias. Aquí van 10 de cada una.
- El examen puede incluir normativa de la categoría abierta. Para repasarla, usa el [Entrenador A1/A3](https://github.com/Dabelu/EntrenadorA1A3).
- La revalidación conjunta de A1/A3 y A2 tiene otro formato (35 preguntas) y aquí no está.

## Fuentes

- [AESA, formación en categoría abierta](https://www.seguridadaerea.gob.es/es/ambitos/drones/formacion-de-pilotos-a-distancia-de-uas-drones/formacion-de-pilotos-uas-drones-en-categoria-rabiertar)
- [AESA, guía de inscripción al examen A2](https://www.seguridadaerea.gob.es/sites/default/files/FOR-UAS-P01-GU02_Ed.07_Guia.inscripcion.examen.piloto.A2.pdf)
- [Reglamento (UE) 2019/947](https://eur-lex.europa.eu/legal-content/ES/TXT/?uri=CELEX:02019R0947-20250501)
- [Real Decreto 517/2024](https://www.boe.es/buscar/act.php?id=BOE-A-2024-11377)

## Otros exámenes

- [Entrenador A1/A3](https://github.com/Dabelu/EntrenadorA1A3)
- [Entrenador Radiofonista](https://github.com/Dabelu/EntrenadorRadiofonista)
- [Entrenador STS](https://github.com/Dabelu/EntrenadorSTS)

## Corregir o añadir preguntas

Están en `src/bank1.js` (materia 1) y `src/bank2.js` (2 y 3), una por línea. Las que cambian de datos están en `src/app.js`. No cambies el `id` de una pregunta existente: el progreso guardado depende de él.

```sh
npm install
npm test                    # genera EntrenadorA2.html y lo prueba (necesita Chrome)
cd desktop && npm install
npm run dist                # programas de Windows y Linux en dist-desktop/
npm run dist:mac            # DMG de Mac, solo desde un Mac
```

## Licencia

Código y preguntas: © 2026 Dabelu, [todos los derechos reservados](LICENSE). Puedes descargar la app y usarla gratis para uso personal. Tipografía B612: [SIL Open Font License 1.1](fonts/OFL.txt).
