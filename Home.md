# ¡¡BIENVENIDO A RED INFO!!

![logo](https://github.com/aigora/tw_E10X_2022_2023-red_info/blob/master/logo.png)

## **Descripción de la aplicación.**
Realización de un programa que permita obtener cálculos estadísticos a partir de datos recogidos permitiendo al usuario interactuar mediante un menú de opciones que permite hacer los cálculos necesarios.

## **Objetivo.**
El objetivo del trabajo consiste en analizar los datos de generación de energía eléctrica en España proporcionados por Red Eléctrica Española y visualizar los datos de generación de energía eléctrica de España en una gráfica de barras mensual mediante la aplicación de funciones que puedan hacer cálculos de los datos estadísticos, utilización de ficheros para su lectura y para guardar nuevos datos.

## **Funcionamiento.**
**1. Diagrama de flujo**

Aquí se muestra el diagrama de flujo que representa el funcionamiento del programa realizado.

**2. Introducción**

Al abrir el programa aparece el menú con un mensaje de bienvenida, que aparece en la función: `void Red_Info()`.

![Bienvenida](https://github.com/aigora/tw_E10X_2022_2023-red_info/assets/80200748/03cb4e26-da78-4237-861d-7eb91e88c488)

**3. Menús**

A continuación aparece el menú principal donde disponemos de cuatro opciones a elegir: energías renovables, energías no renovables, energía total e información acerca de cada energía. 

![menú principal](https://github.com/aigora/tw_E10X_2022_2023-red_info/assets/80200748/226d24e3-f12b-44e2-bdde-c59ecd7e149f)

Para esto se ha utilizado la función `void Menu_Inicial ()` que hace que se impriman todas esas opciones, además de utilizar la función `void Hora()` para que en cada parte del código te aparezca la fecha y hora del día.

En el caso de escoger la opción 1 aparece el menú de Energías Renovables, para ello se utiliza la función :`void EnergiasRenovables()`.

![EnergíaRenovable](https://github.com/aigora/tw_E10X_2022_2023-red_info/assets/80200748/5e8788a2-e88d-450a-bc17-46279b391564)

En el caso de escoger la opción 2 aparece el menú de Energías No Renovables, para ello se utiliza la función :`void EnergiasNoRenovables()`.

![EnergíaNORenovable](https://github.com/aigora/tw_E10X_2022_2023-red_info/assets/80200748/5257066b-e855-497c-b2cf-a650b59cbf6b)

En el caso de escoger la opción 3 aparece el menú de Energía Total, para ello se utiliza la función :`void EnergiasTotal()`.

![EnergíaTotal](https://github.com/aigora/tw_E10X_2022_2023-red_info/assets/80200748/d8d33c1b-ef4e-4e49-bea9-0e74dd3acc85)

En el caso de escoger la opción 4 aparece el menú de la información acerca de las energías, para ello se utiliza la función :`void informacion()`.

![Información](https://github.com/aigora/tw_E10X_2022_2023-red_info/assets/80200748/5d1a7127-4ac9-4a82-bae3-68d0c7530fb3)

Con todos los menús teniendo la opción de volver al menú principal utilizando la función:`void VolverAlMenu()`.

## **Análisis.**

Este menú que esta recogido en la función: `analisis1()`, de las que hemos creado 3 diferentes para cada menú de energía; renovable, no renovable y total.

En el caso de escoger información de una fecha, el funcionamiento es el siguiente: Primero nos piden que escribamos el año en el que queramos buscar la información, luego el mes y por último la energía que queramos. El código de esta recogido en la función: `float Buscar_por_fecha(ENERGIA dato[], FECHAS fechas[], char Fecha_elegida[])`.

![Funcionamiento](https://github.com/aigora/tw_E10X_2022_2023-red_info/assets/80200748/0909cd14-116e-4075-a665-1b05236ad4ca)

O directamente seleccionar la energía que queramos y poniendo la fecha ya sale la información.

![Captura de pantalla 2023-05-28 100200](https://github.com/aigora/tw_E10X_2022_2023-red_info/assets/80200748/3097be27-0a41-4bab-8861-9a5f08de7dec)

En el caso de escoger toda la información acerca de una energía únicamente tenemos que teclear el nombre de la energía que queramos y ya aparecen en pantalla todos los datos. El código aparece en la función: `void Imprime_Magnitudes_Energia(ENERGIA dato[], FECHAS fechas[])`.

![Todas energías](https://github.com/aigora/tw_E10X_2022_2023-red_info/assets/80200748/bfece279-2add-4e4d-834f-4f1274bd4843)

## **Cálculos.**

Dentro de lo que hemos llamado cálculo, que se recoge en la función `void calculos()`, de las que hemos creado 3 diferentes para cada menú de energía; renovable, no renovable y total. Dentro aparece un nuevo menú de las nuevas opciones que podemos escoger como las diferentes operaciones que podemos escoger o que salga el fichero con todas las energías.

![Calculos](https://github.com/aigora/tw_E10X_2022_2023-red_info/assets/80200748/4e28cab1-542b-47b5-8ee5-6c34047f89c7)

Para la opción de máximo nos pide la energía de la cual queramos calcular el valor máximo, el funcionamiento esta en la función: `float calcularMaximo(ENERGIA dato[])`.

![Captura de pantalla 2023-05-27 101220](https://github.com/aigora/tw_E10X_2022_2023-red_info/assets/80200748/1f651c77-3331-43b7-8090-c8d343eba6d3)

Para el caso del mínimo es prácticamente idéntico, nos pide la energía de la cual queramos calcular el valor mínimo, el funcionamiento esta en la función: `float calcularMinimo(ENERGIA dato[])`.

![Minimo](https://github.com/aigora/tw_E10X_2022_2023-red_info/assets/80200748/d2b9e017-22f6-44c8-a83b-eef296c4fd26)

Para la opción quinta, donde se imprime toda la información de todas las energías y todos los años, el funcionamiento es teclear 5 y directamente aparece toda la información, no hay que hacer nada adicional. Esto se ha podido hacer debido a dos funciones, la primera que almacena el fichero: `void Lee_Fichero(ENERGIA dato[], CADENAS cadenas[], FECHAS fechas[])` y la segunda que lo escribe: `Escribe_Fichero(dato,cadenas,fechas)`.

![Fichero](https://github.com/aigora/tw_E10X_2022_2023-red_info/assets/80200748/cbfed6a6-8d5f-4037-95cd-522a5d9b8ea0)

