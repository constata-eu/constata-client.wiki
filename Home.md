# Resumen

Con esta documentación podrás utilizar íntegramente la command line interface (cli) para interactuar con nuestra API.
Si cuentas con una experiencia mínima utilizando la línea de comandos de GNU/Linux, no tendrás ningún inconveniente en seguir la documentación.  


**Si necesitas asistencia para la integración de nuestro servicio a tu proyecto, contáctate con nosotros a través de soporte@constata.eu o en https://constata.eu**


# Instalación y Configuración constata-cli en GNU/Linux

1. Descarga el binario

Descarga el binario de constata-cli-linux para utilizar nuestra API.

[Descargar constata-cli-linux](https://github.com/constata-eu/constata-client#c%C3%B3mo-lo-utilizo)

2. Otórgale permisos de ejecución:

`chmod +x constata-cli-linux`

3. Ejecuta el binario

`./constata-cli-linux`

4. Generar clave privada

Observarás esto en pantalla, debes seguir las instrucciones para generar tu clave privada antes de continuar, debés seleccionar "Let's create one now":


    Constata's API authenticates you using your own private key.  
     This key is never sent to our servers, and is stored encrypted in your drive.  
     We looked here for a config file named constata_conf.json and couldn't find any.  
     If you already have a config file bring it over, otherwise, we can create one now.


    ? What do you want to do? ›  
    ❯ Let's create one now.  
      Exit for now. I'll bring my config over.

5. Debes introducir tu password de uso habitual (lo solicitará para sellar documentos)

    ? Type a daily password ›

Lo repites:

    ? Repeat password ›

6. Debes introducir un password para la semilla de tu clave (solo se solicitará en caso de que pierdas el acceso a tus llaves):

    ? Type a different password for the master seed ›

Lo repites:

    ? Repeat password ›

Observarás el siguiente mensaje. Recuerda tomar nota de las 12 palabras de recuperación de tu clave privada, si pierdes el acceso las necesitarás junto al password master seed:


    A file has been created in constata_conf.json with your private key
    encrypted with your daily password.

    Now, we need you to write down these words on paper, in the order they're presented.
    They are your master seed. Don't write down your master seed password though.
    01. gold
    02. nominee
    03. tooth
    04. force
    05. squeeze
    06. aspect
    07. hair
    08. cat
    09. donate
    10. gaze
    11. class
    12. bundle
    ? Enter your password ›

Ingresas tu password y ¡ya puedes comenzar a utilizar constata-cli para firmar tus documentos!

Verás en pantalla información útil sobre cómo utilizar constata-cli:

    constata_client 0.1.0
    Constata <hola@constata.eu>
    CLI for Constata.eu's Bitcoin timestamping

    USAGE:
        constata_client [OPTIONS] [SUBCOMMAND]

    FLAGS:
        -h, --help       
                Prints help information

        -V, --version    
                Prints version information


    OPTIONS:
        -c, --config <FILE>          
                Sets a custom config file

            --password <PASSWORD>    
                Use this daily password. Will prompt for a password if missing.


    SUBCOMMANDS:
        account-state            Show person's account state including token balance and documents pending to be stamped
        fetch-each-proof         Downloads a ZIP file containing one self validating HTML proof for each document part.
        fetch-proof              Downloads a document's self validating HTML proof. A single HTML for all the document
                                 parts.
        help                     Prints this message or the help of the given subcommand(s)
        list                     List all your documents
        show                     Show a document's timestamping status.
        stamp                    Timestamps a document. Stores a copy in constata's servers.
        verify-website           Starts the process of verifying that your public key manages the given website.Yo must
                                 be able to create a file called 'constata_eu_domain_verification.txt' at the website's
                                 root level.
        website-verifications    Shows the status of your website verification


# Instalación y Configuración constata-cli en MS Windows

1. Descarga el binario

Descarga el binario de constata-cli-win.exe para utilizar nuestra API desde el siguiente link:

[Descargar constata-cli-win.exe](https://github.com/constata-eu/constata-client#c%C3%B3mo-lo-utilizo)

2. Abre una terminal CMD.

3. Ubícate en el directorio que contiene el binario. Por ej., si se encuentra en el directorio Downloads, el comando es

`cd Downloads`

4. Ejecuta el binario para generar las credenciales:

`constata-cli-win.exe`

Observarás esto en pantalla, debes seguir las instrucciones para generar tu clave privada antes de continuar, debés seleccionar "Let's create one now":


    Constata's API authenticates you using your own private key.  
     This key is never sent to our servers, and is stored encrypted in your drive.  
     We looked here for a config file named constata_conf.json and couldn't find any.  
     If you already have a config file bring it over, otherwise, we can create one now.


    ? What do you want to do? ›  
    ❯ Let's create one now.  
      Exit for now. I'll bring my config over.

5. Debes introducir tu password de uso habitual (lo solicitará para sellar documentos)

    ? Type a daily password ›

Lo repites:

    ? Repeat password ›

6. Debes introducir un password para la semilla de tu clave (solo se solicitará en caso de que pierdas el acceso a tus llaves):

    ? Type a different password for the master seed ›

Lo repites:

    ? Repeat password ›

Observarás el siguiente mensaje. Recuerda tomar nota de las 12 palabras de recuperación de tu clave privada, si pierdes el acceso las necesitarás junto al password master seed:


    A file has been created in constata_conf.json with your private key
    encrypted with your daily password.

    Now, we need you to write down these words on paper, in the order they're presented.
    They are your master seed. Don't write down your master seed password though.
    01. gold
    02. nominee
    03. tooth
    04. force
    05. squeeze
    06. aspect
    07. hair
    08. cat
    09. donate
    10. gaze
    11. class
    12. bundle
    ? Enter your password ›

Ingresas tu password y ¡ya puedes comenzar a utilizar constata-cli para firmar tus documentos!

Verás en pantalla información útil sobre cómo utilizar constata-cli:

    constata_client 0.1.0
    Constata <hola@constata.eu>
    CLI for Constata.eu's Bitcoin timestamping

    USAGE:
        constata_client [OPTIONS] [SUBCOMMAND]

    FLAGS:
        -h, --help       
                Prints help information

        -V, --version    
                Prints version information


    OPTIONS:
        -c, --config <FILE>          
                Sets a custom config file

            --password <PASSWORD>    
                Use this daily password. Will prompt for a password if missing.


    SUBCOMMANDS:
        account-state            Show person's account state including token balance and documents pending to be stamped
        fetch-each-proof         Downloads a ZIP file containing one self validating HTML proof for each document part.
        fetch-proof              Downloads a document's self validating HTML proof. A single HTML for all the document
                                 parts.
        help                     Prints this message or the help of the given subcommand(s)
        list                     List all your documents
        show                     Show a document's timestamping status.
        stamp                    Timestamps a document. Stores a copy in constata's servers.
        verify-website           Starts the process of verifying that your public key manages the given website.Yo must
                                 be able to create a file called 'constata_eu_domain_verification.txt' at the website's
                                 root level.
        website-verifications    Shows the status of your website verification


# Instalación y Configuración constata-cli en macOS

1. Descarga el binario

Descarga el binario de constata-cli-macos para utilizar nuestra API.

[Descargar constata-cli-macos](https://github.com/constata-eu/constata-client#c%C3%B3mo-lo-utilizo)


2. Otórgale permisos de ejecución:

`chmod +x constata-cli-macos`

3. Ejecuta el binario

`./constata-cli-macos`

Si sucede el siguiente inconveniente sigue los pasos para resolverlo, de lo contrario sigue al paso 4:  

![imagen](https://user-images.githubusercontent.com/57157439/158182270-eccf4187-d0df-4963-bc74-d1ee059327d6.png)

Solución:

Selecciona el menú **Apple** > **Preferencias del Sistema**, hacer clic en **Seguridad y privacidad** y luego en **General**.


En esta ventana debes hacer click en el candado para que te permita editar y luego click sobre la opción **Permitir siempre**.  

![imagen](https://user-images.githubusercontent.com/57157439/158183193-82ba5569-39a6-4369-b044-b7e84eaeacf1.png)

Ejecuta el binario nuevamente:

`./constata-cli-macos`

4. Generar clave privada

Observarás esto en pantalla, debes seguir las instrucciones para generar tu clave privada antes de continuar, debés seleccionar "Let's create one now":


    Constata's API authenticates you using your own private key.  
     This key is never sent to our servers, and is stored encrypted in your drive.  
     We looked here for a config file named constata_conf.json and couldn't find any.  
     If you already have a config file bring it over, otherwise, we can create one now.


    ? What do you want to do? ›  
    ❯ Let's create one now.  
      Exit for now. I'll bring my config over.

5. Debes introducir tu password de uso habitual (lo solicitará para sellar documentos)

    ? Type a daily password ›

Lo repites:

    ? Repeat password ›

6. Debes introducir un password para la semilla de tu clave (solo se solicitará en caso de que pierdas el acceso a tus llaves):

    ? Type a different password for the master seed ›

Lo repites:

    ? Repeat password ›

Observarás el siguiente mensaje. Recuerda tomar nota de las 12 palabras de recuperación de tu clave privada, si pierdes el acceso las necesitarás junto al password master seed:


    A file has been created in constata_conf.json with your private key
    encrypted with your daily password.

    Now, we need you to write down these words on paper, in the order they're presented.
    They are your master seed. Don't write down your master seed password though.
    01. gold
    02. nominee
    03. tooth
    04. force
    05. squeeze
    06. aspect
    07. hair
    08. cat
    09. donate
    10. gaze
    11. class
    12. bundle
    ? Enter your password ›

Ingresas tu password y ¡ya puedes comenzar a utilizar constata-cli para firmar tus documentos!

Verás en pantalla información útil sobre cómo utilizar constata-cli:

    constata_client 0.1.0
    Constata <hola@constata.eu>
    CLI for Constata.eu's Bitcoin timestamping

    USAGE:
        constata_client [OPTIONS] [SUBCOMMAND]

    FLAGS:
        -h, --help       
                Prints help information

        -V, --version    
                Prints version information


    OPTIONS:
        -c, --config <FILE>          
                Sets a custom config file

            --password <PASSWORD>    
                Use this daily password. Will prompt for a password if missing.


    SUBCOMMANDS:
        account-state            Show person's account state including token balance and documents pending to be stamped
        fetch-each-proof         Downloads a ZIP file containing one self validating HTML proof for each document part.
        fetch-proof              Downloads a document's self validating HTML proof. A single HTML for all the document
                                 parts.
        help                     Prints this message or the help of the given subcommand(s)
        list                     List all your documents
        show                     Show a document's timestamping status.
        stamp                    Timestamps a document. Stores a copy in constata's servers.
        verify-website           Starts the process of verifying that your public key manages the given website.Yo must
                                 be able to create a file called 'constata_eu_domain_verification.txt' at the website's
                                 root level.
        website-verifications    Shows the status of your website verification

***
# Utilizar constata-cli
Si copias y pegas los comandos, recuerda reemplazar constata-cli por el binario de tu sistema operativo: _constata-cli-linux_, _constata-cli-win.exe_ o _constata-cli-macos_  

En MS Windows no es necesario el ./ antes de constata-cli-win.exe

### Sellar un documento

Para sellar un documento, simplemente ejecutas ./constata-cli stamp *[DOCUMENTO]*  
Por ejemplo:

`./constata-cli stamp mi_certificado.pdf`

Una vez presiones ENTER, te solicitará tu clave habitual

`? Enter your password › `

Luego observarás la siguiente salida:

        {
          "bulletin_id": 36,
          "bulletins": {
            "36": {
              "id": 36,
              "started_at": "2021-10-04T16:44:17.124013Z",
              "state": "Draft"
            }
          },
          "id": "12-978ee01df6b3558105de59de795cfaa5e0acf3fc44c8958d81e77c832bc709cd",
          "parts": [
            {
              "content_type": "application/pdf",
              "document_id": "12-978ee01df6b3558105de59de795cfaa5e0acf3fc44c8958d81e77c832bc709cd",
              "friendly_name": "document.pdf",
              "hash": "978ee01df6b3558105de59de795cfaa5e0acf3fc44c8958d81e77c832bc709cd",
              "id": "59200a46b2e904fa46ca1c7c01a13c56ffd109a0853c84b7be5ece186e5caba7",
              "signatures": [
                {
                  "bulletin_id": 36,
                  "document_part_id": "59200a46b2e904fa46ca1c7c01a13c56ffd109a0853c84b7be5ece186e5caba7",
                  "endorsements": [],
                  "id": 80,
                  "pubkey_id": "1No2jACMbYCxqFuekCBW8DyRBmQnY1fiyd",
                  "signature": "H/nDa0nMrZ5gshoRRhvK8sUMcKTBcmUpXuHxNozBzO8OLsB8p1xrQgfcYt8VBRZvxaM0sceaVX99zSptFen4WFg=",
                  "signature_hash": "a6626bfdfa86a861e619bf27876a60ade1b7082bf33fc05d6c2524dc44431e27"
                }
              ],
              "size_in_bytes": 1815374
            }
          ],
          "person_id": 12
          "state": "Accepted"
        }


Aquí hay dos líneas muy importantes: "state" (en "bulletins"{"state:"}) y "document_id". Puedes observar "state": "Draft", esto significa que el boletín en el que está incluido el sellado de tu documento aún no ha sido publicado y se encuentra como draft (borrador). Luego cambiará a submitted (enviado) y, finalmente, será publicado y podrás observar "state: Published".  
"document_id" es la cadena de caracteres que identifica a tu documento, puedes observar en nuestra salida de ejemplo "document_id": "12-978ee01df6b3558105de59de795cfaa5e0acf3fc44c8958d81e77c832bc709cd". Nos será de utilidad para hacer consultas sobre el estado de este documento.

***


### Chequear estado de un documento

Para chequear el estado de nuestro documento podemos utilizar el subcomando `show` seguido del "document_id" de nuestro documento:

`./constata-cli show "12-978ee01df6b3558105de59de795cfaa5e0acf3fc44c8958d81e77c832bc709cd"`

Solicitará tu password

`? Enter your password ›`

        {
          "bulletin_id": 36,
          "bulletins": {
            "36": {
              "hash": "9483d08542e93cc113e2d46484792660902e5c27fdd0400fc42818f88120db30",
              "id": 36,
              "started_at": "2021-10-04T16:44:17.124013Z",
              "state": "Submitted",
              "transaction": "02000000000101c79cf51dd24adeb81d32bcecc27d76cf5451a9c2de286c38bdbfe7ef417849c40100000000ffffffff022202000000000000226a209483d08542e93cc113e2d46484792660902e5c27fdd0400fc42818f88120db305cd80e0000000000160014e0d1765c2746af9a5e0c7e67a9d0a3c996971ece0247304402206c1424e3ee7ecac0882030170b81dc3f6d68b3c1d8ad2c12503eb82f30519b2202205fc89494c97584d5d2b2453f1e644932befc7067632834151ad0ef49157e966b0121023afe241c5a425dd8db699b52e4fb35bd35da00cea4be8304907b9e9c537225ef00000000",
              "transaction_hash": "d07e7246d131e6bf2138cfd25be0b2b52fec197010cbebc4696c24636e4cb392"
            }
          },
          "id": "12-978ee01df6b3558105de59de795cfaa5e0acf3fc44c8958d81e77c832bc709cd",
          "parts": [
            {
              "content_type": "application/pdf",
              "document_id": "12-978ee01df6b3558105de59de795cfaa5e0acf3fc44c8958d81e77c832bc709cd",
              "friendly_name": "document.pdf",
              "hash": "978ee01df6b3558105de59de795cfaa5e0acf3fc44c8958d81e77c832bc709cd",
              "id": "59200a46b2e904fa46ca1c7c01a13c56ffd109a0853c84b7be5ece186e5caba7",
              "signatures": [
                {
                  "bulletin_id": 36,
                  "document_part_id": "59200a46b2e904fa46ca1c7c01a13c56ffd109a0853c84b7be5ece186e5caba7",
                  "endorsements": [],
                  "id": 80,
                  "pubkey_id": "1No2jACMbYCxqFuekCBW8DyRBmQnY1fiyd",
                  "signature": "H/nDa0nMrZ5gshoRRhvK8sUMcKTBcmUpXuHxNozBzO8OLsB8p1xrQgfcYt8VBRZvxaM0sceaVX99zSptFen4WFg=",
                  "signature_hash": "a6626bfdfa86a861e619bf27876a60ade1b7082bf33fc05d6c2524dc44431e27"
                }
              ],
              "size_in_bytes": 1815374
            }
          ],
          "person_id": 12
          "state": "Accepted"
        }

El documento ya no se encuentra en "Draft", observamos que su estado a cambiado a enviado: "state": "Submitted". Una vez sea publicado el boletín, este "state" cambiará a "Published" y será posible descargar el certificado de sello de tiempo.  

**NOTA: No confundir "state" del "bulletin", que se encuentra dentro de "bulletins", con "state" del documento que se encuentra al final de esta salida de ejemplo.

***

### Listar todos los archivos sellados

Para listar todos aquellos documentos que hayas sellado, puedes utilizar el subcomando list:

`./constata-cli list`

Solicitará tu password habitual:

`? Enter your password ›`

La salida te mostrará todos los documentos que hayas sellado, se encuentren publicados, enviados o todavía como borrador.

***


### Descarga el certificado

Los certificados de Constata se descargan en un html autocontenido.

Esto significa que el certificado html que descargas contiene el documento certificado
(puedes acceder a este sin conexión a Internet) y además lo valida consultando a
la API de Constata (con conexión a Internet).

Para descargar un certificado utilizas el subcomando fetch-proof seguido del "document_id" y rediriges la salida hacia el nombre que deseas para tu certificado html:

*./constata-cli fetch-proof [DOCUMENT_ID] > [NOMBRE_DEL_CERTIFICADO].html*

Por ejemplo,

`./constata-cli fetch-proof 12-978ee01df6b3558105de59de795cfaa5e0acf3fc44c8958d81e77c832bc709cd > mi_certificado.html`

***

### Vincula tu firma a un website

Es posible vincular tu firma (public key) con un sitio web que administres.

Para ello debes crear un archivo llamado *miSitio_eu_domain_verification.txt* y guardarlo al nivel raíz de tu sitio.  
Este archivo debe contener el código que obtienes con el subcomando verify-website seguido de la url de tu sitio.

Por ejemplo,

`./constata-cli verify-website https://misitio.eu`

Solicitará tu password habitual:

`? Enter your password ›`

Luego observarás la siguiente salida:

    We have a started the validation process for https://misitio.eu.
     To verify you manage https://misitio.eu we need you create a file at:
     https://misitio.eu/constata_eu_domain_verification.txt
     The file constents should be:
     H4Rr11PZsWa20INjPpg5G/5AdE5jdkEfetkAFE89k34TnjKzSTQJKW343jkSjasdJv37hi51547357jshdjlmcccZA=

Copias el código (la última línea de la salida anterior) dentro del archivo *constata_eu_domain_verification.txt* y lo alojas en el primer nivel de tu sitio.



######  Estado de la verificación de tu sitio

Para observar el estado de la verificación de tu sitio web, debes utilizar el subcomando website-verifications:

`./constata-cli website-verifications`

***

### Chequear estado de tu cuenta

Para chequear el estado de tu cuenta puedes utilizar el subcomando account-state:

`./constata-cli account-state`

Observarás la siguiente salida:

    {
      "invoices": [],
      "missing": "0",
      "parked_count": 0,
      "person_id": 888,
      "token_balance": "444",
      "total_document_count": 47
    }

* invoices: muestra si cuentas con un invoice de pago generado.
* missing: muestra la cantidad de tokens faltantes para sellar los documentos en estado "parked".
* parked_count: muestra la cantidad de documentos que no han sido aceptados al no contar con tokens suficientes.
* person_id: muestra el número de identificación de cuenta.
* token_balance: muestra la cantidad de tokens disponibles para la cuenta.
* total_document_count: muestra el total de documentos que han sido sellados.



***

# Casos de Uso

## Sellar y descargar múltiples documentos

Si deseas sellar varios documentos, puede resultar una tarea repetitiva en la que ocupas mucho de tu tiempo. Por ejemplo, si perteneces a una institución educativa y necesitas sellar diplomas o certificados de tus cursos para un número considerable de personas.
En ese caso, puedes utilizar nuestros scripts constata-multistamp.sh y constata-multiproof.sh. Son dos scripts muy sencillos escritos en *bash* que puedes [copiar o descargar desde aquí](https://github.com/constata-eu/constata-client/tree/main/How%20to's/constata-multistamp). Allí también cuentas con la documentación necesaria para utilizarlos.

***

# Tabla de Compatibilidades del Certificado de Sello de Tiempo  


![imagen](https://user-images.githubusercontent.com/57157439/158419041-35894c1e-2335-4878-b675-668e923367ed.png)


