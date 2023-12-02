Se desarrolló una estrategia de integración continua que incluye el análisis estático de código con Sonarqube y Android Lint. Los resultados se incluyeron como comentarios en cada pull request.

Ejemplo:

![image](https://github.com/tpambor/MISW4203-Vinilos-App/assets/1379478/abf955d6-75f7-47a4-a69b-7ad6515d4659)

Además, durante la revisión del código se realizó una revisión manual en busca de posibles micro-optimizaciones. Así se garantizaba que el código integrado en la rama de desarrollo tiene alta calidad y que se aprovecha al máximo el potencial de optimización.

Micro-optimizaciones incluidas en el Sprint 3:
- [Eliminar imports no utilizados](https://github.com/tpambor/MISW4203-Vinilos-App/pull/155/commits/a23971e90c73dbbe7c3185752f92c816919f1c07)
- [Reducir complejidad de función (Sonarqube)](https://sonarcloud.io/project/issues?resolutions=FIXED&pullRequest=166&id=tpambor_MISW4203-Vinilos-App&open=AYwWR5ozZ-kpKPz_BV7w) [Solución](https://github.com/tpambor/MISW4203-Vinilos-App/pull/166/commits/bd82f8d52a0d0be01677d2290dde2a31d5dfa640)
- [Eliminar libreria no utilizada](https://github.com/tpambor/MISW4203-Vinilos-App/pull/181/commits/a75836c8e61b1c2b5d6d7b1276320ced9103ede0)
- [Eliminar código duplicado](https://github.com/tpambor/MISW4203-Vinilos-App/pull/181/commits/f58c133da543b01a383598b249dd80704323a580)
- [Eliminar código duplicado](https://github.com/tpambor/MISW4203-Vinilos-App/pull/181/commits/b761f82b57d6e721e7754d1f0642fe067a1c3daa)
- [Formatting %d followed by words ("caracteres"): This should probably be a plural rather than a string](https://github.com/tpambor/MISW4203-Vinilos-App/pull/181/commits/f54d2f3a3deb1fd5e5ff18f12ff5f6e958ce87af)
- [Evitar la creación de objetos innecesarios](https://github.com/tpambor/MISW4203-Vinilos-App/pull/183/commits/8104b0cc18bc75f2b452f726b5dd5380bb69b4ad)
- [Eliminar código duplicado](https://github.com/tpambor/MISW4203-Vinilos-App/pull/185/commits/7c4dffd612cadf704f2d7356c6f6f9a3c1ec9852)
- [Eliminar imports no utilizados](https://github.com/tpambor/MISW4203-Vinilos-App/pull/185/commits/108964ada5521dec657613e91510aa4f0c63be71)
- [Eliminar imports no utilizados](https://github.com/tpambor/MISW4203-Vinilos-App/pull/186/commits/e5cb7bdf520e175ba25252ff6cb6c8fbe2d8d594)

# SonarQube
[Enlace a SonarQube](https://sonarcloud.io/project/overview?id=tpambor_MISW4203-Vinilos-App)

## Quality Gate

![image](https://github.com/tpambor/MISW4203-Vinilos-App/assets/1379478/2ccf516f-b0d9-4cf9-ad4e-03edb24d393b)

## Bugs, Code Smells, Vulnerabilidades, Security Hotspots
![image](https://github.com/tpambor/MISW4203-Vinilos-App/assets/1379478/2209856a-a52e-4d52-9697-8f32a1df2d65)

## Coverage
![image](https://github.com/tpambor/MISW4203-Vinilos-App/assets/1379478/b0a54198-b65d-40bd-ba0f-17ea285cd377)

## Duplicaciones
![image](https://github.com/tpambor/MISW4203-Vinilos-App/assets/1379478/bb24ab18-2a8a-4587-8c53-5c5eafbe5dee)

# Android Lint
![image](https://github.com/tpambor/MISW4203-Vinilos-App/assets/1379478/ac1818f9-e967-48d8-8f8c-ce2398a98768)

## Validaciones formularios
En relación a los formularios, inicialmente se había tomado la decisión de realizar validaciones en tiempo real, lo que implicaba verificar y aplicar validaciones conforme se detectaban cambios. A pesar de que esta elección mejoraba la experiencia del usuario, se observó que generaba una carga excesiva en dispositivos al trabajar con formularios extensos. Por esta razón, se determinó que, en casos de formularios más extensos, se llevarían a cabo validaciones "one-time", es decir, únicamente en un momento específico. En nuestro contexto, estas validaciones se ejecutan al hacer clic en el botón "Agregar".
