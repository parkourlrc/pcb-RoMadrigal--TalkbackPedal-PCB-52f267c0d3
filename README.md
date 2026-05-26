# TalkbackPedal-PCB
PCB de un pedal Talkback con una entrada de audio y dos salidas, donde se la señal de entrada cambia de salida mientras se mantiene presionado el pedal.

Este repositorio y sus contenidos fueron diseñados por:

<div align="center">

|        **Nombre**      | **Correo electrónico**|
|:---------------------------:|:---------------------:|
|   Rodrigo Madrigal Montes   |  rmadrigalmontes@gmail.com |

</div>

## Agradecimientos a  <img src="images/PCBwayLogo.png" alt="PCBWay_Logo" width="100" height="50">

El proyecto presentado fue posible gracias al valioso respaldo de **PCBWay**, a quienes extiendo mi más sincero agradecimiento. Las PCBs entregadas mostraron ser de una excelente calidad durante las pruebas realizadas, además de que el acabado es impecable, brindando exactamente el resultado que esperaba.

De igual manera agradezco al equipo encargado de la atención al cliente, los cuales están siempre disponibles para brindar el apoyo solicitado de forma rápida y asertiva. 

### Pedal ensamblado 

Una vez recibidas las placas de PCBWay, se procedió con el ensamblaje manual de todos los componentes dentro del encapsulado y la soldadura de los mismos hacia la PCB. A continuación se muestran imágenes del resultado:

<div align="center">

| ![PCB_Alone](images/img1.jpg) |
|:-----------------------------:|
|    *PCB del pedal*     |

</div>

<div align="center">

| ![PCB_Pedal](images/img2.jpg) |
|:-----------------------------:|
|    *PCB junto al pedal ensamblado*     |

</div>

<div align="center">

| ![PCB_Pedal_5](images/img5.png) |
|:-----------------------------:|
|    *Vista trasera del pedal*     |

</div>

<div align="center">

| ![PCB_Pedal_6](images/img6.png) |
|:-----------------------------:|
|    *Interruptor GROUND/LIFT del pedal*     |

</div>

<div align="center">

| ![PCB_Pedal_6](images/img3.png) |
|:-----------------------------:|
|    *Vista lateral del pedal*     |

</div>

<!--

Una vez concluido en esamblaje del pedal se realizó una prueba para verificar su correcto funcionamiento, dicha prueba se muestra a continuación:

<p align="center">
  <a href="https://youtu.be/fU8gYd2I1fY" target="_blank">
    <img src="images/GuiVid.png" alt="Demostración del pedal operativo" width="480"/>
  </a>
  <br/>
  <em>Demostración del pedal operativo</em>
</p>

-->

Recomiendo sus servicios para estudiantes, profesionales y cualquier persona interesada en manufacturar PCBs de alta calidad. Más información en [pcbway.com](https://www.pcbway.com).

## Organización y contenido de los directorios 

Este repositorio está estructurado de la siguiente manera:

```
EnvironmentalMonitor-PCB-IE0499
│
├── kicad_project/   → Archivos de diseño en KiCad
├── outputs/         → Archivos de fabricación y ensamblaje
├── images/          → Imágenes utilizadas en el README
└── README.md
```

Si se desea utilizar este diseño y manufacturarlo por medio de un fabricante se deben comprimir los archivos incluidos en la carpeta `outputs` en un archivo `.zip` y este se puede cargar en la página del fabricante para ordenar la fabricación de la PCB.

## Diseño de la PCB

Una vez simulado y definido el circuito final, se diseñó la PCB en *KiCad* con una arquitectura de **dos capas**, las cuales se distribuyen de la siguiente manera:

- **F.Cu**: Ruta de señales (Asociada a GND)
- **B.Cu**: Ruta de señales (Asociada a GND)

### Capas de la PCB

<div align="center">

| ![Capa F.Cu](images/F_Cu.png) |
|:-----------------------------:|
|    *Capa superior (F.Cu)*     |

</div>

<div align="center">

| ![Capa B.Cu](images/B_Cu.png) |
|:-----------------------------:|
|    *Capa inferior (B.Cu)*     |

</div>

Además, se agregaron zonas de serigrafía, agujeros de montaje, así como textos identificativos y el logotipo en el *silkscreen* con el nombre del proyecto y el autor. Como resultado final se muestra la PCB en el visor 3D de *KiCad*:

<div align="center">

| ![Vista 3D Frontal de la PCB](images/PCB_3D_Front.png) |
|:--:|
| *Vista 3D Frontal de la PCB en KiCad* |

</div>

<div align="center">

| ![Vista 3D Trasera de la PCB](images/PCB_3D_Back.png) |
|:--:|
| *Vista 3D Frontal de la PCB en KiCad* |

</div>

<div align="center">

| ![Vista 3D Lateral de la PCB](images/PCB_3D_Lateral.png) |
|:--:|
| *Vista 3D Lateral de la PCB en KiCad* |

</div>
