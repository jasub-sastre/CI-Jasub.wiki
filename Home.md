## INICIO
¡Buen día! Presento el Taller de Integración Continua. El propósito de este taller es poder comprender, configurar y aplicar un pipeline de Integración Continua (CI) sobre el un proyecto *Java + Maven* de calculadora de promedio, integrando pruebas unitarias (JUnit), cobertura con umbral mínimo (JaCoCo de 80%), publicación de reportes y protección de la rama principal, para que ningún cambio que rompa el build llegue a main. 

### Integrantes
Para el desarrollo de este taller, solamente participa un integrante: Jasub Sastre.

## EL ENTORNO
A continuación se describe el estado del entorno en el que se desarrolla el taller:

### Versión de Java
```
PS C:\Users\INTEL\Desktop\CIWorkshop\DAYS-Integracion_continua> java -version
openjdk version "17.0.8" 2023-07-18
```

### Versión de Maven

```
PS C:\Users\INTEL\Desktop\CIWorkshop\DAYS-Integracion_continua> mvn -v
Apache Maven 3.9.16
```

### Versión de GIT

```
PS C:\Users\INTEL\Desktop\CIWorkshop\DAYS-Integracion_continua> git --version
git version 2.39.1.windows.1
```

**Todas compatibles con los requerimientos del Taller.**