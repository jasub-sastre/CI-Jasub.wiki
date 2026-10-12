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



## El Pipeline

El pipeline que vamos a usar para este taller se define en el archivo ci.yml, el cual se ejecuta automáticamente en tres casos distintos:

Cada vez que se hace un push a cualquier rama, cada vez que se abre un pull request hacia main, o también se puede ejecutar manualmente desde la pestaña Actions. El pipeline solo tiene permiso de lectura sobre el código (como se puede evidenciar en la línea contents: read), cumpliendo así el principio de mínimo privilegio.

El nombre del job es “Build, pruebas y cobertura”. Este corre en una máquina virtual que GitHub nos presta, una máquina limpia llamada ubuntu-latest. Los pasos que sigue este job son los siguientes: primero descarga el código (1), luego instala Java 17 (2), y luego ejecuta mvn verify (3), el cual compila todo el proyecto, corre las 11 pruebas unitarias que tenemos hasta ahora, y verifica que la cobertura de líneas sea de al menos 80%. Cuando alguna prueba falla o la cobertura es insuficiente, este paso falla y el pipeline queda en rojo. Por ahora, esto solo nos sirve para saber que "algo no funcionó correctamente", más adelante en el taller se definirán el *branch rulset* para usar ese estado (color rojo) para definir "qué hacer" con el push. El siguiente paso que hace el job es generar un resumen de la cobertura, un resumen legible (4), y luego subir el artefacto llamado reportes (5), el cual contiene los resultados de las pruebas y el reporte de JaCoCo. Esto se hace siempre, incluso si algo falla, con el fin de poder darse cuenta de dónde está el error.

## Evidencias

### Evidencia del Job completado con éxito.
<img width="999" height="489" alt="image" src="https://github.com/user-attachments/assets/5248351f-4744-40d8-92b6-2fc0f7289f19" />

### Evidencia del summary de cobertura generado al ejecutar este Job (porcentaje de cobertura). 
<img width="749" height="436" alt="image" src="https://github.com/user-attachments/assets/2dcb5c94-c74b-4dbc-b696-90c9295b5590" />

### Evidencia del reporte provisto después de completarse el Job. (tabla de cobertura, el reporte nativo de JaCoCo)
<img width="1050" height="134" alt="image" src="https://github.com/user-attachments/assets/b53f72d1-950f-4094-9443-89c70d7a632c" />
