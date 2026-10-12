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




## TDD en el pipeline
Para el ciclo TDD se desarrollaron las tres fases:

### RED 
#### RED por una método que aún no existe
Se creó el test `NotaNecesariaTest.java`, con el siguiente contenido:
```

package edu.unisabana.dyas.notas;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertThrows;

import org.junit.jupiter.api.Test;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.CsvSource;

class NotaNecesariaTest {

    private final CalculadoraNotas calculadora = new CalculadoraNotas();

    @ParameterizedTest(name = "{0}, {1} -> necesita {2}")
    @CsvSource({
            "3.0, 3.0, 3.0",
            "2.0, 2.0, 4.5",
            "3.5, 2.8, 2.8",
            "5.0, 5.0, 0.0"
    })
    void calculaLaNotaNecesariaEnElTercerCorte(double c1, double c2, double esperada) {
        assertEquals(esperada, calculadora.notaNecesariaTercerCorte(c1, c2));
    }

    @Test
    void avisaCuandoYaNoEsPosibleAprobar() {
        assertThrows(IllegalStateException.class, () -> calculadora.notaNecesariaTercerCorte(1.0, 1.0));
    }
}
```
Luego, se hizo push al repositorio en GitHub, y sucede lo siguiente.
<img width="950" height="374" alt="image" src="https://github.com/user-attachments/assets/0a1a11c4-ac76-46be-9e9e-eb24597c58b0" />
Como se evidencia en la imagen, al hacer push con el primer contenido de `NotaNecesariaTest.java`, se produce un RED debido a que hay un método que no existe (`cannot find symbol`): `.notaNecesariaTercerCorte`.  

#### RED por test fallido
Después se añadió el método en CalculadoraNotas.java para que no diera RED por método inexistente:
```
    public double notaNecesariaTercerCorte(double corte1, double corte2) {
        return 0.0;
    }
```

**Sin embargo, se vuelve a presentar un RED, pero esta vez es porque el test Falla:**
<img width="959" height="389" alt="image" src="https://github.com/user-attachments/assets/f9545dd3-eb44-477f-aed0-ee73b4983649" />



### GREEN
Se añadió la siguiente lógica a CalculadoraNotas.java:

```
    public double notaNecesariaTercerCorte(double corte1, double corte2) {
        BigDecimal acumulado = validar(corte1, "corte 1").multiply(PESO_CORTE_1)
                .add(validar(corte2, "corte 2").multiply(PESO_CORTE_2));
        BigDecimal faltante = NOTA_APROBATORIA.subtract(acumulado);
        BigDecimal necesaria = faltante.divide(PESO_CORTE_3, 10, RoundingMode.HALF_UP)
                .setScale(1, RoundingMode.HALF_UP);

        if (necesaria.compareTo(NOTA_MAXIMA) > 0) {
            throw new IllegalStateException(
                    "Ya no es posible aprobar: se necesitaría una nota de " + necesaria + " en el tercer corte");
        }
        if (necesaria.compareTo(NOTA_MINIMA) < 0) {
            return NOTA_MINIMA.doubleValue();
        }
        return necesaria.doubleValue();
    }
```

**Esta vez el test pasa pero, con 96.2% de cobertura**
<img width="654" height="494" alt="image" src="https://github.com/user-attachments/assets/e44fd9b0-5f0b-46cc-a867-df20e639ec3d" />

### REFACTOR
En este caso no se hizo REFACTOR, pues, aunque el ciclo completo de TDD es Rojo → Verde → Refactor, el refactor no es un paso obligatorio en cada iteración: solo tiene sentido cuando, una vez el código funciona, queda duplicado, desordenado o difícil de leer. En este caso, la implementación de notaNecesariaTercerCorte quedó simple desde el principio — reutiliza el método validar que ya existía y sigue el mismo estilo con BigDecimal que el resto de la clase — por lo que no había una mejora real que hacer. Omitimos el refactor para no introducir cambios artificiales solo por completar el ciclo.




## Prueba de umbral de cobertura
Después del TDD, continuamos con probar que cuando el umbral de cobertura es menor al determinado, nos arroja RED.

