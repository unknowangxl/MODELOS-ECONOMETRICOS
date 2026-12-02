# FORMULARIO GUÍA — SIS 3540

Visor de las 10 páginas del formulario oficial **FORMULARIO SIS 3540 COMPLETO PALLY**.

## Qué hace

- Abre las páginas como imágenes PNG dentro de la HP Prime.
- Permite avanzar y retroceder entre páginas.
- Zoom con las teclas + y -.
- Desplazamiento con 4, 8, 6 y 2.
- Restablecer el ajuste con 5.
- La pantalla táctil permite arrastrar y usar gestos de zoom.

## Archivos

- `FORMULARIOGUIA.hpp`: fuente HP PPL del visor.
- Las 10 imágenes PNG se distribuyen en el paquete `Formulario_Guia_SIS3540_PNG.zip` adjunto a la entrega de esta implementación. Deben copiarse a los archivos de la aplicación **FormularioGuia** junto con `icon.png`.

## Instalación

1. En HP Connectivity Kit, crea una aplicación nueva llamada exactamente `FormularioGuia`.
2. Abre el programa de la aplicación y pega el contenido completo de `FORMULARIOGUIA.hpp`; guarda para que Connectivity Kit compile la aplicación.
3. Copia las 10 imágenes PNG del ZIP a los archivos de esa aplicación. Mantén los nombres `01_...` a `10_...` para conservar el orden.
4. Transfiere la aplicación al emulador o a la calculadora.
5. Abre `MENUPRIN` y selecciona **FORMULARIO GUÍA**.

## Controles

| Acción | Teclas |
|---|---|
| Página siguiente / anterior | Flecha derecha / izquierda |
| Acercar / alejar | + / - |
| Desplazar | 4 / 8 / 6 / 2 |
| Ajustar / centrar | 5 |
| Salir del visor | ON o ESC |

## Créditos y licencia

El visor está basado en **Gallery**, originalmente de Manuel Andrés Vélez y en la edición en español de Miguel Ángel Rivera Ospina, distribuido bajo licencia GPL-3.0. Se conserva el aviso de autoría y la licencia en el código fuente.