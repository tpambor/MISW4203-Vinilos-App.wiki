## Pruebas E2E
Id Prueba | Funcionalidad | Nombre escenario | Descripción Prueba | Tipo de prueba | Evidencia | Link incidencia
-- | -- | -- | -- | -- | -- | --
P001 | Consultar listado de álbumes - HU01 | Ver listado de albumes en la aplicación, sin internet | Si hay álbumes guardados previamente en la base de datos local, se debe mostrar el listado de álbumes en pantalla, a manera de mosaico, mostrando el nombre y la portada del album. De lo contrario debe mostrar un mensaje indicando la ausencia de álbumes. Esto tanto para un usuario Visitante, como un Coleccionista.  | Manual | [Issue corregido](https://github.com/tpambor/MISW4203-Vinilos-App/assets/17149432/e7d291f0-d455-43c7-ab79-bb24fac8f381) | [Issue](https://github.com/tpambor/MISW4203-Vinilos-App/issues/102)
P002 | Consultar listado de álbumes - HU01 | Ver listado de albumes en la aplicación, ordenados de forma ascendente. | Se debe mostrar el listado de álbumes en pantalla, a manera de mosaico, mostrando el nombre y la portada del album, ordenado de forma ascendente por el nombre. Esto tanto para un usuario Visitante, como un Coleccionista.  | Manual | [Issue Corregido](https://github.com/tpambor/MISW4203-Vinilos-App/assets/17149432/a39cdd8e-3835-442a-a3c7-ccf3c1081c85) | [Issue](https://github.com/tpambor/MISW4203-Vinilos-App/issues/100)
P003 | Consultar listado de álbumes - HU01 | Ver correctamente el listado de álbumes en la aplicación cuando la pantalla rota.  | Se debe mostrar correctamente el listado de álbumes en pantalla cuando la pantalla rota. Esto tanto para un usuario Visitante, como un Coleccionista.  | Manual | [Evidencia](https://github.com/tpambor/MISW4203-Vinilos-App/assets/17149432/7b75ec83-cc84-418c-81a7-3f922eb7fb8c) | Sin Incidencia
P004 | Consultar listado de álbumes - HU01 | Ver listado de artistas favoritas en listado de músicos y bandas | Se muestra un corazón verde en el listado de músicos y bandas para indicar que son mis artistas favoritas. | Manual| [Issue corregido](https://github.com/tpambor/MISW4203-Vinilos-App/assets/17149432/7cfc4cea-250c-4f9b-bdfb-88ed968aebd4) | [Issue](https://github.com/tpambor/MISW4203-Vinilos-App/issues/108)
P005 | Consultar detalle de álbumes - HU02 | Ver detalle de un álbum en la aplicación | Si hay álbumes guardados previamente en la base de datos local, se debe mostrar el detalle de álbum en pantalla mostrando los datos de este.  | Manual | [Evidencia](https://github.com/tpambor/MISW4203-Vinilos-App/assets/1694425/baa8b344-21a1-4075-bfda-d1bfc056f25b) | Sin Incidencia
P006 | Consultar detalle de álbumes - HU02 | Ver detalle de álbumes de la aplicación, sin internet |  Se debe mostrar un mensaje indicando "Error al actualizar los datos". Esto tanto para un usuario Visitante, como un Coleccionista. | Manual |[Evidencia](https://github.com/tpambor/MISW4203-Vinilos-App/assets/1694425/33a400f4-13e9-4e81-9e7e-da79ceaef7e8) | Sin Incidencia
P007 | Consultar listado de artistas - HU03 | Ver listado de artistas en la aplicación, sin internet | Si hay artistas (músicos o bandas) guardados previamente en la base de datos local, se debe mostrar el listado de artistas en la pantalla, mostrando fotografía + nombre artístico. De lo contrario debe mostrar un mensaje indicando la ausencia de artistas. Esto tanto para un usuario Visitante, como un Coleccionista. | Manual |[Issue corregido](https://github.com/tpambor/MISW4203-Vinilos-App/assets/17149432/bc5c5837-b53e-4fff-b622-109ded46d431) | [Issue](https://github.com/tpambor/MISW4203-Vinilos-App/issues/102)
P008 | Ver el listado de artistas - HU03 | Ver listado de artistas en la aplicación, ordenados de forma ascendente. | Se debe mostrar el listado de artistas (músicos y bandas) en pantalla, a manera de mosaico, mostrando fotografía + nombre artístico, ordenado de forma ascendente por el nombre. Esto tanto para un usuario Visitante, como un Coleccionista.  | Manual | [Evidencia](https://github.com/tpambor/MISW4203-Vinilos-App/assets/17149432/cdd3e26e-1370-4527-b145-6dbd803276d9) | Sin Incidencia
P009 | Consultar listado de artistas - HU03 | Ver listado de artistas en la aplicación cuando la pantalla rota.  | Se debe mostrar correctamente el listado de artistas (músicos y bandas) en pantalla cuando la pantalla rota. Esto tanto para un usuario Visitante, como un Coleccionista.  | Manual | [Issue corregido](https://github-production-user-asset-6210df.s3.amazonaws.com/17149432/280548484-ff97a5eb-27de-474a-b52d-f2b29bba3fa7.webm) | [Issue](https://github.com/tpambor/MISW4203-Vinilos-App/issues/110)
P010 | Consultar el listado de artistas, Músicos - HU03 | Ver listado de los músicos de la aplicación obtenidos desde la API | La app debe mostrar el listado de músicos en la pantalla, mostrando fotografía + nombre artístico. En caso de ser un usuario Coleccionista, debe poder ver el botón para agregar un músico a favoritos, en caso de ser un usuario Visitante, no debe ver dicho botón. | Automatizada | [Evidencia](https://github.com/tpambor/MISW4203-Vinilos-App/assets/17149432/cdb0b4b8-fccf-45c2-b171-d103b8ef657f) | Sin Incidencia
P011 | Consultar el listado de artistas, Bandas - HU03 | Ver listado de las bandas de la aplicación obtenidos desde la API | La app debe mostrar el listado de bandas en la pantalla, mostrando fotografía + nombre artístico. En caso de ser un usuario Coleccionista, debe poder ver el botón para agregar una banda a favoritos, en caso de ser un usuario Visitante, no debe ver dicho botón. | Automatizada | [Evidencia](https://github.com/tpambor/MISW4203-Vinilos-App/assets/17149432/bb045f06-80bf-492b-b0d8-60a6bf969d4a) | Sin Incidencia
P012 | Consultar detalle de un artista- HU04 | Ver detalle de un artista en la aplicación | Si hay artistas guardados previamente en la base de datos local, se debe mostrar el detalle de un artista en pantalla mostrando los datos de este.  | Manual | [Evidencia](https://github.com/tpambor/MISW4203-Vinilos-App/assets/1694425/4b06a791-e0e7-4dd8-8df1-3c60c0dd860f) | Sin Incidencia
P013 | Consultar detalle de un artista- HU04 | Ver detalle de un artista de la aplicación, sin internet|  Se debe mostrar un mensaje indicando "Error al actualizar los datos". Esto tanto para un usuario Visitante, como un Coleccionista. | Manual |[Evidencia](https://github.com/tpambor/MISW4203-Vinilos-App/assets/1694425/e4c49b00-3e01-49dd-8831-2cf7a131ea6f) | Sin Incidencia
P014 | Consultar detalle de una banda - HU04 | Ver detalle de una banda en la aplicación | Si hay bandas guardadas previamente en la base de datos local, se debe mostrar el detalle de una banda en pantalla mostrando los datos de este.  | Manual | [Evidencia](https://github.com/tpambor/MISW4203-Vinilos-App/assets/1694425/787afe7c-a21d-4b6e-bf87-d683fa800ef7) | Sin Incidencia
P015 | Consultar detalle de una banda- HU04 | Ver detalle de una banda de la aplicación, sin internet |  Se debe mostrar un mensaje indicando "Error al actualizar los datos". Esto tanto para un usuario Visitante, como un Coleccionista. | Manual | [Evidencia](https://github.com/tpambor/MISW4203-Vinilos-App/assets/1694425/81afa400-4955-4564-b267-eb3c910da1e7) | Sin Incidencia
P016 | Consultar detalle músico - HU04 | Ver el detalle de un músico | La app debe mostrar el detalle de un músico en la pantalla, mostrando la imagen del músico, nombre, fecha de nacimiento, descripción y álbumes. Esto tanto para un usuario Visitante, como un Coleccionista, además, si es un usuario Coleccionista, debe poder divisar los botones "Agregar" en álbumes.  | Automatizada | [Evidencia](https://github.com/tpambor/MISW4203-Vinilos-App/assets/17149432/11e51d32-83cf-4a03-8a27-43229255fb9b) | Sin Incidencia
P017 | Consultar detalle banda - HU04 | Ver el detalle de una banda | La app debe mostrar el detalle de una banda en la pantalla, mostrando la imagen del grupo, nombre, fecha de creación, descripción, integrantes y álbumes. Esto tanto para un usuario Visitante, como un Coleccionista, además, si es un usuario Coleccionista, debe poder divisar los botones "Agregar" en integrantes y álbumes.  | Automatizada | [Evidencia](https://github.com/tpambor/MISW4203-Vinilos-App/assets/17149432/8b45c367-ae03-4ed1-9dca-eb9854e2c58a) | Sin Incidencia
P018 | Consultar listado de coleccionistas - HU05 | Ver listado de los coleccionistas de la aplicación obtenidos desde la API | La app debe mostrar el listado de coleccionistas en la pantalla, mostrando el  nombre del coleccionista y nombres de sus artistas favoritos. Esto tanto para un usuario Visitante, como un Coleccionista, además, si es un usuario Coleccionista, el primer coleccionista que debe aparecer debe ser el mismo.  | Automatizada | [Evidencia](https://github.com/tpambor/MISW4203-Vinilos-App/assets/17149432/2e70a195-a9c1-4471-9b67-41c864c451b0) | Sin Incidencia
P019 | Consultar listado de coleccionistas - HU05 | Ver listado de los coleccionistas de la aplicación, sin internet | Si hay coleccionistas guardados previamente en la base de datos local, se debe mostrar el listado de coleccionistas en la pantalla, mostrando el nombre del coleccionista y nombres de sus artistas favoritos. De lo contrario debe mostrar un mensaje indicando la ausencia de coleccionistas. Esto tanto para un usuario Visitante, como un Coleccionista. | Manual | [Evidencia](https://github.com/tpambor/MISW4203-Vinilos-App/assets/17149432/c0d04c29-03b4-4d04-9b62-21e06e324049) | Sin Incidencia
P020 | Consultar listado de coleccionistas - HU05 | Ver listado de coleccionistas en la aplicación, ordenados de forma ascendente. | Se debe mostrar el listado de coleccionistas en pantalla, mostrando el nombre del coleccionista y nombres de sus artistas favoritos, ordenado de forma ascendente por el nombre. Esto tanto para un usuario Visitante, como un Coleccionista. Además, si el usuario es Coleccionista, el primer coleccionista que debe ver será el mismo, y los demás ordenados alfabéticamente. | Manual | [Issue corregido](https://github.com/tpambor/MISW4203-Vinilos-App/assets/17149432/254551bb-d69e-49db-b04e-d12218ad3f14) | [Issue](https://github.com/tpambor/MISW4203-Vinilos-App/issues/101)
P021 | Consultar listado de coleccionistas - HU05 | Ver listado de coleccionistas en la aplicación cuando la pantalla rota.  | Se debe mostrar correctamente el listado de coleccionistas en pantalla cuando la pantalla rota. Esto tanto para un usuario Visitante, como un Coleccionista.  | Manual | [Evidencia](https://github.com/tpambor/MISW4203-Vinilos-App/assets/17149432/dee2de09-2b97-4c5a-ad7a-63308490445b) | Sin Incidencia
P022 | Consultar la información detallada de coleccionista - HU06 | Ver el detalle de un coleccionista| Como usuario visitante quiero ver el detalle de un coleccionista para conocer sus gustos musicales  | Manual| [Evidencia](https://github.com/tpambor/MISW4203-Vinilos-App/assets/1694425/dc0abc57-a415-4ef8-b62c-c110b56ad96a) | Sin Incidencia
P023 | Consultar la información detallada de coleccionista - HU06 | Ver el detalle de un coleccionista| Como usuario visitante quiero ver el detalle de un coleccionista para conocer sus gustos musicales  | Automatizada| [Evidencia](https://github.com/tpambor/MISW4203-Vinilos-App/assets/1694425/50112cab-a128-41e9-aa98-431ed9c9dae4) | Sin Incidencia
P024 | Consultar la información detallada de coleccionista - HU06 | Ver el detalle de un coleccionista| Como usuario visitante quiero ver el detalle de un coleccionista para conocer sus gustos musicales  | Automatizadas| [Evidencia](https://github.com/tpambor/MISW4203-Vinilos-App/assets/1694425/cac066e4-36b5-4086-89b5-2e4b2dd31520) | Sin Incidencia
P025 | Crear un álbum - HU07 | Crear un álbum |Como coleccionista quiero agregar un álbum al listado para actualizar el catálogo  | Manual|[Evidencia](https://github.com/tpambor/MISW4203-Vinilos-App/assets/1694425/fd6826f6-b31b-46ae-aecf-a51215f6a013) | Sin Incidencia
P026 | Crear un álbum - HU07 | Crear un álbum |Como coleccionista quiero agregar un álbum al listado para actualizar el catálogo  | Automatizadas|[Evidencia](https://github.com/tpambor/MISW4203-Vinilos-App/assets/1694425/df7c28db-5ba1-4471-92a9-d960bf1bb689) | Sin Incidencia
P027 | Asociar tracks con un álbum - HU08| Poder Asociar tracks con un álbum |  Como coleccionista quiero agregar tracks a un álbum para actualizar el catálogo | Manual|  [Evidencia](https://github.com/tpambor/MISW4203-Vinilos-App/assets/1694425/6be14d53-4c57-4303-a458-a21335d33ffd) | Sin Incidencia
P028 | Asociar tracks con un álbum - HU08| Poder Asociar tracks con un álbum | Como coleccionista quiero agregar tracks a un álbum para actualizar el catálogo | Automatizadas| [Evidencia](https://github.com/tpambor/MISW4203-Vinilos-App/assets/1694425/c50ee0ad-74d0-4775-a41f-aff9076c31ac) | Sin Incidencia
P029 | Comentar un álbum - HU09 | Un coleccionista pueda comentar un album | Como coleccionista quiero comentar un álbum para dar a conocer mi opinión  | Manual| [Evidencia](https://github.com/tpambor/MISW4203-Vinilos-App/assets/1694425/ca870b59-cf20-4f29-9fc1-8e4c4a80d555) | Sin Incidencia
P030 | Comentar un álbum - HU09 | Un coleccionista pueda comentar un album| Como coleccionista quiero comentar un álbum para dar a conocer mi opinión  | Automatizadas| [Evidencia](https://github.com/tpambor/MISW4203-Vinilos-App/assets/1694425/52940242-d568-470e-a583-dbdd387d93e1) | Sin Incidencia
P031 | Agregar artistas favoritos - HU10| Un coleccionista pueda agregar un artista a favoritos| Como coleccionista quiero agregar mis artistas favoritos para que los demás usuarios conozcan mis gustos musicales  | Manual|  [Evidencia](https://github.com/tpambor/MISW4203-Vinilos-App/assets/1694425/ba5b75df-8942-455a-8749-f28dc1cf57a7) | Sin Incidencia
P032 | Agregar artistas favoritos - HU10| Un coleccionista pueda agregar un artista a favoritos| Como coleccionista quiero agregar mis artistas favoritos para que los demás usuarios conozcan mis gustos musicales  | Automatizadas| [Evidencia](https://github.com/tpambor/MISW4203-Vinilos-App/assets/1694425/b4757b70-7458-4310-ab07-ba71f1b0741c) | Sin Incidencia
P033 | Agregar músicos a una banda - HU12| Un coleccionista pueda Agregar músicos a una banda| Como coleccionista quiero agregar músicos a una banda para actualizar su información  | Manual| [Evidencia](https://github.com/tpambor/MISW4203-Vinilos-App/assets/1694425/82a7cf87-a321-4083-bbb6-26fb64408be3) | Sin Incidencia
P034 | Agregar músicos a una banda - HU12|  Un coleccionista pueda Agregar músicos a una banda| Como coleccionista quiero agregar músicos a una banda para actualizar su información | Automatizadas| [Evidencia](https://github.com/tpambor/MISW4203-Vinilos-App/assets/1694425/e6662d15-99bf-4c0a-8bf7-6590a674da4a) | Sin Incidencia
P035 | Agregar un álbum a un artista - HU15|  Un coleccionista pueda Agregar un álbum a un artista| Como coleccionista quiero agregar un álbum a un artista para actualizar su información | Manual| [Evidencia](https://github.com/tpambor/MISW4203-Vinilos-App/assets/1694425/ece4f307-f7d6-4a00-979d-1455760aef5f) | Sin Incidencia
P036 | Agregar un álbum a un artista - HU15| Un coleccionista pueda Agregar un álbum a un artista| Como coleccionista quiero agregar un álbum a un artista para actualizar su información| Automatizadas| [Evidencia](https://github.com/tpambor/MISW4203-Vinilos-App/assets/1694425/5c562706-a9d5-4a36-bc99-71ff33ecb1f5) | Sin Incidencia


### Resultados pruebas en dispositivos (Pruebas de compatibilidad)

Evidencia
- [Pixel 3a (API 34)](https://github.com/tpambor/MISW4203-Vinilos-App/assets/1379478/43cdd9cd-a49e-4e77-bf7a-20711821f791)
- [Samsung SM-G998B (API 33)](https://github.com/tpambor/MISW4203-Vinilos-App/assets/1379478/23de9123-a4e3-495a-9753-32ca2f0bad27)
- [Pixel 5 (API 29)](https://github.com/tpambor/MISW4203-Vinilos-App/assets/1379478/fc732d2f-7476-4aee-8c54-e0cd2ee0e38e)
- [5.1" WVGA Emulador (API 24)](https://github.com/tpambor/MISW4203-Vinilos-App/assets/1379478/6bf8a9b5-f9d0-4468-b313-b3b726a0fceb)

Prueba/Dispositivo | Pixel 3a (API 34) | Samsung SM-G998B (API 33) | Pixel 5 (API 29) | 5.1" WVGA Emulador (API 24)
-- | -- | -- | -- | -- |
P001 | Exitoso | Exitoso | Exitoso | Exitoso
P002 | Exitoso | Exitoso | Exitoso | Exitoso
P003 | Exitoso | Exitoso | Exitoso | Exitoso
P004 | Exitoso | Exitoso | Exitoso | Exitoso
P005 | Exitoso | Exitoso | Exitoso | Exitoso
P006 | Exitoso | Exitoso | Exitoso | Exitoso
P007 | Exitoso | Exitoso | Exitoso | Exitoso
P008 | Exitoso | Exitoso | Exitoso | Exitoso
P009 | Exitoso | Exitoso | Exitoso | Exitoso
P0010 | Exitoso | Exitoso | Exitoso | Exitoso
P0011 | Exitoso | Exitoso | Exitoso | Exitoso
P0012 | Exitoso | Exitoso | Exitoso | Exitoso
P0013 | Exitoso | Exitoso | Exitoso | Exitoso
P0014 | Exitoso | Exitoso | Exitoso | Exitoso
P0015 | Exitoso | Exitoso | Exitoso | Exitoso
P0016 | Exitoso | Exitoso | Exitoso | Exitoso
P0017 | Exitoso | Exitoso | Exitoso | Exitoso
P0018 | Exitoso | Exitoso | Exitoso | Exitoso
P0019 | Exitoso | Exitoso | Exitoso | Exitoso
P0020 | Exitoso | Exitoso | Exitoso | Exitoso
P0021 | Exitoso | Exitoso | Exitoso | Exitoso
P0022 | Exitoso | Exitoso | Exitoso | Exitoso
P0022 | Exitoso | Exitoso | Exitoso | Exitoso
P0023 | Exitoso | Exitoso | Exitoso | Exitoso
P0024 | Exitoso | Exitoso | Exitoso | Exitoso
P0025 | Exitoso | Exitoso | Exitoso | Exitoso
P0026 | Exitoso | Exitoso | Exitoso | Exitoso
P0027 | Exitoso | Exitoso | Exitoso | Exitoso
P0028 | Exitoso | Exitoso | Exitoso | Exitoso
P0029 | Exitoso | Exitoso | Exitoso | Exitoso
P0030 | Exitoso | Exitoso | Exitoso | Exitoso
P0031 | Exitoso | Exitoso | Exitoso | Exitoso
P0032 | Exitoso | Exitoso | Exitoso | Exitoso
P0033 | Exitoso | Exitoso | Exitoso | Exitoso
P0034 | Exitoso | Exitoso | Exitoso | Exitoso
P0035 | Exitoso | Exitoso | Exitoso | Exitoso
P0036 | Exitoso | Exitoso | Exitoso | Exitoso

## Pruebas Unitarias

Se puede observar como todas las 126 pruebas unitarias pasaron:

![image](https://github.com/tpambor/MISW4203-Vinilos-App/assets/1379478/549daabf-1c03-438d-af50-c7881772193a)

Las pruebas unitarias se hicieron sobre los ViewModel y el NetworkAdapter.

## Pruebas de reconocimiento

Id Prueba | Descripción Prueba | Tipo de prueba | Evidencia | Link incidencia
-- | -- | -- | -- | --
RE01 | [UI/Application Exerciser Monkey](https://developer.android.com/studio/test/other-testing-tools/monkey) | Automatizada, exploración aleatoria | [Evidencia](https://uniandes-my.sharepoint.com/:v:/g/personal/t_pambor_uniandes_edu_co/EUyOSz79-8ZLmyKchU-eYsEBtpyCQlegeTCARSXHQdMqWQ?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0RpcmVjdCJ9fQ&e=qh1yim) | Sin Incidencia
RE02 | [Monkey basado en Jetpack Compose]() | Automatizada, exploración aleatoria | [Evidencia](https://uniandes-my.sharepoint.com/:v:/g/personal/t_pambor_uniandes_edu_co/EehIpJfu2VhGsry4DejpfecBd_igYbt6aDPoel6iJGEZdQ?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0RpcmVjdCJ9fQ&e=ZxSyRJ) | Sin Incidencia
RE03 | Firebase Test Lab Prueba Robo con Redmi 6A (API 27) | Automatizada, exploración sistemática | [Evidencia](https://github.com/tpambor/MISW4203-Vinilos-App/wiki/Firebase-Test-Lab-Redmi-6A-%E2%80%90-API-27) | Sin Incidencia
RE04 | Firebase Test Lab Prueba Robo con LE2121 (API 33) | Automatizada, exploración sistemática | [Evidencia](https://github.com/tpambor/MISW4203-Vinilos-App/wiki/Firebase-Test-Lab-LE2121-%E2%80%90-API-33) | Sin Incidencia
RE05 | Exploración manual | Manual | [Evidencia](https://uniandes-my.sharepoint.com/:v:/g/personal/t_pambor_uniandes_edu_co/ETO7GK5KsXxEmdg7HN857d8Bx4waHXw7QChs4BF2nHkB6g?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0RpcmVjdCJ9fQ&e=JlWdJ2) | Sin Incidencia

Reporte Firebase Test Lab
- [LE2121 (API 33)](https://github.com/tpambor/MISW4203-Vinilos-App/wiki/Firebase-Test-Lab-LE2121-%E2%80%90-API-33)
- [Redmi 6A (API 27)](https://github.com/tpambor/MISW4203-Vinilos-App/wiki/Firebase-Test-Lab-Redmi-6A-%E2%80%90-API-27)

## Pruebas de accesibilidad
[Reporte de pruebas de accesibilidad](https://github.com/tpambor/MISW4203-Vinilos-App/wiki/Accesibilidad)