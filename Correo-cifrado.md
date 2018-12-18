### Notes

  - Llaves públicas son archivos de texto que se intercambian entre
    personas que quieren comunicarse entre sí con correo cifrado.

  - Llaves públicas es intercambio *avant la lettre*. Adriana le da su
    llave pública a Betty. Reciprocamente, Betty le da su llave pública
    a Adriana.
    
    ![](undraw_agreement_aajr.png)

  - Las llaves tienen su propia contraseña. Esta contraseña no tiene
    nada que ver con otras contraseñas que estén usando en su compu.

  - Cuando están escribiendo un correo, Thunderbird les avisa si el
    correo es cifrado.
    
    ![](thunderbird_encrypted_lock_icon.png)

  - Cuando están leyendo un correo, Thunderbird les avisa si el correo
    es cifrado.
    
    ![](thunderbird_read_encrypted_message_icons.png)

### Hacemos correo cifrado con el plugin *Enigmail* de *Thunderbird*

Hay muchos tutoriales en internet. Por
    ejemplo:

  - <https://posteo.de/en/help/how-do-i-encrypt-emails-using-enigmail-in-thunderbird>

  - <https://www.enigmail.net/index.php/en/user-manual/quick-start>

Hay 3 procesos:

1.  Instalar Enigmail

2.  Generar llave pública y llave privada

3.  Intercambiar llaves
públicas

### He configurado el correo cifrado hace varios meses. ¿Cuál es la llave pública?

Dos maneras de hacerlo:

1.  *Hamburger \> Enigmail \> Key Management \> Select myself \> Botón
    derecho \> Export Keys to File \> Export Public Keys Only \> Save*
    
    ![](cual_es_llave_publica_01.gif)

2.  Con este metodo se puede mandar la llave como archivo adjunto *Write
    \> Enigmail \> Attach My Public Key*
    
    ![](cual_es_llave_publica_02.gif)
