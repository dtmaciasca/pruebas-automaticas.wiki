# Recopilación de resultados

## Ghost

## GNU Cash

### BDT

Para mostrar los resultados de las ejecuciones de las pruebas BDT se utilizó un plugin de Jenkins llamado _Cucumber Reports_. Este plugin parsea los resultados arrojados en json, y los transforma en un formato html bastante sencillo de utilizar. Los resultados se ven de la siguiente manera:

![](https://github.com/se-mende/PruebasAutomaticas/blob/master/Resultados/Resultados%20GNU%20Cash%20-%20BDT.png)

Al dar click en una de las pruebas, podemos ver el detalle de las mismas:

![](https://github.com/se-mende/PruebasAutomaticas/blob/master/Resultados/Resultados%20GNU%20Cash%20-%20BDT%202.png)

### VRT

Para mostrar los resultados de VRT, se archivan las imagenes con las diferencias entre las imágenes si la opción ha sido seleccionada. Estos se pueden ver en el menú principal de una ejecución de Jenkins de la siguiente manera:

![](https://github.com/se-mende/PruebasAutomaticas/blob/master/Resultados/Resultados%20GNU%20Cash%20-%20VRT.png)

En este caso, al estar usando únicamente una versión, se forzó la creación de una imágen de diferencia configurando el treshold a cero. Las diferencias se verían de la siguiente manera al dar click sobre una de las imagenes.

![](https://github.com/se-mende/PruebasAutomaticas/blob/master/Resultados/Resultados%20GNU%20Cash%20-%20VRT%202.png)

### Random

En este caso, se está utilizando la opción monkey del adb del sdk de android. Los resultados son guardados, si la opción es seleccionada en un archivo que es expuesto en los archivos de configuración. El nombre del archivo es monkey_results.txt.

![](https://github.com/se-mende/PruebasAutomaticas/blob/master/Resultados/Resultados%20GNU%20Cash%20-%20Random.png)

Al dar click sobre el archivo, vemos la traza completa de la ejecución del monkey.

![](https://github.com/se-mende/PruebasAutomaticas/blob/master/Resultados/Resultados%20GNU%20Cash%20-%20Random%202.png)

### Mutation

### MDroid+

| No. mutante | Matado | Sobrevivió | Test Ejecutados |
|--|:---:|:---:|:---:|
| 1 - InvalidDate | X | | [InvalidDate](https://htmlpreview.github.io/?https://github.com/dtmaciasca/taller8_mutation/blob/master/Punto%202/mutants/org.gnucash.android-mutant1/Test%20Results%20-%20Tests_in_%27org_gnucash_android_test_ui%27.html) |
| 31 - BuggyGUIListener | X | | [BuggyGUIListener](https://htmlpreview.github.io/?https://github.com/dtmaciasca/taller8_mutation/blob/master/Punto%202/mutants/org.gnucash.android-mutant31/Test%20Results%20-%20Tests_in_'org_gnucash_android_test_ui'.html)|
| 78 - InvalidFilePath | X | | [InvalidFilePath](https://htmlpreview.github.io/?https://github.com/dtmaciasca/taller8_mutation/blob/master/Punto%202/mutants/org.gnucash.android-mutant78/Test%20Results%20-%20All_in_app.html) |
| 127 - LengthyGUICreation | | X | [LengthyGUICreation](https://htmlpreview.github.io/?https://github.com/dtmaciasca/taller8_mutation/blob/master/Punto%202/mutants/org.gnucash.android-mutant127/Test%20Results%20-%20Tests_in_'org_gnucash_android_test_ui'.html) |
| 131 - NullValueIntentPutExtra| X | | [NullValueIntentPutExtra](https://htmlpreview.github.io/?https://github.com/dtmaciasca/taller8_mutation/blob/master/Punto%202/mutants/org.gnucash.android-mutant131/Test%20Results%20-%20Tests_in_'org_gnucash_android_test_ui'.html) |
| 205 - DifferentActivityIntentDefinition | X | | [DifferentActivityIntentDefinition](https://htmlpreview.github.io/?https://github.com/dtmaciasca/taller8_mutation/blob/master/Punto%202/mutants/org.gnucash.android-mutant205/Test%20Results%20-%20Tests_in_'org_gnucash_android_test_ui'.html) |
| 248 - ViewComponentNoteVisible |  | X | [ViewComponentNoteVisible](https://htmlpreview.github.io/?https://github.com/dtmaciasca/taller8_mutation/blob/master/Punto%202/mutants/org.gnucash.android-mutant248/Test%20Results%20-%20Tests_in_'org_gnucash_android_test_ui'.html) |
| 278 - ClosingNullCursor | X | | [ClosingNullCursor](https://htmlpreview.github.io/?https://github.com/dtmaciasca/taller8_mutation/blob/master/Punto%202/mutants/org.gnucash.android-mutant278/Test%20Results%20-%20Tests_in_'org_gnucash_android_test_ui'.html) |
| 355 - NullIntent | X | | [NullIntent](https://htmlpreview.github.io/?https://github.com/dtmaciasca/taller8_mutation/blob/master/Punto%202/mutants/org.gnucash.android-mutant355/Test%20Results%20-%20Tests_in_'org_gnucash_android_test_ui'.html)|
| 414 - InvalidIDFindView | X | | [InvalidIDFindView](https://htmlpreview.github.io/?https://github.com/dtmaciasca/taller8_mutation/blob/master/Punto%202/mutants/org.gnucash.android-mutant414/Test%20Results%20-%20Tests_in_'org_gnucash_android_test_ui'.html) |

Nota: Debido al dispositivo usado (Nexus 5 API 26) había un test que siempre fallaba debido al tamaño de la pantalla que no coincidia con la coordenada que estaba buscando. [Ejecución Test original](https://github.com/dtmaciasca/taller8_mutation/blob/master/Punto%202/Test%20Results%20%E2%80%94%20Tests%20in%20'org.gnucash.android.test.ui'.pdf). La aplicación tenia dos paquetes de test (androidTest y test), el androidTest eran pruebas sobre la UI y los otros eran unitarios. Con el mutante 78 nos fallo un test unitario y no de la UI.

### MutAPK
Aquí se observa la generación de dos mutantes con MutAPK:

![]()

Se corrió una prueba BDT para el primer mutante.

![]()

El reporte obtenido para el BDT es el siguiente:

![]()

## Wikipedia

### BDT

Utilizando la misma técnica y el mismo plugin que con GNU cash, se pueden ver los resultados de las ejecuciones de BDT de wikipedia por medio del reporte generado por _Cucumber Reports_.

![](https://github.com/se-mende/PruebasAutomaticas/blob/master/Resultados/Resultados%20Wikipedia%20-%20BDT.png)

En este caso, quisimos mostrar un reporte que falló para ver cuál sería la diferencia con uno satisfactorio y, sobre todo, cómo se vería el detalle al hacer click sobre el mismo.

![](https://github.com/se-mende/PruebasAutomaticas/blob/master/Resultados/Resultados%20Wikipedia%20-%20BDT%202.png)

### VRT

Para mostrar los resultados de VRT en wikipedia, se empleó la misma técnica. El menú se ve de manera similar al anterior, esta vez sobre una ejecución de un android genérico en una matríz de dispositivos.

![](https://github.com/se-mende/PruebasAutomaticas/blob/master/Resultados/Resultados%20Wikipedia%20-%20VRT.png)

De igual forma, se forzó la creación de una imágen usando un treshold de cero.

![](https://github.com/se-mende/PruebasAutomaticas/blob/master/Resultados/Resultados%20Wikipedia%20-%20VRT%202.png)

### Random

Siguiendo la misma idea que GNU Cash, se guarda el resultado de la ejecución del monkey random en el archivo del mismo nombre

![](https://github.com/se-mende/PruebasAutomaticas/blob/master/Resultados/Resultados%20Wikipedia%20-%20Random.png)

Al dar click sobre el archivo, vemos la traza completa de la ejecución del monkey.

![](https://github.com/se-mende/PruebasAutomaticas/blob/master/Resultados/Resultados%20Wikipedia%20-%20Random%202.png)

### Mutation

Aquí se observa la generación de dos mutantes con MutAPK:

![](https://github.com/idromero556/ImagenesTaller1Pruebas/blob/master/Generacion_mutante.png?raw=true)

Se corrió una prueba BDT para el primer mutante.

![](https://github.com/idromero556/ImagenesTaller1Pruebas/blob/master/Mutante_parameter.png?raw=true)

El reporte obtenido para el BDT es el siguiente:

![](https://github.com/idromero556/ImagenesTaller1Pruebas/blob/master/Reporte.png?raw=true)