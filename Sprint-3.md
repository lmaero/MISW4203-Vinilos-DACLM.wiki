Sprint 3

## Reuniones

### Semana 7

- Lunes 21/11/2022
![Screenshot from 2022-11-13 18-04-00](https://user-images.githubusercontent.com/60992168/201549549-d7b0edc0-3539-4c0c-a029-725b89e2e2a7.png)

- Viernes 25/11/2022
![Screenshot from 2022-11-25 19-17-40](https://user-images.githubusercontent.com/60992168/204193223-fc852043-b271-4d64-aad6-6d03c36aaf79.png)

### Semana 8

- Jueves 01/12/2022
![Screenshot from 2022-12-01 22-48-29](https://user-images.githubusercontent.com/60992168/205524158-a2f72afd-8750-44d7-8db6-fd84d9bf7b44.png)

- Domingo 04/12/2022
![Screenshot from 2022-12-04 18-52-05](https://user-images.githubusercontent.com/60992168/205524162-11724b13-57d4-4115-a27b-72a7ef9fcaa0.png)

## Arquitectura del sistema

### Diagrama de clases
![ClassDiagram](https://user-images.githubusercontent.com/60992168/205462338-70e8138a-4a3c-4441-97be-b7f814b67c0c.jpg)

### Diagrama de componentes
![ComponentsDiagram](https://user-images.githubusercontent.com/60992168/205462340-75cae2ce-7306-4d4a-8f97-4e12d70bf716.jpg)

### Diagrama de paquetes
![PackagesDiagram](https://user-images.githubusercontent.com/60992168/205462346-ae35d2bd-bc27-40f3-a9ed-76756b134c1f.jpg)

### Diagrama de despliegue
![DeploymentDiagram](https://user-images.githubusercontent.com/60992168/205462349-a822f5f1-5dc8-44e7-afd0-63deec01bf5c.jpg)

### Diagrama de contexto
![ContextDiagram](https://user-images.githubusercontent.com/60992168/205462354-99ea650d-3e4b-4fc0-822f-03db59b18d94.jpg)

## Estrategia de pruebas

Se adjunta documento en PDF de la estrategia de pruebas:

[EstrategiaPruebas S3.pdf](https://github.com/lmaero/MISW4203-Vinilos-DACLM/files/10149680/EstrategiaPruebas.S3.pdf)

## Micro-optimizations
Un total de 50 advertencias y 1 advertencia débil fueron solucionadas. Se evidencia el uso de LINT antes y después de las correcciones en las siguientes imágenes

### LINT antes de Micro-optimizaciones
![image](https://user-images.githubusercontent.com/60992168/205454696-4a45051a-6c1a-4d3a-9631-b842b4ce9fe5.png)

### LINT después de Micro-optimizaciones
![image](https://user-images.githubusercontent.com/60992168/205454771-0e310616-f121-4e1f-89db-4ce2e55238c7.png)

En relación con la optimización faltante que arrojó la Inspección de código de Android Studio, y que esta relacionada con mejorar la performance de la aplicación realizando mejoras en el código, se trató de solucionar dicha advertencia, implementando un tema base para la aplicación, pero los componentes **Material Card View** tomaron el color de dicho tema, aún así cambiando las propiedad _app:cardBackgroundColor_, que según documentación, es el parámetro que edita el color de un componente Material Card View en particular.
Esto se puede demostrar en la siguiente imagen:
![Screenshot 2022-11-20 at 20 33 29](https://user-images.githubusercontent.com/98992754/202933257-f0ba2c63-5d74-4fef-971c-417d10b1a4f5.png)

## Detalle de las micro-optimizaciones

### Extraer las cadenas de caracteres fijas
![image](https://user-images.githubusercontent.com/60992168/205454905-dd072839-a901-48ed-a160-7859c489c8b6.png)
![image](https://user-images.githubusercontent.com/60992168/205454949-be729bf2-7451-4f31-bbf4-8089c49e268a.png)

#### Optimización de importaciones y eliminación de recursos innecesarios
![image](https://user-images.githubusercontent.com/60992168/205454977-daf54d96-cd4b-4692-8f3a-d25f80ccaa85.png)
![image](https://user-images.githubusercontent.com/60992168/205455003-e52c5426-d44a-406f-a3f6-c3e3c659936c.png)
![image](https://user-images.githubusercontent.com/60992168/205455009-0d9b57e4-4fb8-475c-b53d-0e2ca4f43e49.png)

#### Remover los tipos explícitos no necesarios
![image](https://user-images.githubusercontent.com/60992168/205455035-802a26ba-3bea-4096-9f07-5f08f53fb932.png)

#### Hacer privados los atributos internos de clases
![image](https://user-images.githubusercontent.com/60992168/205455062-0d2595a8-d356-439d-acc5-d559ea763273.png)

#### Remover los punto y coma redundantes
![image](https://user-images.githubusercontent.com/60992168/205455081-c5d14e25-8e33-4f7f-a3b2-eb21338e7d49.png)

#### Remover métodos innecesarios
![image](https://user-images.githubusercontent.com/60992168/205455103-2a483a80-f8c8-4969-94b6-d585522d44a7.png)

## Profiler

### Análisis de desempeño
Una vez ejecutadas las micro-optimizaciones detectadas por el LINT de Android Studio, y realizada la optimización de los ciclos de obtención de información desde la API, fue posible evidenciar la siguiente comparativa de uso de recursos:

|Recurso|Antes|Después|
|--|--|--|
|CPU (pico máximo aplicación)|13%|9%|
|Número de hilos|31|44|
|RAM (total en ejecución)|126 MB|119.9 MB|
|Energía|Estable|Estable|

Como se evidencia en la tabla comparativa, el mayor beneficio de las micro-optimizaciones es la disminución de la carga de trabajo del CPU, lo que podría derivar en un menor consumo de energía, sin embargo, no es fácilmente apreciable en los análisis realizados.

En cuanto al consumo de memoria, se visualiza prácticamente estable con una variación de apenas el 5.0%.  Se usaron las mismas optimizaciones del Sprint 2.

### Antes de Micro-optimizaciones
#### Video

https://user-images.githubusercontent.com/60992168/205456131-49a07d36-bab2-4808-ae85-2d2a6d68e0fe.mp4

#### CPU
![Screenshot from 2022-12-03 13-11-44](https://user-images.githubusercontent.com/60992168/205456146-e6889db8-4108-4303-b0a9-d24368ead649.png)

#### RAM
![Screenshot from 2022-12-03 13-12-02](https://user-images.githubusercontent.com/60992168/205456147-ecf3bc2f-5ba5-4456-9796-fc44dac98b02.png)

#### Energy
![Screenshot from 2022-12-03 13-12-34](https://user-images.githubusercontent.com/60992168/205456153-68585072-c4a7-4be6-a194-9f1475481200.png)

#### CPU (Dispositivo físico Motorola G9 Power)
![20221204_Moto_Pre_CPU](https://user-images.githubusercontent.com/98667174/205532119-a8916372-09e1-418c-93ce-a34591b11519.png)

#### RAM (Dispositivo físico Motorola G9 Power)
![20221204_Pre_Moto_RAM](https://user-images.githubusercontent.com/98667174/205532134-d33944c3-1e09-4196-8c05-1ee0de95bffa.png)

#### Energy (Dispositivo físico Motorola G9 Power)
![20221204_Pre_Moto_Energy](https://user-images.githubusercontent.com/98667174/205532148-64f717b2-7e57-47de-a6d9-05d4377640b1.png)


#### CPU (Dispositivo físico Samsung Galaxy Note 10)
![20221204_Pre_Samsung_CPU](https://user-images.githubusercontent.com/98667174/205532178-a8c00495-d5c9-4fe7-8ed3-23b21cbbbd3c.png)

#### RAM (Dispositivo físico Samsung Galaxy Note 10)
![20221204_Pre_Samsung_RAM](https://user-images.githubusercontent.com/98667174/205532188-c774048d-725c-4227-b816-3d220c923121.png)

#### Energy (Dispositivo físico Samsung Galaxy Note 10)
![20221204_Pre_Samsung_Energy](https://user-images.githubusercontent.com/98667174/205532195-28eb82bc-c814-423f-9243-75f63b2d6ace.png)


#### CPU (Dispositivo físico Samsung SM-A305G)
<img width="918" alt="Screenshot 2022-12-04 at 22 46 59" src="https://user-images.githubusercontent.com/98992754/205538319-90e584bb-7288-4bd3-a65a-a034cecc508a.png">


#### RAM (Dispositivo físico Samsung SM-A305G)
<img width="783" alt="Screenshot 2022-12-04 at 22 47 17" src="https://user-images.githubusercontent.com/98992754/205538332-092528cc-80c5-4283-a615-7e447538a4e5.png">


#### Energy (Dispositivo físico Samsung SM-A305G)
<img width="1200" alt="Screenshot 2022-12-04 at 22 47 29" src="https://user-images.githubusercontent.com/98992754/205538351-810e42f6-fd56-4983-8bdb-7e4bc8a68de0.png">


### Después de Micro-optimizaciones
#### Video

https://user-images.githubusercontent.com/60992168/205456194-d030c645-54ae-4bcd-9779-c23d83688f07.mp4

#### CPU
![Screenshot from 2022-12-03 13-19-25](https://user-images.githubusercontent.com/60992168/205456214-a5ce13ac-6b77-457d-a577-edac874548df.png)

#### RAM
![Screenshot from 2022-12-03 13-19-49](https://user-images.githubusercontent.com/60992168/205456215-9ee511ec-8e7d-47db-a1ad-b6eaccb1d412.png)

#### ENERGY
![Screenshot from 2022-12-03 13-19-57](https://user-images.githubusercontent.com/60992168/205456218-700be51b-65b5-4f02-9d7e-8b4b4c401add.png)

#### CPU (Dispositivo físico Motorola G9 Power)
![20221202_After_Moto_CPU](https://user-images.githubusercontent.com/98667174/205533692-7bc54a40-ba89-4d62-b5d2-c2f70127dbca.png)

#### RAM (Dispositivo físico Motorola G9 Power)
![20221202_After_Moto_RAM](https://user-images.githubusercontent.com/98667174/205533700-9097ec39-6ff6-43d0-8b0e-04cc6fd2082e.png)

#### Energy (Dispositivo físico Motorola G9 Power)
![20221202_After_Moto_Energy](https://user-images.githubusercontent.com/98667174/205533707-73b791d8-7cbc-4c99-a0b3-2125bccd2bca.png)

#### CPU (Dispositivo físico Samsung Galaxy Note 10)
![20221202_After_Samsung_CPU](https://user-images.githubusercontent.com/98667174/205533735-462faf66-dc87-4b52-a82a-b1df53bda122.png)

#### RAM (Dispositivo físico Samsung Galaxy Note 10)
![20221202_After_Samsung_RAM](https://user-images.githubusercontent.com/98667174/205533746-4579cc08-139d-4697-a9d9-d0490dd0336d.png)

#### Energy (Dispositivo físico Samsung Galaxy Note 10)
![20221202_After_Samsung_Energy](https://user-images.githubusercontent.com/98667174/205533760-def5c0db-9c54-4db5-b479-b13682b152c9.png)


#### CPU (Dispositivo físico Samsung SM-A305G)
![Screenshot 2022-12-03 at 21 59 43](https://user-images.githubusercontent.com/98992754/205538509-4ba37e00-d431-465f-b47a-3db69aacdc92.png)


#### RAM (Dispositivo físico Samsung SM-A305G)
![Screenshot 2022-12-03 at 22 00 12](https://user-images.githubusercontent.com/98992754/205538519-1ebc1233-c576-46fd-b3a4-2cd6b161b0f3.png)


#### Energy (Dispositivo físico Samsung SM-A305G)
![Screenshot 2022-11-20 at 19 49 35](https://user-images.githubusercontent.com/98992754/202930841-194093d3-7fbc-4b9d-9f90-a9d8a73b6c16.png)

## Tests

### Firebase TestLab

Un total de 3 dispositivos fueron probados en Firebase, tal cómo se muestra a continuación:

![image](https://user-images.githubusercontent.com/60992168/205453611-ed846eff-33db-4ffb-91a9-78dd71100436.png)

* Pixel, API Level 25

![image](https://user-images.githubusercontent.com/60992168/205453716-77c950f1-43a8-4080-aa29-7c569caf84c0.png)

* COR-L29, API Level 27

![image](https://user-images.githubusercontent.com/60992168/205453744-44e07ba7-9a81-40d9-8031-5fe24778ffd3.png)

* Pixel 5, API Level 30

![image](https://user-images.githubusercontent.com/60992168/205453755-c350a6df-bd23-4861-a167-c0bf981cdad5.png)

#### Videos

* Robo test, Pixel, API Level 25

https://user-images.githubusercontent.com/60992168/205453893-af345768-94ba-41ab-a007-66271f8ee68b.mp4

* COR-L29, API Level 27

https://user-images.githubusercontent.com/60992168/205453981-dbb79a0a-6df8-4426-b83d-e69a905796a5.mp4

* Pixel 5, API Level 30

https://user-images.githubusercontent.com/60992168/205453918-8379a776-af56-4ce9-9ee0-aaf01e338b7a.mp4

### Robo test, Pixel, API Level 25

#### Robo tab
![image](https://user-images.githubusercontent.com/60992168/205454023-56f08aa5-b465-4176-83fb-abc96f46703b.png)

#### Screenshots tab
![image](https://user-images.githubusercontent.com/60992168/205454045-2862f590-6ded-408e-9c46-dcd037fcda4d.png)

#### Videos tab
![image](https://user-images.githubusercontent.com/60992168/205454060-9b136327-13f5-4ae3-9e4a-2f7d2cbf6c79.png)

#### Performance tab
![image](https://user-images.githubusercontent.com/60992168/205454075-a45a859c-77b8-4cf0-ba4d-0958e5be0917.png)
![image](https://user-images.githubusercontent.com/60992168/205454089-d89a170c-7c4e-4fde-bbd3-7fdc9688cc29.png)

#### Accesibility tab
![image](https://user-images.githubusercontent.com/60992168/205454119-9d6f793d-c038-4076-a7d4-c058555c12a6.png)

### COR-L29, API Level 27

#### Robo tab
![image](https://user-images.githubusercontent.com/60992168/205454188-7077276d-c0e2-491b-84a9-04eaeacbdcdd.png)

#### Screenshots tab
![image](https://user-images.githubusercontent.com/60992168/205454202-300960ae-4764-405c-b57b-9a9ca23b861d.png)

#### Videos tab
![image](https://user-images.githubusercontent.com/60992168/205454211-9ea92095-e5f2-4494-bfa4-9a5e8af82856.png)

#### Performance tab
![image](https://user-images.githubusercontent.com/60992168/205454223-fdaa78cf-24d4-4bbc-bf60-0f1bb25e040c.png)
![image](https://user-images.githubusercontent.com/60992168/205454233-5d8a66a0-2d88-4dc3-ba5a-aff0c2d2bd89.png)

#### Accesibility tab
![image](https://user-images.githubusercontent.com/60992168/205454247-17802d1f-9b67-43a5-a861-306f32237c4a.png)


### Pixel 5, API Level 30

#### Robo tab
![image](https://user-images.githubusercontent.com/60992168/205454284-e5eb9b3b-a9dc-43cc-a6ec-19e40d380194.png)

#### Screenshots tab
![image](https://user-images.githubusercontent.com/60992168/205454289-6d563231-f61b-46f6-9eb0-615bf9270939.png)

#### Videos tab
![image](https://user-images.githubusercontent.com/60992168/205454296-4a1ee1cb-e44b-48c9-baed-13b46a73f104.png)

#### Performance tab
![image](https://user-images.githubusercontent.com/60992168/205454302-cee3b149-5451-49ea-b478-d6cee922e39c.png)
![image](https://user-images.githubusercontent.com/60992168/205454312-20a10c1e-db8e-4ada-8a40-c0d1595d0e22.png)

#### Accesibility tab
![image](https://user-images.githubusercontent.com/60992168/205454354-3c8fe786-b978-4e84-8605-7075c6b4ceaa.png)

## Análisis de Accesibilidad

### Accesibility Scanner

#### Hallazgos

Se instaló un emulador de Android dispositivo Pixel 4 con API 24 que incluía por defecto la aplicación PlayStore, lo cuál posibilitó descargar e instalar la aplicación Accesibility Scanner de Google LLC, tal cómo se muestra en la imagen a continuación:

<img src="https://user-images.githubusercontent.com/60992168/205200198-c5b3d57c-1979-4519-b937-3fe9cf304293.png" width="250px" />

Se realizó un análisis de cada una de las interfaces de navegación provistas por la aplicación, con los siguientes hallazgos:

* En la vista principal de la aplicación (Listado de Álbumes) se evidenciaron varias inconsistencias relacionadas con el contraste entre el fondo de los album-items y el texto gris usado para el nombre del artista y el año de lanzamiento del álbum. El color gris usado para estos textos es #868585 con un fondo #FFFFFF, que proveen un contraste de 3.67:1 como se muestra en la última imagen.

<img src="https://user-images.githubusercontent.com/60992168/205200482-fb527191-37de-4b8d-a0cb-4f709936fc1a.png" width="250px" />
<img src="https://user-images.githubusercontent.com/60992168/205200944-84d57492-cbce-44f8-8b24-13d02196f43e.png" width="250px" />
<img src="https://user-images.githubusercontent.com/60992168/205201589-f25bca28-946c-4589-8e3f-f585ee0b2d1c.png" />

* Nuevamente en la vista principal (Listado Álbumes) el contraste de la imagen por defecto (placeholder) para cuando la imagen del álbum no puede ser descargada; es insuficiente, el color gris usado es #A9A9AC y el de fondo es #FFFFFF, que proveen un contraste de 2.34:1 como se evidencia en la última imagen.

<img src="https://user-images.githubusercontent.com/60992168/205200699-83f9cc3e-9e1d-4b28-a446-7934f3f1f085.png" width="250px" />
<img src="https://user-images.githubusercontent.com/60992168/205201172-919457b2-4abe-4bc1-864b-fac257ae957b.png" />
<img src="https://user-images.githubusercontent.com/60992168/205201312-829e7cae-a3b7-4efc-baca-62a4b5b7cc92.png" />

* Las interfaces de detalle del álbum, lista de coleccionistas y detalle de coleccionista no presentan sugerencias de accesibilidad.
<img src="https://user-images.githubusercontent.com/60992168/205201120-d981b6f4-e434-4d42-bb23-1413a6a6c481.png" width="250px" />

* La interfaz que muestra el detalle del artista presenta el mismo inconveniente de insuficiencia de contraste:
<img src="https://user-images.githubusercontent.com/60992168/205201723-a62bb5f2-c998-4a9a-a73d-2d577f1fa758.png" width="250px" />

Múltiples hallazgos fueron identificados en la HU09 relacionada con la funcionalidad de comentar álbumes existentes.

* Vista general del fragmento comentarios
<img src="https://user-images.githubusercontent.com/60992168/205452443-078270b1-7d2f-4c33-b964-a297448d14ee.png" width="250px" />

* Label del usuario (Contraste)
<img src="https://user-images.githubusercontent.com/60992168/205452492-3648b577-3d9d-4d66-b569-59455c88ce22.png" width="250px" />

* Lista desplegable (Tamaño de los elementos)
<img src="https://user-images.githubusercontent.com/60992168/205452510-19fdb72d-1000-4f30-b81e-ca21a5c1c87c.png" width="250px" />

* Label del rating (Contraste)
<img src="https://user-images.githubusercontent.com/60992168/205452556-845547e0-3738-4ee0-853a-34114064d88a.png" width="250px" />

* Valores del rating (Contraste)
<img src="https://user-images.githubusercontent.com/60992168/205452574-1ecdf6c6-331d-45f0-a08c-639115a5311a.png" width="250px" />

* Botón principal (Contraste)
<img src="https://user-images.githubusercontent.com/60992168/205452592-f72efc7e-ad1c-47b9-9731-1e8842b21d51.png" width="250px" />

* Caja de ingreso de texto de revisión (Label)
<img src="https://user-images.githubusercontent.com/60992168/205452623-14d3825f-83d1-4771-80e1-78b5e6a11400.png" width="250px" />

#### Soluciones

Dado que los hallazgos están relacionados con el contraste entre elementos, se realiza el cambio de colores con menor luminosidad, a fin de aumentar el contraste como se evidencia a continuación, en donde se usa el color #707070 en reemplazo del #868585 de los textos y el #A9A9AC del placeholder de imagen no obtenida, permitiendo elevar el contrast ratio a 4.95:1

<img src="https://user-images.githubusercontent.com/60992168/205202109-bfd2500d-af6e-4516-9d31-bab936f75d55.png" />
<img src="https://user-images.githubusercontent.com/60992168/205202235-13fd9c96-c0cc-415b-a363-9c3171556e9e.png" />

Para los hallazgos de la HU09, el resultado final tras solucionar los aspectos mencionados previamente; se muestra en la siguiente imagen:

<img src="https://user-images.githubusercontent.com/60992168/205452662-91f1b1e0-4ea4-4789-bcc1-03a79d2fc473.png" width="250px" />


#### Evidencia (Videos)

1. Antes

https://user-images.githubusercontent.com/60992168/205202410-b65d908d-c13b-4652-88f8-6d3adda5c060.mp4

2. Después

https://user-images.githubusercontent.com/60992168/205202417-e952c466-86da-482f-8521-77b78d9a861f.mp4


### Navegación Talkback
Se hizo la activación de la herramienta de accesibilidad Talkback reproduciendo la navegación en los dos modos disponibles. Inicialmente gracias a la exploración táctil, evidenciamos que el atributo contentDescription de las imágenes reproducía el mismo contenido audible que el título de los álbumes y de los artistas, lo cual claramente no es muy amigable con un usuario que use este tipo de navegación, por lo tanto, se modificaron los contentDescription para que la navegación y la reproducción del texto tuviera mayor coherencia. Se usó el método de navegación lineal para comprobar los cambios realizados.

1. Navegación por exploración táctil (antes)

https://user-images.githubusercontent.com/60992168/205209733-2fa6ca42-4004-4b85-b78c-ff58c226df5c.mp4

2. Navegación lineal (después)

https://user-images.githubusercontent.com/60992168/205209372-ab2715e8-a0fd-48d0-a4b0-490bfa55f338.mp4

### Android Studio Lint
No fueron evidenciados nuevos problemas de accesibilidad, estos se habían corregido producto de las micro-optimizaciones ejecutadas en el Sprint 2. Se adjunta evidencia.

<img src="https://user-images.githubusercontent.com/60992168/205210218-1b44a7cf-425b-4af1-93b2-438532ae6b6d.png" />

### Retrospectiva Sprint 3

<img width="877" alt="Retrospectiva S3" src="https://user-images.githubusercontent.com/26640034/205522257-3154f7fc-2c8b-41a7-af5f-70e77e3b6248.png">


### Estimación de HU's y velocidad de iteración

Con base en las reuniones de equipo para la estimación de las historias de usuario asociadas al sprint 2, llegamos a la siguiente asignación de puntos de historia (Cabe destacar que para la estimación y asignación de puntos, utilizamos la sucesión de Fibonacci).

* HU07 - Crear un álbum  8 Puntos
* HU09 - Comentar un álbum 13 Puntos


En el siguiente archivo se encuentra el cálculo de la velocidad de equipo para esta iteración: 
[Velocidad.equipo.iteracion.3.xlsx](https://github.com/lmaero/MISW4203-Vinilos-DACLM/files/10149725/Velocidad.equipo.iteracion.3.xlsx)


### Reflexión de la velocidad

A continuación se presenta la gráfica de velocidad de estimación de las HU correspondientes a la iteración 3, donde se contraste la ejecución estimada y la ejecución real en el transcurso de las dos semanas:

<img width="363" alt="Gráfica" src="https://user-images.githubusercontent.com/26640034/205522065-c755c988-95d1-4abc-9f71-095278cbcd82.png">
<img width="275" alt="Tabla" src="https://user-images.githubusercontent.com/26640034/205521892-5f55960b-838a-4d68-865d-23f9c4cc99c7.png">


Por último, se puede apreciar en la tabla de datos que los tiempos estimados fueron certeros y acordes con los trabajado. Es importante mencionar que según lo mostrado en la retrospectivas, algunas actividades se finalizaron en el último lapso de la iteración, pero se terminaron las HU en los tiempos establecidos. En el burndown chart se muestra la distribución real del tiempo de ejecución para cada día versus lo estimado. 