Se agregó este concepto propuesto por el taller para forzar una cobertura más baja:
```
    public String concepto(double definitiva) {
        BigDecimal nota = validar(definitiva, "definitiva");
        if (nota.compareTo(new BigDecimal("4.5")) >= 0) {
            return "Excelente";
        } else if (nota.compareTo(new BigDecimal("4.0")) >= 0) {
            return "Sobresaliente";
        } else if (nota.compareTo(NOTA_APROBATORIA) >= 0) {
            return "Aprobado";
        }
        return "Reprobado";
    }
```

Efectivamente, BUILD FALIURE, por incumplir la "meta" establecida de coverage.
<img width="863" height="538" alt="image" src="https://github.com/user-attachments/assets/b5181b4f-9602-41df-b5a9-9b2c3a3be631" />

### Adición de tests para subir cobertura
Se añadieron los siguientes casos de test para recuperar la cobertura:
```
    @ParameterizedTest(name = "{0} -> {1}")
    @CsvSource({
            "4.5, Excelente",
            "4.0, Sobresaliente",
            "3.0, Aprobado",
            "2.9, Reprobado"
    })
    void calculaElConceptoSegunLaDefinitiva(double definitiva, String esperado) {
        assertEquals(esperado, calculadora.concepto(definitiva));
    }

    @Test
    void rechazaUnaDefinitivaFueraDeRango() {
        assertThrows(IllegalArgumentException.class, () -> calculadora.concepto(5.1));
    }
```
Con esto, el porcentaje de cobertura vuelve a subir por encima del umbral, por lo que vuelve a pasar verde
<img width="627" height="446" alt="image" src="https://github.com/user-attachments/assets/fb8538d4-684c-4aa0-b155-22958a8719d1" />

**Pregunta para discutir: ¿se puede llegar al 80% con tests que no verifican nada?**
Sí. Lo que pasa es que JaCoCo lo que mide es líneas ejecutadas, no aserciones correctas. Entonces, puede que hayan pruebas que en realidad no comprueban algún aspecto específico, sino que solo lo ejecuten como parte del test.


## Rama Protegida
En esta sección se mostrará cómo es que se protege una rama, en este caso la rama main. El objetivo es que los cambios que se intenten fusionar con la rama no sean automáticamente fusionados, sino que pasen un filtro. Para esto utilizaremos un ruleset, que es una regla de GitHub aplicada a un patrón de rama que impone condiciones antes de que los cambios puedan integrarse. Entonces se crea el ruleset proteger-main, dirigido a la rama por defecto, que es main, con dos reglas principales habilitadas. La primera es que se requiere un pull request antes de fusionarse; ya no se permiten pushes directos a main. Y la segunda es que se requiere chequear el estado, el status, para pasar, lo que quiere decir que es obligatorio hacer un check del pipeline, cuyo nombre es “Build, pruebas y cobertura”. Eso convierte nuestro pipeline de CI de algo que solo informa el estado a algo que bloquea activamente la integración de los cambios defectuosos.

A continuación, la evidencia:
- **Rulset fue Creada**
<img width="1262" height="401" alt="image" src="https://github.com/user-attachments/assets/e76785e7-06eb-455f-887e-fb1d8614174e" />

- **Rulset está vinculada a main**
<img width="974" height="518" alt="image" src="https://github.com/user-attachments/assets/02d0306e-7255-4243-b822-12dc97832a19" />

- **Reglas requeridas del rulset**
<img width="957" height="498" alt="image" src="https://github.com/user-attachments/assets/d4b71e39-b85d-4de4-8f00-5c88ace284f9" />


### Rama no permite fusión sin las reglas requeridas
Para comprobar que el ruleset funciona, creamos una rama prueba-bloqueo, rompimos deliberadamente una aserción en una prueba existente, y abrimos un pull request hacia main. El pipeline se ejecutó sobre el PR y el check Build, pruebas y cobertura falló, lo que dejó el botón de merge bloqueado por GitHub. Esto demuestra que la protección no es solo una promesa: un cambio que rompe las pruebas no puede llegar a main, incluso si alguien lo intenta vía PR.
<img width="876" height="578" alt="image" src="https://github.com/user-attachments/assets/daa7176d-9076-43a0-a73c-7e25e3eca237" />
<img width="839" height="397" alt="image" src="https://github.com/user-attachments/assets/98a5d8eb-7ef0-4b4d-9750-d91ad8c85bc1" />

