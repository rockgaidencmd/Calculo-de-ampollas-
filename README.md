# Calculadora de ampollas

Calculadora sencilla, sin dependencias, para saber cuántas ampollas y preparaciones se necesitan para cubrir 24 horas de una infusión con bomba.

## Cómo usarla

1. Abra `index.html` en el navegador del teléfono o de la computadora.
2. Escriba los datos de la preparación: contenido y volumen de cada ampolla, cuántas ampollas van en la preparación y cuánto diluyente se agrega.
3. Escriba el flujo de la bomba en ml/h.
4. Opcional: escriba la dosis que indicó el médico (mg/h) para comparar con la que da el flujo.
5. Presione **Calcular**.

## Qué calcula

Con los datos que usted escribe:

| Resultado | Fórmula |
|---|---|
| Cantidad de medicamento por preparación | ampollas × contenido por ampolla |
| Volumen total de la preparación | ampollas × ml por ampolla + diluyente |
| Concentración | cantidad ÷ volumen total |
| Dosis por hora | concentración × flujo |
| Duración de una preparación | volumen total ÷ flujo |
| Preparaciones en 24 h | redondeo hacia arriba de (flujo × 24) ÷ volumen total |
| Ampollas para 24 h | preparaciones en 24 h × ampollas por preparación |

## Advertencias

- La calculadora **no determina dosis**. Solo hace operaciones con los números que usted ingresa.
- Verifique cada cifra con el médico y el farmacéutico antes de preparar o conectar la infusión.
- Midazolam y fentanilo son medicamentos de alto riesgo. No los prepare ni modifique el flujo sin entrenamiento y supervisión profesional.
- Revise las unidades (mg o mcg) antes de calcular. 1 mg = 1000 mcg.
- Si no está segura de un resultado, no lo use y consulte al equipo de salud.
