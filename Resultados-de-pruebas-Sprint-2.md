## Pruebas E2E
Id Prueba | Funcionalidad | Nombre escenario | Descripción Prueba | Tipo de prueba | Evidencia | Link incidencia
-- | -- | -- | -- | -- | -- | --
P001 | Consultar listado de álbumes - HU01 | Ver listado de albumes en la aplicación, sin internet | Si hay álbumes guardados previamente en la base de datos local, se debe mostrar el listado de álbumes en pantalla, a manera de mosaico, mostrando el nombre y la portada del album. De lo contrario debe mostrar un mensaje indicando la ausencia de álbumes. Esto tanto para un usuario Visitante, como un Coleccionista.  | Manual | [Issue corregido](https://github.com/tpambor/MISW4203-Vinilos-App/assets/17149432/e7d291f0-d455-43c7-ab79-bb24fac8f381) | [Issue](https://github.com/tpambor/MISW4203-Vinilos-App/issues/102)
P002 | Consultar listado de artistas - HU03 | Ver listado de artistas en la aplicación, sin internet | Si hay artistas (músicos o bandas) guardados previamente en la base de datos local, se debe mostrar el listado de artistas en la pantalla, mostrando fotografía + nombre artístico. De lo contrario debe mostrar un mensaje indicando la ausencia de artistas. Esto tanto para un usuario Visitante, como un Coleccionista. | Manual |[Issue corregido](https://github.com/tpambor/MISW4203-Vinilos-App/assets/17149432/bc5c5837-b53e-4fff-b622-109ded46d431) | [Issue](https://github.com/tpambor/MISW4203-Vinilos-App/issues/102)
P003 | Consultar listado de coleccionistas - HU05 | Ver listado de los coleccionistas de la aplicación, sin internet | Si hay coleccionistas guardados previamente en la base de datos local, se debe mostrar el listado de coleccionistas en la pantalla, mostrando el nombre del coleccionista y nombres de sus artistas favoritos. De lo contrario debe mostrar un mensaje indicando la ausencia de coleccionistas. Esto tanto para un usuario Visitante, como un Coleccionista. | Manual | [Evidencia](https://github.com/tpambor/MISW4203-Vinilos-App/assets/17149432/c0d04c29-03b4-4d04-9b62-21e06e324049)
P004 | Consultar listado de álbumes - HU01 | Ver listado de albumes en la aplicación, ordenados de forma ascendente. | Se debe mostrar el listado de álbumes en pantalla, a manera de mosaico, mostrando el nombre y la portada del album, ordenado de forma ascendente por el nombre. Esto tanto para un usuario Visitante, como un Coleccionista.  | Manual | [Issue Corregido](https://github.com/tpambor/MISW4203-Vinilos-App/assets/17149432/a39cdd8e-3835-442a-a3c7-ccf3c1081c85) | [Issue](https://github.com/tpambor/MISW4203-Vinilos-App/issues/100)
P005 | Ver el listado de artistas - HU03 | Ver listado de artistas en la aplicación, ordenados de forma ascendente. | Se debe mostrar el listado de artistas (músicos y bandas) en pantalla, a manera de mosaico, mostrando fotografía + nombre artístico, ordenado de forma ascendente por el nombre. Esto tanto para un usuario Visitante, como un Coleccionista.  | Manual | [Evidencia](https://github.com/tpambor/MISW4203-Vinilos-App/assets/17149432/cdd3e26e-1370-4527-b145-6dbd803276d9) | 
P006 | Consultar listado de coleccionistas - HU05 | Ver listado de coleccionistas en la aplicación, ordenados de forma ascendente. | Se debe mostrar el listado de coleccionistas en pantalla, mostrando el nombre del coleccionista y nombres de sus artistas favoritos, ordenado de forma ascendente por el nombre. Esto tanto para un usuario Visitante, como un Coleccionista. Además, si el usuario es Coleccionista, el primer coleccionista que debe ver será el mismo, y los demás ordenados alfabéticamente. | Manual | [Issue corregido](https://github.com/tpambor/MISW4203-Vinilos-App/assets/17149432/254551bb-d69e-49db-b04e-d12218ad3f14) | [Issue](https://github.com/tpambor/MISW4203-Vinilos-App/issues/101)
P007 | Consultar listado de álbumes - HU01 | Ver correctamente el listado de álbumes en la aplicación cuando la pantalla rota.  | Se debe mostrar correctamente el listado de álbumes en pantalla cuando la pantalla rota. Esto tanto para un usuario Visitante, como un Coleccionista.  | Manual | [Evidencia](https://github.com/tpambor/MISW4203-Vinilos-App/assets/17149432/7b75ec83-cc84-418c-81a7-3f922eb7fb8c)
P008 | Consultar listado de artistas - HU03 | Ver listado de artistas en la aplicación cuando la pantalla rota.  | Se debe mostrar correctamente el listado de artistas (músicos y bandas) en pantalla cuando la pantalla rota. Esto tanto para un usuario Visitante, como un Coleccionista.  | Manual | [Issue corregido](https://github-production-user-asset-6210df.s3.amazonaws.com/17149432/280548484-ff97a5eb-27de-474a-b52d-f2b29bba3fa7.webm) | [Issue](https://github.com/tpambor/MISW4203-Vinilos-App/issues/110)
P009 | Consultar listado de coleccionistas - HU05 | Ver listado de coleccionistas en la aplicación cuando la pantalla rota.  | Se debe mostrar correctamente el listado de coleccionistas en pantalla cuando la pantalla rota. Esto tanto para un usuario Visitante, como un Coleccionista.  | Manual | [Evidencia](https://github.com/tpambor/MISW4203-Vinilos-App/assets/17149432/dee2de09-2b97-4c5a-ad7a-63308490445b)
P010 | Consultar listado de álbumes - HU01 | Ver listado de artistas favoritas en listado de músicos y bandas | Se muestra un corazón verde en el listado de músicos y bandas para indicar que son mis artistas favoritas. | Manual| [Issue corregido](https://github.com/tpambor/MISW4203-Vinilos-App/assets/17149432/7cfc4cea-250c-4f9b-bdfb-88ed968aebd4) | [Issue](https://github.com/tpambor/MISW4203-Vinilos-App/issues/108)
P011 | Consultar el listado de artistas, Músicos - HU03 | Ver listado de los músicos de la aplicación obtenidos desde la API | La app debe mostrar el listado de músicos en la pantalla, mostrando fotografía + nombre artístico. En caso de ser un usuario Coleccionista, debe poder ver el botón para agregar un músico a favoritos, en caso de ser un usuario Visitante, no debe ver dicho botón. | Automatizada | [Evidencia](https://github.com/tpambor/MISW4203-Vinilos-App/assets/17149432/cdb0b4b8-fccf-45c2-b171-d103b8ef657f) |
P012 | Consultar el listado de artistas, Bandas - HU03 | Ver listado de las bandas de la aplicación obtenidos desde la API | La app debe mostrar el listado de bandas en la pantalla, mostrando fotografía + nombre artístico. En caso de ser un usuario Coleccionista, debe poder ver el botón para agregar una banda a favoritos, en caso de ser un usuario Visitante, no debe ver dicho botón. | Automatizada | [Evidencia](https://github.com/tpambor/MISW4203-Vinilos-App/assets/17149432/bb045f06-80bf-492b-b0d8-60a6bf969d4a)
P013 | Consultar listado de coleccionistas - HU05 | Ver listado de los coleccionistas de la aplicación obtenidos desde la API | La app debe mostrar el listado de coleccionistas en la pantalla, mostrando el  nombre del coleccionista y nombres de sus artistas favoritos. Esto tanto para un usuario Visitante, como un Coleccionista, además, si es un usuario Coleccionista, el primer coleccionista que debe aparecer debe ser el mismo.  | Automatizada | [Evidencia](https://github.com/tpambor/MISW4203-Vinilos-App/assets/17149432/2e70a195-a9c1-4471-9b67-41c864c451b0) |
P014 | Consultar detalle de álbumes - HU02 | Ver detalle de un álbum en la aplicación | Si hay álbumes guardados previamente en la base de datos local, se debe mostrar el detalle de álbum en pantalla mostrando los datos de este.  | Manual | [Evidencia](https://github.com/tpambor/MISW4203-Vinilos-App/assets/1694425/baa8b344-21a1-4075-bfda-d1bfc056f25b) 
P015 | Consultar detalle de álbumes - HU02 | Ver detalle de álbumes de la aplicación, sin internet |  Se debe mostrar un mensaje indicando "Error al actualizar los datos". Esto tanto para un usuario Visitante, como un Coleccionista. | Manual |[Evidencia](https://github.com/tpambor/MISW4203-Vinilos-App/assets/1694425/33a400f4-13e9-4e81-9e7e-da79ceaef7e8)
P016 | Consultar detalle de un artista- HU04 | Ver detalle de un artista en la aplicación | Si hay artistas guardados previamente en la base de datos local, se debe mostrar el detalle de un artista en pantalla mostrando los datos de este.  | Manual | [Evidencia](https://github.com/tpambor/MISW4203-Vinilos-App/assets/1694425/4b06a791-e0e7-4dd8-8df1-3c60c0dd860f)
P017 | Consultar detalle de un artista- HU04 | Ver detalle de un artista de la aplicación, sin internet|  Se debe mostrar un mensaje indicando "Error al actualizar los datos". Esto tanto para un usuario Visitante, como un Coleccionista. | Manual |[Evidencia](https://github.com/tpambor/MISW4203-Vinilos-App/assets/1694425/e4c49b00-3e01-49dd-8831-2cf7a131ea6f)
P018 | Consultar detalle de una banda - HU04 | Ver detalle de una banda en la aplicación | Si hay bandas guardadas previamente en la base de datos local, se debe mostrar el detalle de una banda en pantalla mostrando los datos de este.  | Manual | [Evidencia](https://github.com/tpambor/MISW4203-Vinilos-App/assets/1694425/787afe7c-a21d-4b6e-bf87-d683fa800ef7)
P019 | Consultar detalle de una banda- HU04 | Ver detalle de una banda de la aplicación, sin internet |  Se debe mostrar un mensaje indicando "Error al actualizar los datos". Esto tanto para un usuario Visitante, como un Coleccionista. | Manual | [Evidencia](https://github.com/tpambor/MISW4203-Vinilos-App/assets/1694425/81afa400-4955-4564-b267-eb3c910da1e7)| 
P020 | Consultar detalle de un álbum y artista - HU02 | Ver detalle de un álbum y artista  la aplicación | Si hay álbumes guardados previamente en la base de datos local, se debe mostrar el detalle del álbum  y artista en pantalla mostrando los datos de este.  | Prueba exploratoria automatizada Firebase Testlab  |  [Evidencia](https://github.com/tpambor/MISW4203-Vinilos-App/assets/1694425/99362b22-0dd8-47d5-aaf2-4e02b0303b8a) [Evidencia 2](https://github.com/tpambor/MISW4203-Vinilos-App/assets/1694425/a0681486-3e9e-47b2-ab9c-ff4d8a60e19f)| 
P021 | Consultar detalle músico - HU04 | Ver el detalle de un músico | La app debe mostrar el detalle de un músico en la pantalla, mostrando la imagen del músico, nombre, fecha de nacimiento, descripción y álbumes. Esto tanto para un usuario Visitante, como un Coleccionista, además, si es un usuario Coleccionista, debe poder divisar los botones "Agregar" en álbumes.  | Automatizada | [Evidencia](https://github.com/tpambor/MISW4203-Vinilos-App/assets/17149432/11e51d32-83cf-4a03-8a27-43229255fb9b) |
P022 | Consultar detalle banda - HU04 | Ver el detalle de una banda | La app debe mostrar el detalle de una banda en la pantalla, mostrando la imagen del grupo, nombre, fecha de creación, descripción, integrantes y álbumes. Esto tanto para un usuario Visitante, como un Coleccionista, además, si es un usuario Coleccionista, debe poder divisar los botones "Agregar" en integrantes y álbumes.  | Automatizada | [Evidencia](https://github.com/tpambor/MISW4203-Vinilos-App/assets/17149432/8b45c367-ae03-4ed1-9dca-eb9854e2c58a) |


Resultados pruebas en dispositivos:

Prueba/Dispositivo | 5.1 WVGA API 34 Emulador| Galaxi Nexus  | Pixel 3a | Pixel 5
-- | -- | -- | -- |-- |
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
P0020 | NA| NA | NA| Exitoso
P0021 | Exitoso | Exitoso | Exitoso | Exitoso
P0022 | Exitoso | Exitoso | Exitoso | Exitoso
P0022 | Exitoso | Exitoso | Exitoso | Exitoso

## Pruebas Unitarias

Se puede observar como todas las 72 pruebas unitarias pasaron:
![image](https://github.com/tpambor/MISW4203-Vinilos-App/assets/17149432/6516cdef-b69f-409b-862d-f239f5df4a9e)

Las pruebas unitarias se hicieron sobre los ViewModel y el NetworkAdapter.

## Pruebas de reconocimiento

adb monkey [Evidencia](https://uniandes-my.sharepoint.com/:v:/g/personal/t_pambor_uniandes_edu_co/EUyOSz79-8ZLmyKchU-eYsEBtpyCQlegeTCARSXHQdMqWQ?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0RpcmVjdCJ9fQ&e=qh1yim)