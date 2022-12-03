Sprint 3

## Reuniones

### Semana 7

- Lunes 21/11/2022
![Screenshot from 2022-11-13 18-04-00](https://user-images.githubusercontent.com/60992168/201549549-d7b0edc0-3539-4c0c-a029-725b89e2e2a7.png)

- Viernes 25/11/2022
![Screenshot from 2022-11-25 19-17-40](https://user-images.githubusercontent.com/60992168/204193223-fc852043-b271-4d64-aad6-6d03c36aaf79.png)

## Arquitectura del sistema

### Diagrama de clases
![ClassDiagram](https://user-images.githubusercontent.com/60992168/202925734-61d8e5f4-5a10-4352-bc06-8297e5ba4331.jpg)

### Diagrama de componentes
![ComponentsDiagram](https://user-images.githubusercontent.com/60992168/202925742-25798479-10c2-435c-b702-05bef5c4ea8d.jpg)

### Diagrama de paquetes
![PackagesDiagram](https://user-images.githubusercontent.com/60992168/202925746-b1413482-193c-43b9-9232-d280489cfa03.jpg)

### Diagrama de despliegue
![DeploymentDiagram](https://user-images.githubusercontent.com/60992168/202925760-a7ada468-b2bd-428c-8bf0-8d0cf943002c.jpg)

### Diagrama de contexto
![ContextDiagram](https://user-images.githubusercontent.com/60992168/202925765-c490cd77-8153-48fa-b904-415aea825381.jpg)

## Estrategia de pruebas

Se adjunta documento en PDF de la estrategia de pruebas:



## Micro-optimizations
A total of 44 warnings, 29 weak warnings, 10 infos, and 2 typos were fixed, a step-by-step of the micro-optimizations can be found in this section.

### General overview
#### LINT before Micro-optimizations
![Screenshot from 2022-11-20 16-23-52](https://user-images.githubusercontent.com/60992168/202927199-d7bc32cd-ecda-4704-bf5f-116dd3717000.png)

#### LINT after Micro-optimizations
![Screenshot from 2022-11-20 16-29-03](https://user-images.githubusercontent.com/60992168/202927256-9aefd4df-086d-44d7-9451-f13ab9e3f3b5.png)

En relación con la optimización faltante que arrojó la Inspección de código de Android Studio, y que esta relacionada con mejorar la performance de la aplicación realizando mejoras en el código, se trató de solucionar dicha advertencia, implementando un tema base para la aplicación, pero los componentes **Material Card View** tomaron el color de dicho tema, aún así cambiando las propiedad _app:cardBackgroundColor_, que según documentación, es el parámetro que edita el color de un componente Material Card View en particular.
Esto se puede demostrar en la siguiente imagen:
![Screenshot 2022-11-20 at 20 33 29](https://user-images.githubusercontent.com/98992754/202933257-f0ba2c63-5d74-4fef-971c-417d10b1a4f5.png)


### Micro-optimizations detail

#### Update Gradle outdated dependencies
![Screenshot from 2022-11-20 16-34-30](https://user-images.githubusercontent.com/60992168/202927345-e0378816-b323-4392-840c-0f1709bd7d02.png)

#### Extract hardcoded strings
![Screenshot from 2022-11-20 16-35-22](https://user-images.githubusercontent.com/60992168/202927374-87873aeb-6d55-4034-b2ba-450c2d2ebca3.png)
![Screenshot from 2022-11-20 16-36-12](https://user-images.githubusercontent.com/60992168/202927403-2b1efb16-20f0-42bc-904c-645aeaae3189.png)
![Screenshot from 2022-11-20 16-36-03](https://user-images.githubusercontent.com/60992168/202927407-2c3e88c3-0c54-4758-b689-55644a7e4ae6.png)
![Screenshot from 2022-11-20 16-35-59](https://user-images.githubusercontent.com/60992168/202927409-5e9a484d-b0ca-4fe4-8dee-d399cc7eaba8.png)
![Screenshot from 2022-11-20 16-35-55](https://user-images.githubusercontent.com/60992168/202927411-4539cbd6-edb8-49ab-a763-222c74071331.png)

#### Remove unused resources
![Screenshot from 2022-11-20 16-37-12](https://user-images.githubusercontent.com/60992168/202927446-29991f97-95d1-4a37-82cc-ca4fdf55f093.png)
![Screenshot from 2022-11-20 16-37-10](https://user-images.githubusercontent.com/60992168/202927448-cfa842ae-03e5-48cf-9d01-118e86025e2a.png)
![Screenshot from 2022-11-20 16-37-08](https://user-images.githubusercontent.com/60992168/202927449-352296bb-1932-4ea1-a745-a6a4beb482b8.png)
![Screenshot from 2022-11-20 16-37-05](https://user-images.githubusercontent.com/60992168/202927450-d04838d9-5d6e-48e2-b1cb-bad9c6cc8930.png)
![Screenshot from 2022-11-20 16-37-02](https://user-images.githubusercontent.com/60992168/202927451-8d52117c-fc5d-468e-9065-02ae396ca89c.png)

#### Remove unused explicit types
![Screenshot from 2022-11-20 16-44-45](https://user-images.githubusercontent.com/60992168/202927793-83ad37b6-8cba-42e6-aff3-75da93da2320.png)
![Screenshot from 2022-11-20 16-44-53](https://user-images.githubusercontent.com/60992168/202927809-78484f65-4ffa-44ea-94fe-36eaea46062a.png)

#### Make private internal class variables
![Screenshot from 2022-11-20 16-46-08](https://user-images.githubusercontent.com/60992168/202927845-86e03837-6fdb-452f-8eb2-66d4399dbe3c.png)

#### Remove redundant semicolons
![Screenshot from 2022-11-20 16-46-57](https://user-images.githubusercontent.com/60992168/202927872-aa16350a-7c42-4a47-b203-003cef6e0c62.png)

#### Avoid get method usage, replaced by iterators
![Screenshot from 2022-11-20 16-47-33](https://user-images.githubusercontent.com/60992168/202927903-471e5629-c5d4-4fcc-8a8f-d355e596d9f8.png)

#### Remove unneeded methods
![Screenshot from 2022-11-20 16-48-14](https://user-images.githubusercontent.com/60992168/202927954-b136ea44-08d2-4933-82ca-02d3fc3c8e39.png)

#### Modify network processing loops, avoiding creation of temporal objects
![Screenshot from 2022-11-20 16-49-14](https://user-images.githubusercontent.com/60992168/202928005-8fa5bc96-d507-435c-b980-21b0ddc92e89.png)

#### Remove notifyDataSetChanged() unneeded method
![Screenshot from 2022-11-20 16-50-26](https://user-images.githubusercontent.com/60992168/202928066-0be64ff1-db54-4e26-b2ba-b191db78b5d2.png)
![Screenshot from 2022-11-20 16-51-20](https://user-images.githubusercontent.com/60992168/202928093-2e530c49-1518-4d60-a804-3411879c324d.png)

## Profiler

### Análisis de desempeño
Una vez ejecutadas las micro-optimizaciones detectadas por el LINT de Android Studio, y realizada la optimización de los ciclos de obtención de información desde la API, fue posible evidenciar la siguiente comparativa de uso de recursos:

|Recurso|Antes|Después|
|--|--|--|
|CPU (pico máximo)|64%|46%|
|Número de hilos|47|50|
|RAM|114.5 MB|119.5 MB|
|Energía|Estable|Estable|

Como se evidencia en la tabla comparativa, el mayor beneficio de las micro-optimizaciones es la disminución de la carga de trabajo del CPU, lo que podría derivar en un menor consumo de energía, sin embargo, no es fácilmente apreciable en los análisis realizados.

En cuanto al consumo de memoria, se visualiza prácticamente estable con una variación de apenas el 4.3%. Adicionalmente para evitar Application Not Responding (ANR) errors, usamos corutinas en las llamadas a la API REST. Para optimización de uso de memoria se refactorizaron los ciclos encargados de iterar sobre el objeto respuesta de la API, optimizando la variable iteradora, creando una sola instancia del objeto y alterando su valor en cada iteración.

En las gráficas comparativas también se puede apreciar que **después de haber utilizado las corutinas para mejorar el performance** en el dispositivo (como principal objetivo es eliminar los posibles ANR), el **número de hilos incremento de 51 a 56 en el dispositivo Motororola G9 Power** y de igual forma en el dispositivo **Samgung Galaxy Note 10 pasando de 64 hilos a 71 hilos**, y en relación con el dispositivo **Samnsung SM-A305G, el número de hilos incremento de 57 a 62**, mejorando de esta forma el performance en el CPU de los dispositivos.

### Before Micro-optimizations
#### Video - Overview

https://user-images.githubusercontent.com/60992168/202914622-5898459d-45a1-4244-b9ff-3aeb310deb12.mp4

#### Video - Details

https://user-images.githubusercontent.com/60992168/202915616-74271fa7-993f-484e-a29f-bec0eb6ce154.mp4

#### CPU
![profiler-without-micro-optimizations-detail-CPU](https://user-images.githubusercontent.com/60992168/202915669-0b076972-5205-4fd0-b950-d6a69fcc5be1.png)

#### RAM
![profiler-without-micro-optimizations-RAM](https://user-images.githubusercontent.com/60992168/202915674-ece836aa-5a92-4e2e-b47b-d574804bda90.png)

#### Energy
![profiler-without-micro-optimizations-ENERGY](https://user-images.githubusercontent.com/60992168/202915685-e0543cb2-d675-4e6b-9274-2887928e2c74.png)

#### CPU (Dispositivo físico Motorola G9 Power)
![20221120_CPU_Moto_Pre](https://user-images.githubusercontent.com/98667174/202929882-0783e0a2-ae04-4662-b150-ae113daaf6a0.png)

#### RAM (Dispositivo físico Motorola G9 Power)
![20221120_RAM_Moto_Pre](https://user-images.githubusercontent.com/98667174/202929894-4defa2db-f6b7-4ea0-b8fb-4b966bd323ef.png)

#### Energy (Dispositivo físico Motorola G9 Power)
![20221120_Energy_Moto_Pre](https://user-images.githubusercontent.com/98667174/202929908-fe252c50-3b15-4c75-849a-e44345d39b22.png)

#### CPU (Dispositivo físico Samsung Galaxy Note 10)
![20221120_CPU_Samsung_Pre](https://user-images.githubusercontent.com/98667174/202929940-4e4cdae6-79f4-4331-9ec5-5d93fc0590e1.png)

#### RAM (Dispositivo físico Samsung Galaxy Note 10)
![20221120_RAM_Samgung_Pre](https://user-images.githubusercontent.com/98667174/202929957-8d74b6cf-d4d8-41eb-95d9-3ca58d7040e6.png)

#### Energy (Dispositivo físico Samsung Galaxy Note 10)
![20221120_Energy_Samgung_Pre](https://user-images.githubusercontent.com/98667174/202929969-8c847d50-2067-4366-88e4-c4f9a5082c61.png)

#### CPU (Dispositivo físico Samsung SM-A305G)
![Screenshot 2022-11-20 at 20 13 50](https://user-images.githubusercontent.com/98992754/202931799-031d77d3-4087-4581-b714-5ddff3459d7e.png)

#### RAM (Dispositivo físico Samsung SM-A305G)
![Screenshot 2022-11-20 at 20 14 18](https://user-images.githubusercontent.com/98992754/202931803-1d3ae7c7-2a0f-40af-82e0-91fc2cbae039.png)

#### Energy (Dispositivo físico Samsung SM-A305G)
![Screenshot 2022-11-20 at 20 14 41](https://user-images.githubusercontent.com/98992754/202931806-fa4783fa-f781-4cd2-8126-88b6b67d0be6.png)

### After Micro-optimizations
#### Video - Overview

https://user-images.githubusercontent.com/60992168/202914633-1717102e-62dd-497f-87a2-f0e7d53fe760.mp4

#### Video - Details

https://user-images.githubusercontent.com/60992168/202915703-be2c23e7-db33-4f5d-a55e-13e02420ad0a.mp4

#### CPU
![profiler-with-micro-optimizations-detail-CPU](https://user-images.githubusercontent.com/60992168/202915722-5620f38d-7f7b-4bf4-bd50-e6cb36f2fd2c.png)

#### RAM
![profiler-with-micro-optimizations-RAM](https://user-images.githubusercontent.com/60992168/202915736-eab13f3b-da60-4003-982a-a896b14f78c7.png)

#### ENERGY
![profiler-with-micro-optimizations-ENERGY.png](https://user-images.githubusercontent.com/60992168/202915743-7853f771-2d8f-4e91-a015-41e2098ad868.png)

#### CPU (Dispositivo físico Motorola G9 Power)
![20221120_CPU_Moto_After](https://user-images.githubusercontent.com/98667174/202930162-f12633c2-57e6-481b-bcb9-55cb76faa91c.png)

#### RAM (Dispositivo físico Motorola G9 Power)
![20221120_RAM_Moto_After](https://user-images.githubusercontent.com/98667174/202930178-8a4d3d50-6474-4857-93d8-42cbe1d1f948.png)

#### Energy (Dispositivo físico Motorola G9 Power)
![20221120_Energy_Moto_After](https://user-images.githubusercontent.com/98667174/202930191-148eae78-40bd-4138-8e43-3cea7f780ac2.png)

#### CPU (Dispositivo físico Samsung Galaxy Note 10)
![20221120_CPU_Samsung_After](https://user-images.githubusercontent.com/98667174/202930171-784d476d-8355-4e62-9845-03eef034dbcc.png)

#### RAM (Dispositivo físico Samsung Galaxy Note 10)
![20221120_RAM_Samgung_After](https://user-images.githubusercontent.com/98667174/202930184-49e8c472-c2ac-4a62-87ac-782d16d398c7.png)

#### Energy (Dispositivo físico Samsung Galaxy Note 10)
![20221120_Energy_Samgung_After](https://user-images.githubusercontent.com/98667174/202930206-75714e99-cf4a-490b-a61d-8620c4eba289.png)

#### CPU (Dispositivo físico Samsung SM-A305G)
![Screenshot 2022-11-20 at 19 48 57](https://user-images.githubusercontent.com/98992754/202930824-e06494f1-1761-45ba-bf15-5e28f4706e7f.png)

#### RAM (Dispositivo físico Samsung SM-A305G)
![Screenshot 2022-11-20 at 19 49 15](https://user-images.githubusercontent.com/98992754/202930833-eaf3ab02-8408-48cb-a959-bcd3cfe301ed.png)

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
