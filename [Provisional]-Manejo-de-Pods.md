## Agregar amigos

Se ha de acceder a la sección de edición del perfil del propio Pod:

![Prueba]<a href="https://gyazo.com/32d9cbc82d66e8e5652ce01eb7223f0e"><img src="https://i.gyazo.com/32d9cbc82d66e8e5652ce01eb7223f0e.png" alt="Image from Gyazo" width="547"/></a>

![Menú superior derecho -> Edit your profile -> Edit your profile](https://gyazo.com/32d9cbc82d66e8e5652ce01eb7223f0e)

En la sección "Solid ID" se ha de escribir el WebID del amigo al que se quiere agregar, una vez pulsado el símbolo "+":

![Solid ID -> + ](https://gyazo.com/f856da505602fc74ccb475951d7951b8)

![Agregar WebID -> Confirmar](https://gyazo.com/64627124f0af9e481664ed45eb15b33d)

Se debe usar el WebID con el formato: https://error404usernamenotfound.inrupt.net/profile/card#me (.../profile/card#me).

Esto deja el WebID del amigo a agregar almacenado en una suerte de base de datos del Pod, pero para tener a alguien claramente marcado como amigo se requiere un paso más. Se ha de bajar más abajo en la misma página, hasta la siguiente sección:

![People you know who have WebIDs](https://gyazo.com/595cc88a996dbb8c6ba0260a8f7c54d8)

Para completar el proceso, se ha de arrastrar el WebID del amigo hasta la diana que se ve en la captura. Debe arrastrarse el enlace con el WebID que hay encima de la imagen, NO LA IMAGEN en sí misma:

![Arrastrar enlace encima de la imagen hacia la diana](https://gyazo.com/45822414466f7e259d2fcf963275e073)

Si el proceso se ha realizado adecuadamente, debería aparecer el nuevo amigo reflejado en el perfil propio:

![Los amigos debería verse reflejados en el perfil](https://gyazo.com/8c2ce8659bb9a87c1e498c5032217889)

## Información almacenada y rendimiento

Inicio de aplicación -> Recuperación de datos de los Pods de la lista de amigos -> Almacenamiento temporal en base de datos -> A cierre de la aplicación, reenvío a los Pods

## Comprobación de inactividad