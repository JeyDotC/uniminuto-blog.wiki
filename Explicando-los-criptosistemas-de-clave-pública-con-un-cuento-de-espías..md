_Jeysson Guevara - 13 de noviembre de 2023_

> La criptografía de clave asimétrica también es conocida como clave pública, emplea dos llaves diferentes en cada uno de los extremos de la comunicación para cifrarla y descifrarla. Cada usuario de la comunicación tendrá una clave pública y otra privada. La clave privada tendrá que ser protegida y guardada por el propio usuario, será secreta y no la deberá conocer absolutamente nadie ni tampoco debe ser enviada a nadie. La clave pública será accesible por todos los usuarios del sistema que quieran comunicarse. (López, 2022).

La anterior explicación es sencilla, pero a veces es difícil visualizar su funcionamiento e imaginar un caso de uso en el que se ponga en práctica dicho sistema, por lo que, a continuación, te presento un cuento con el que tal vez se te haga más fácil comprender el concepto detrás de la comunicación con claves públicas y privadas, cabe anotar, que la historia es totalmente ficticia y sólo tiene el propósito de ilustrar.

## Dos espías toman un café

Pedro y José eran dos espías durante una dura guerra en la Europa de los años 30. Antes habían podido intercambiar correspondencia de manera segura al inventar un mecanismo en el que, por medio de complejas operaciones matemáticas, convertían sus mensajes en un galimatías imposible de comprender, a no ser que, usando una clave secreta, previamente compartida entre las partes, se pudiera convertir de nuevo en el texto original.

El sistema era bastante bueno, salvo por un problema, y es que el papel no da para hacer que la clave secreta sea indescifrable por demasiado tiempo, al menos no sin que se volviera muy engorrosa de usar. El enemigo rutinariamente acababa descifrando la clave, por lo que nuestros espías habían aprendido que ésta tenía una fecha de expiración, esto a su vez llevaba a que, con cierta frecuencia, Pedro y José, tuvieran que verse en persona para poder tener cada uno su copia de la clave secreta.

Se podría argumentar que el sistema funcionaba bien, a pesar de la vulnerabilidad de la clave secreta, ya que es cuestión de reemplazarla cada cierto tiempo, pero las cosas se complicaron cuando la guerra se volvió más intensa, lo que hizo que los encuentros presenciales entre Pedro y José se volvieran casi imposibles.

Durante días, Pedro, todo un aficionado a las matemáticas, se estuvo rompiendo el coco pensando en cómo hacerse llegar la clave secreta sin que el enemigo la pudiera interceptar, y sin tener que encontrarse de manera presencial, pasó por toda clase de posibles opciones y variantes, pero nada lo hacía sentir que sus comunicaciones estarían seguras. Así, una noche, Pedro se fue a dormir, con su mente rumiando sin cesar el problema.

Al día siguiente, Pedro se levantó con un dolor de cabeza terrible, pero con la respuesta definitiva a su predicamento, una solución sencilla, pero brillante, que eliminaría la necesidad de encontrarse en persona. Ahora sólo necesitaba explicársela a su compañero en su próximo, y tal vez, último encuentro presencial mientras dure la guerra.

En un elegante café, rodeado de ruinas, casquillos de bala y morteros abandonados, cuyo dueño se negaba a cerrar a pesar de las circunstancias, se encontraron Pedro y José.

- Estoy preocupado, Pedro, con los últimos eventos, creo que no podremos disfrutar de nuestro café, ni intercambiar notas literarias.
- No te apures, José - Contestó Pedro en tono tranquilizador - Si bien no podremos tomar café juntos, sí que podremos tener correspondencia.
- Explícate - Replicó José con gran intriga.
- Verás, - sonrió Pedro - he pensado que, en vez de tener una clave secreta compartida, podríamos tener cada uno la suya propia, y renovarla a voluntad cuando sea oportuno, no habría necesidad de que tú sepas mi clave, ni yo la tuya ¿qué te parece?
- Eso no parece tener mucho sentido, señor Pedro ¿cómo podríamos intercambiar mensajes, si tenemos claves secretas diferentes?
- Bueno, es ahí donde entra esta innovación que se me acaba de ocurrir.

Pedro sacó una hoja de papel, la puso sobre la mesa y empezó a explicarle a su amigo algunas operaciones matemáticas mientras escribía las fórmulas. 