**Después, se arreglaron los errores causados a propósito y por esa razón el PR volvió a estar habilitado**
<img width="851" height="430" alt="image" src="https://github.com/user-attachments/assets/0aa65794-7e3f-4977-8a96-597750da49c1" />



## Retos adicionales
Implementamos dos retos opcionales. (1) Build en matriz: agregamos un job adicional (matrix-build) que ejecuta mvn verify en paralelo sobre Java 17 y Java 21, usando strategy.matrix, para comprobar que el proyecto compila y pasa las pruebas en ambas versiones. Lo hicimos como job independiente del job requerido (build-y-pruebas) para no romper el nombre exacto del check que exige el ruleset. (2) Badge en el README: agregamos una imagen de estado generada automáticamente por GitHub Actions a partir del workflow ci.yml, que muestra en tiempo real si la última ejecución en main está en verde o en rojo. Evidenciado a continuación:
<img width="753" height="572" alt="image" src="https://github.com/user-attachments/assets/3b254a60-0ef2-47a7-a93f-ef2223a1c0af" />
- **2ndo job**
```
 matrix-build:
    name: Matriz Java (${{ matrix.java }})
    runs-on: ubuntu-latest
    strategy:
      matrix:
        java: ['17', '21']

    steps:
      - name: Descargar el código
        uses: actions/checkout@v7

      - name: Instalar Java ${{ matrix.java }}
        uses: actions/setup-java@v6
        with:
          distribution: temurin
          java-version: ${{ matrix.java }}
          cache: maven

      - name: Compilar y probar en Java ${{ matrix.java }}
        run: mvn -B verify
```

## Reflexión final

### Pregunta 1: ¿Cuál es la diferencia entre rojo por compilación, rojo por pruebas fallidas y rojo por cobertura?

Sí existe una diferencia entre estos estados aunque sean todos rojos. Principalmente, lo que pasa es que cuando el rojo es por compilación suele ser porque hay un problema al hacer el build, y eso muchas veces tiene que ver con que los métodos referenciados aún no existen. Por la parte del rojo por pruebas fallidas, los métodos existen, las pruebas existen, pero no pasan. Y si no pasan, el pipeline se encarga de devolverme rojo. Por último, el rojo por cobertura es cuando las pruebas están, muchas de ellas pasan, pero la cantidad de líneas que son cubiertas por los tests es menor a la del umbral establecido.

### Pregunta 2: ¿Qué garantiza el 80% de cobertura, y qué NO garantiza?
Lo que garantiza el 80% de cobertura es que al menos el 80% de las líneas de código fueron, por decirlo así, repasadas o ejecutadas por los tests que hice. Lo que no garantiza es que esos tests estén evaluando algo en específico, sino simplemente que las pruebas pasan por esas líneas de código.
Por ejemplo, un test puede ejecutar una línea de código sin revisar si el resultado es correcto (sin usar un assert), y aun así esa línea cuenta como cubierta. Por eso se puede llegar al 80% sin que los tests realmente estén comprobando que el código funciona bien.

### Pregunta 3: ¿Por qué el umbral vive en pom.xml y no en el YAML?

El umbral sí debe vivir en pom.xml, porque está ligado a las reglas del negocio y a la construcción del proyecto en Maven. Por lo que, sin importar en dónde esté ejecutando el workflow, esa regla del 80% de cobertura debe permanecer firme a través de distintas herramientas de pipeline.

### Pregunta 4: ¿Qué le falta agregar a este pipeline para cumplir con la entrega 3?

Ya que la tercera entrega debe ser la última fase del proyecto, este ya debería tener el análisis de DevSecOps, la portabilidad de Docker y la automatización del Continuous Deployment. Esto se podría lograr, por ejemplo, haciendo que el pipeline construya y publique la imagen Docker, agregue un escaneo de vulnerabilidades como check obligatorio, y automatice el despliegue a un ambiente de staging en cada merge a main. Todo esto debería estar en el pipeline para asegurar la calidad de nuestro proyecto.
