# Calculadora de ampollas

Calculadora sencilla, sin dependencias, para saber cuántas ampollas y preparaciones se necesitan para las horas de su turno con una bomba de infusión.

## Cómo usarla

1. Abra `index.html` en el navegador del teléfono o de la computadora.
2. Escriba el medicamento, la unidad (mg o mcg), el contenido y volumen de cada ampolla, cuántas ampollas van en la preparación y cuánto diluyente se agrega.
3. Escriba el flujo de la bomba en ml/h y las horas de su turno.
4. Presione **Calcular**.

## Qué calcula

Con los datos que usted escribe:

| Resultado | Fórmula |
|---|---|
| Volumen de cada preparación | ampollas × ml por ampolla + diluyente |
| Duración de una preparación | volumen de la preparación ÷ flujo |
| Volumen a infundir en el turno | flujo × horas del turno |
| Preparaciones necesarias en el turno | redondeo hacia arriba de (volumen del turno ÷ volumen de la preparación) |
| Ampollas necesarias para el turno | preparaciones necesarias × ampollas por preparación |

La calculadora no calcula dosis ni recomienda cantidades de medicamento.

## Advertencias

- Verifique las cifras con el farmacéutico o el médico antes de preparar o conectar la infusión.
- Revise las unidades (mg o mcg) antes de calcular. 1 mg = 1000 mcg.
- Si no está segura de un resultado, no lo use y consulte al equipo de salud.

## Instalar en el celular (PWA)

La calculadora se puede instalar como aplicación y usar sin internet después de la primera carga. Para que el celular la instale, debe abrirse desde una dirección **https**, por ejemplo con GitHub Pages:

1. En GitHub, entre a **Settings → Pages**, elija la rama `main` y la carpeta `/ (root)`, y guarde.
2. Abra la dirección que indique GitHub Pages en el navegador del celular.
3. En Android (Chrome): menú ⋮ → **Instalar aplicación** o **Agregar a la pantalla principal**.
4. En iPhone (Safari): botón de compartir → **Agregar a pantalla de inicio**.
