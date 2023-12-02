
- [Eliminar imports no utilizados](https://github.com/tpambor/MISW4203-Vinilos-App/pull/155/commits/a23971e90c73dbbe7c3185752f92c816919f1c07)
- [Reducir complejidad de función (Sonarqube)](https://sonarcloud.io/project/issues?resolutions=FIXED&pullRequest=166&id=tpambor_MISW4203-Vinilos-App&open=AYwWR5ozZ-kpKPz_BV7w) [Solución](https://github.com/tpambor/MISW4203-Vinilos-App/pull/166/commits/bd82f8d52a0d0be01677d2290dde2a31d5dfa640)
- 


[SonarQube](https://sonarcloud.io/project/pull_requests_list?id=tpambor_MISW4203-Vinilos-App)

## Quality Gate

![image](https://github.com/tpambor/MISW4203-Vinilos-App/assets/1694425/1f614224-f8df-47eb-b374-b1857bd077e6)

## Bugs, Code Smells, Vulnerabilidades, Security Hotspots
![image](https://github.com/tpambor/MISW4203-Vinilos-App/assets/1694425/8fa07b45-b01d-43dd-8cfc-8be0c5236d2c)

## Coverage
![image](https://github.com/tpambor/MISW4203-Vinilos-App/assets/1694425/004cb1cc-d517-42de-9360-328e1704732a)
 
## Duplicaciones
![image](https://github.com/tpambor/MISW4203-Vinilos-App/assets/1694425/08a405d6-d978-4a01-9e47-2eeddf8a8bda)

## Validaciones formularios
En relación a los formularios, inicialmente se había tomado la decisión de realizar validaciones en tiempo real, lo que implicaba verificar y aplicar validaciones conforme se detectaban cambios. A pesar de que esta elección mejoraba la experiencia del usuario, se observó que generaba una carga excesiva en dispositivos al trabajar con formularios extensos. Por esta razón, se determinó que, en casos de formularios más extensos, se llevarían a cabo validaciones "one-time", es decir, únicamente en un momento específico. En nuestro contexto, estas validaciones se ejecutan al hacer clic en el botón "Agregar".
