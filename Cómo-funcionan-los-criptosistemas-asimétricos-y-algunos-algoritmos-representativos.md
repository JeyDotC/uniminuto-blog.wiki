_Jeysson Guevara - 13 de noviembre de 2023_

En general, los criptosistemas asimétricos funcionan generando dos claves por cada parte involucrada en la comunicación, una clave privada, que deberá ser mantenida en secreto por el creador de esta, y una pública, que deberá ser entregada a los otros interesados en la comunicación.

El proceso de comunicación consiste en que, el emisor del mensaje toma la clave pública que le ha sido entregada por el destinatario y la utiliza en un algoritmo de encriptación para ofuscar el mensaje. En este punto, el mensaje no podrá ser descifrado por nadie que no tenga la clave privada, por lo que se puede transmitir por un canal inseguro.

Una vez recibido por el destinatario, éste procede a desencriptar el mensaje usando su clave privada.

A continuación, se presenta un diagrama de secuencias donde se ilustra la comunicación entre dos participantes que han compartido previamente claves públicas:

```mermaid
sequenceDiagram
box PC de Pedro
actor Pedro
participant PrP as Clave Privada Pedro
participant PuJ as Clave Pública Jose
end
participant C as Canal inseguro
box PC de Jose
participant PuP as Clave Pública Pedro
participant PrJ as Clave Privada Jose
actor Jose
end

rect rgb(221, 251, 255)
note right of Pedro: Pedro Saluda a Jose
Pedro->>+PuJ: Encriptar Mensaje ("Hola")
PuJ-->>-Pedro: Mensaje Encriptado ("...")
Pedro->>C: Enviar Mensaje ("...")
C->>Jose: Entregar Mensaje ("...")
Jose->>+PrJ: Descifrar Mensaje ("...")
PrJ-->>-Jose: Mensaje ("Hola")
end

rect rgb(255, 250, 222)
note left of Jose: Jose Contesta a Pedro
Jose->>+PuP: Encriptar Mensaje ("Cómo estás?")
PuP-->>-Jose: Mensaje Encriptado ("...")
Jose->>C: Enviar Mensaje ("...")
C->>Pedro: Entregar Mensaje ("...")
Pedro->>+PrP: Descifrar Mensaje ("...")
PrP-->>-Pedro: Mensaje ("Cómo estás?")
end
```

## Algunos algoritmos representativos

### RSA

Éste algoritmo recibe su nombre a partir de sus creadores: **R**ivest, **S**hamir y **A**dleman.

Es uno de los algoritmos más utilizados, ya que es relativamente simple de implementar a la vez que provee un buen nivel de seguridad. Su mecanismo para la generación de claves es el uso de grandes números primos. Su fortaleza radica principalmente en lo difícil que es derivar la clave privada a partir de la clave pública, ya que el problema matemático asociado a dichos números es, de momento, computacionalmente intratable (Maillo, 2017, p. 79).

### ELGAMAL

Desarrollado por Taher ElGamal (de ahí su nombre), es un algoritmo principalmente ideado para la firma digital, pero que acabó siendo utilizado para proteger información, ampliamente utilizado para protocolos de correo electrónico. Su fortaleza se basa en el problema del cálculo logarítmico discreto, el cual no puede ser resuelto sin el conocimiento de la clave privada, brindando un alto nivel de seguridad.

## Referencias

Maillo, J. (2017). _Sistemas seguros de acceso y transmisión de datos_. RA-MA Editorial.
