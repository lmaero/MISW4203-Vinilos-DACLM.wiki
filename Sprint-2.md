## Reuniones

### Semana 5

- Lunes 07/11/2022
![Screenshot from 2022-11-13 18-04-00](https://user-images.githubusercontent.com/60992168/201549549-d7b0edc0-3539-4c0c-a029-725b89e2e2a7.png)

- Jueves 10/11/2022
![Screenshot from 2022-11-13 18-10-38](https://user-images.githubusercontent.com/60992168/201549553-0938c166-a4ff-48bf-8449-08bf63f66869.png)

### Semana 6

- Miércoles 16/11/2022
![Screenshot from 2022-11-16 19-08-05](https://user-images.githubusercontent.com/60992168/202829051-c267acc5-28eb-45c4-b520-10656adab433.png)

- Domingo 20/11/2022
![Screenshot from 2022-11-20 12-41-51](https://user-images.githubusercontent.com/60992168/202925801-6235306a-ffc1-4cd8-bf68-0f196f101ef0.png)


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

[Estrategia de pruebas Sprint 2.pdf](https://github.com/lmaero/MISW4203-Vinilos-DACLM/files/10051067/Estrategia.de.pruebas.Sprint.2.pdf)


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

#### Video

https://user-images.githubusercontent.com/60992168/202913314-b8d043c7-1e0d-44d4-be17-d304cd5432ff.mp4

![tab-videos](https://user-images.githubusercontent.com/60992168/202913328-f5d3493c-41b5-43ab-8d5a-a1305a76e965.png)

#### Screenshots
![tab-screenshots](https://user-images.githubusercontent.com/60992168/202913344-84b3b533-9198-45c7-a70a-e28bcc71a156.png)

#### Robo tab
![tab-robo](https://user-images.githubusercontent.com/60992168/202913360-b894d0a9-967a-437c-938e-7d5ffcfa635a.png)

#### Artifacts Output Sitemap
![artifacts_output_sitemap](https://user-images.githubusercontent.com/60992168/202913384-acdbec4b-9fbe-4422-8d61-5bd2c12b00c7.png)

#### Performance tab
![tab-performance-1](https://user-images.githubusercontent.com/60992168/202913397-03cdb4e3-4762-4ef9-8794-2d1b13cf189e.png)
![tab-performance-2](https://user-images.githubusercontent.com/60992168/202913404-6713c0ce-7aed-4cea-a118-73147efe0301.png)

#### Logs tab
![tab-log](https://user-images.githubusercontent.com/60992168/202913410-5a1ede11-062c-41e3-8ba7-7144922a679b.png)
[tab-log.txt](https://github.com/lmaero/MISW4203-Vinilos-DACLM/files/10050152/tab-log.txt)

#### Accesibility tab
![tab-accesibility-1](https://user-images.githubusercontent.com/60992168/202913426-f817c4c1-127e-44b2-a963-b9e32d32c359.png)
![tab-accesibility-2](https://user-images.githubusercontent.com/60992168/202913430-08088828-b7d1-44d1-a6f1-1c022061b02b.png)
![tab-accesibility-3](https://user-images.githubusercontent.com/60992168/202913435-b649ceb4-baeb-44ca-8b15-6abb5ca8f1cc.png)

### Retrospectiva Sprint 2

![Screen Shot 2022-11-27 at 20 52 34](https://user-images.githubusercontent.com/98667174/204181366-69401190-1782-4a3e-9357-44be2804ae86.png)

### Estimación de HU's y velocidad de iteración

Con base en las reuniones de equipo para la estimación de las historias de usuario asociadas al sprint 2, llegamos a la siguiente asignación de puntos de historia (Cabe destacar que para la estimación y asignación de puntos, utilizamos la sucesión de Fibonacci).

* HU02 - Consultar la información detallada de un álbum 8 Puntos
* HU04 - Consultar la información detallada de un artista 8 Puntos
* HU05 - Consultar el listado de coleccionistas 5 Puntos
* HU06 - Consultar la información detallada de un coleccionista   8 Puntos

En el siguiente archivo se encuentra el cálculo de la velocidad de equipo para esta iteración: 
[Velocidad.equipo.iteracion.2.xlsx](https://github.com/lmaero/MISW4203-Vinilos-DACLM/files/10100103/Velocidad.equipo.iteracion.2.xlsx)

### Reflexión de la velocidad

A continuación se presenta la gráfica de velocidad de estimación de las HU correspondientes a la iteración 2, donde se contraste la ejecución estimada y la ejecución real en el transcurso de las dos semanas:

![Screen Shot 2022-11-27 at 21 17 47](https://user-images.githubusercontent.com/98667174/204183938-580aab74-61aa-4468-b04a-5dc4da4943d2.png)
![Screen Shot 2022-11-27 at 21 17 53](https://user-images.githubusercontent.com/98667174/204183952-0e11a4eb-5f8d-4c32-aec1-f35a367735f5.png)

Por último, se puede apreciar en la tabla de datos que los tiempos estimados fueron certeros y acordes con los trabajado. Es importante mencionar que según lo mostrado en la retrospectivas, algunas actividades se finalizaron en el último lapso de la iteración, pero se terminaron las HU en los tiempos establecidos. En el burndown chart se muestra la distribución real del tiempo de ejecución para cada día versus lo estimado. 

