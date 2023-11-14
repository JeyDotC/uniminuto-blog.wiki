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