- La idea es que, mientras se genera la clave secreta, se pueda producir una segunda clave que sea una especie de "derivación" de la primera.
- Bien, ¿y qué pasa con esa extraña "clave derivada"?
- Yo le llamo "clave pública", luego te digo el por qué, lo importante es que sirve para cifrar el mensaje, ¡pero es totalmente inútil a la hora de descifrarlo!
- Pero ¿eso no haría que el mensaje sea totalmente inútil? ¿Para qué querría un mensaje que no puedo descifrar?
- Oh, es que el mensaje sí puede ser descifrado, pero con la clave secreta original.
- Ahora estoy confundido, me estás diciendo que cada uno tendrá dos claves, una que sirve para cifrar, y otra para descifrar ¿es correcto?
- Es correcto.
- Pero ¿Cómo podríamos intercambiar mensajes si ninguno tiene las claves del otro?
- Es aquí donde te equivocas ¿Recuerdas la clave derivada?
- Sí, la que solo sirve para cifrar.
- Pues yo te daré la mía, y tú me darás la tuya.
- ¿Y cómo se supone que nos la haremos llegar? Recuerda que será imposible que nos encontremos en los próximos meses.
- Pues, por correo - Sonrió Pedro con malicia.
- ¿Correo? ¿Estás loco? ¿Qué pasa si lo interceptan?
- Nada, ¡tendrán una clave que no les servirá para descifrar nuestros mensajes! - La emoción era notable en el rostro de Pedro. - Es por eso que le llamo "clave pública", porque no importa mucho si los enemigos la llegan obtener, no podrán hacer gran cosa con ella.
- Déjame ver si entendí: Tú crearas una clave secreta, de la cual derivarás una pública ¿correcto?
- Sí, es correcto.
- Luego me harás llegar la clave pública por correo.
- Exacto. Desde ese momento, podrás enviarme mensajes cifrados, sólo tendrás que usar la clave que te envié, y nadie, ni siquiera tú, podrá descifrarla, sólo yo, con mi clave privada podré hacerlo.
- Lo mismo podría hacerse en sentido contrario, supongo, yo genero y te envío mi clave pública, de manera que podrás crear mensajes que sólo yo, con mi clave secreta podré descifrar.
- ¡Exacto! ¿Qué te parece?
- He de decir que tu idea es brillante, pero ¿no te preocupa que puedan deducir la clave secreta, a partir de la pública? Después de todo, la una es un derivado de la otra.
- No te preocupes, amigo, me tomé la molestia de hacer que eso sea casi imposible, para ello usé algunos trucos con números primos grandes. Obtener la clave privada es posible, pero, como siempre, el tiempo necesario para hacerlo es prohibitivo.
- Vaya, esto abre todo un mundo de posibilidades a la hora de comunicarnos, estoy impresionado, señor Pedro.
- Me costó muchas horas de sueño y un dolor de cabeza horrible, pero ha valido la pena, amigo.

Pedro y José se despidieron ese día, intercambiando sus primeras claves públicas, sabiendo que, a pesar de no poder encontrarse en persona durante lo que falte de la guerra, podrán comunicarse de todos modos, sin que el enemigo pueda descifrar sus mensajes en un periodo razonable de tiempo.

## Conclusión

El sistema de clave asimétrica o criptosistema de clave pública, es un mecanismo que permite el intercambio de información en un ámbito en el que los mensajes corren un alto riesgo de ser interceptados, la estrategia aquí consiste en que el emisor del mensaje utilice una clave, provista por el receptor, que le permite cifrar el mensaje de una forma que sólo pueda ser decodificada por el receptor. El hecho de que la clave pueda ser intercambiada por los mismos canales inseguros que el resto de los mensajes, le brinda una gran flexibilidad a los sistemas a la hora de iniciar nuevas comunicaciones rápidamente y con, al menos, una capa de seguridad.

## Artículos Relacionados

- [[Cómo funcionan los criptosistemas asimétricos y algunos algoritmos representativos]]

## Referencias

López, A. (8 de octubre de 2022). [_Todo sobre criptografía: algoritmos de clave simétrica y asimétrica._](https://www.redeszone.net/tutoriales/seguridad/criptografia-algoritmos-clave-simetrica-asimetrica/) Redes Zone.

Maillo, J. (2017). _Sistemas seguros de acceso y transmisión de datos_ (pp. 76-78). RA-MA Editorial.


