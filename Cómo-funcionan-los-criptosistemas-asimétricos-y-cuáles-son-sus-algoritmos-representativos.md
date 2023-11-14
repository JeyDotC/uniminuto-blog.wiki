_Jeysson Guevara - 13 de noviembre de 2023_

En general, los criptosistemas asimétricos funcionan generando dos claves por cada parte involucrada en la comunicación, una clave privada, que deberá ser mantenida en secreto por el creador de esta, y una pública, que deberá ser entregada a los otros interesados en la comunicación.

El proceso de comunicación consiste en que, el emisor del mensaje toma la clave pública que le ha sido entregada por el destinatario y la utiliza en un algoritmo de encriptación para ofuscar el mensaje. En este punto, el mensaje no podrá ser descifrado por nadie que no tenga la clave privada, por lo que se puede transmitir por un canal inseguro.

Una vez recibido por el destinatario, éste procede a desencriptar el mensaje usando su clave privada.

```mermaid
sequenceDiagram
actor Pedro
actor Jose
```