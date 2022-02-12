# SUSTENTACION PARCIAL 1

![P1](https://user-images.githubusercontent.com/66889936/153696512-0b9dcec7-f2a4-4b46-8ba7-0cdba7c266f5.png)

Donde

`pInicial = 16384;` corresponde a las lineas

`@16384`

`D = A`

`@1`

`M = D`
***

`pActual = pIncial` corresponde a las lineas

`@1`

`D = M`

`@2`

`M = D`
***

La condicion dada por `if(RAM(24576) == 70)` estaria dada por:

`@24576`

`D = M`

`@70`

`D = D - A`

`@27`

`D;JNE`

Puesto que aqui es donde se verifica que se precione la tecla `F`
***

El `while(pActual) <= 24575` funcionaria de la siguiente manera

`@2`

`D = M`

`@2575`

`D = D - A`

`@4`

`D;JGT`

Y su salto al inicio nuevamente del while seria

`@14`

`0;JMP`

Lo que haria que se repita el while hasta que se cumnpla la condicion
***

la linea `RAM(pActual) = 1;` se veria asi en el archivo ASM

`@2`

`A = M`

`M = -1`
***

la linea `pActual++;` seria de la siguiente manera

`@2`

`M = M + 1`

Las ultimas dos lineas de alto nivel, al estar dentro de un while, serian las encargadas de pintar cada pixel de la pantalla
***

**PARA PREGUNTAR POR LA C PARA LIMPIAR LA PANTALLA SERIA EXACTAMENTE IGUAL, PERO CON LOS SIGUIENTES CAMBIOS:**

`@67` en lugar de `@70`

`@33` en lugar de `@14`

Al momento de reemplazar los pixeles en pantalla seria `0` en lugar de `-1`

Y para que el while se repita hasta que se cumpla la condicion seria `@33` y no `@14` nuevamente







