### Sonarqube
[Enlace a Sonarqube](https://sonarcloud.io/summary/overall?id=tpambor_MISW4203-Vinilos-App)

### Pull Requests
#### https://github.com/tpambor/MISW4203-Vinilos-App/pull/115

Soluciona 14 code smells reportados por SonarQube
- [Group dependencies by their destination.](https://sonarcloud.io/project/issues?branch=develop&open=AYuC83nogesEQUnr3qM_&id=tpambor_MISW4203-Vinilos-App)
- [Do not hardcode version numbers.](https://sonarcloud.io/project/issues?branch=develop&open=AYuC83nogesEQUnr3qNA&id=tpambor_MISW4203-Vinilos-App)
- [A newer version of androidx.navigation:navigation-compose than 2.7.4 is available: 2.7.5](https://sonarcloud.io/project/issues?branch=develop&open=AYuVTlAQ52yOmyC4cZXx&id=tpambor_MISW4203-Vinilos-App)
- [A newer version of androidx.room:room-runtime than 2.5.2 is available: 2.6.0](https://sonarcloud.io/project/issues?branch=develop&open=AYuC83nogesEQUnr3qM-&id=tpambor_MISW4203-Vinilos-App)

#### https://github.com/tpambor/MISW4203-Vinilos-App/pull/116
Resuelve 3 warnings reportados por Android Lint
- Function "emit" is never used
- Function "emitFavorites" is never used
- Property "loginCalled" could be private

#### https://github.com/tpambor/MISW4203-Vinilos-App/pull/117
Resuelve 13 warnings reportado por Android Lint y 11 Code Smells reportados por Sonarcube.

Android Lint
- Redundant label on activity
- Image defined in density-independent drawable folder
- 'sealed' sub-object can be converted to 'data object'
- Class member can have 'private' visibility

Sonarcube
- Define a constant instead of duplicating the literal
- Remove this commented out code
- "usesCleartextTraffic" is implicitly enabled for older Android versions

## Antes

### Sonarqube
![image](https://github.com/tpambor/MISW4203-Vinilos-App/assets/1379478/549694f7-ef74-42ec-8228-2950e0df3507)

### Android Lint
![image](https://github.com/tpambor/MISW4203-Vinilos-App/assets/1379478/cb9d6606-d31d-4a20-92f2-1d78551c0e4c)

## Después
### Sonarqube
![image](https://github.com/tpambor/MISW4203-Vinilos-App/assets/1379478/bc5ad222-1a78-4f97-9062-bfdded3264d9)

### Android Lint
![image](https://github.com/tpambor/MISW4203-Vinilos-App/assets/1379478/bb36bfc3-619f-439b-aac6-b99c2fa698b8)
