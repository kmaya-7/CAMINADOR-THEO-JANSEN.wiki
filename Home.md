# Oktopus_RC: Caminador tipo Theo Jansen con control inalámbrico por Wi-Fi

* **Asignatura:** Taller de Ingeniería Electrónica — UNAL, Dibujo basico
* **Integrante:** KAREN SOFIA MAYA SANTANDER

---

## Descripción

Este proyecto presenta el diseño, construcción y validación de **Oktopus_RC**, un prototipo de robot caminador inspirado en la cinemática de eslabonamientos de **Theo Jansen**, adaptado para operar mediante accionamiento eléctrico y control remoto por red Wi-Fi. A diferencia de las esculturas eólicas originales concebidas para aprovechar el viento en entornos costeros, este prototipo adapta la geometría y el ensamble mecánico a un entorno de taller donde no se cuenta con fuerza eólica, integrando modelado geométrico, cálculo/ajuste de tolerancias y control electrónico.

![Escultura caminadora tipo Strandbeest de Theo Jansen](https://www.creativosonline.org/wp-content/uploads/2018/04/strandbeest_vleugels-830x553.jpg)

*Referencia visual de escultura articulada de Theo Jansen (fuente externa).*

El sistema combina dos motorreductores, un módulo puente H **L298N** y una placa **ESP32** programada en **MicroPython** que levanta un punto de acceso Wi-Fi (`Oktopus_RC`) con una interfaz web local (`192.168.4.1`) para enviar órdenes de avance, retroceso, giro y parada. Este prototipo busca funcionar como un Producto Mínimo Viable (PMV) orientado a validar la viabilidad mecánica, eléctrica y de control, articulando el trabajo práctico con referentes globales como los Objetivos de Desarrollo Sostenible (ODS 4 y ODS 9) desde una perspectiva técnica y formativa.

---

## Prototipo Oktopus_RC

![Vista del prototipo Oktopus_RC](https://github.com/kmaya-7/CAMINADOR-THEO-JANSEN/blob/main/Evidenciaa/impresion_3D/20261216_004137.jpeg?raw=true)

![Detalle del caminador Oktopus_RC](https://github.com/kmaya-7/CAMINADOR-THEO-JANSEN/blob/main/Evidenciaa/impresion_3D/20261216_004018.jpeg?raw=true)

## Palabras clave

* Caminador Theo Jansen
* Eslabones mecánicos
* Tolerancias y modelado CAD
* ESP32
* MicroPython
* L298N
* Control Wi-Fi / Servidor web
* Prototipado rápido
* Taller de Ingeniería Electrónica
