---
layout: documentation
title: Docs
---
# Resumen

Con esta documentación podrás utilizar íntegramente la command line interface (cli) para interactuar con nuestra API.
Si cuentas con una experiencia mínima utilizando la línea de comandos de GNU/Linux, no tendrás ningún inconveniente en seguir la documentación.  
**Si necesitas asistencia para la integración de nuestro servicio a tu proyecto, contáctate con nosotros.**
<div id="instalacion"></div>



## Instalación y Configuración constata-cli (GNU/Linux)

###### 1) Descarga el binario

Descarga el binario de constata-cli-linux para utilizar nuestra API.

`wget https://github.com/constata-eu/constata-client/releases/download/rc-2/constata-cli-linux`

###### 2) Otórgale permisos de ejecución:

`chmod +x constata-cli-linux`

###### 3) Ejecuta el binario

`./constata-cli-linux`

###### 4) Generar clave privada

Observarás esto en pantalla, debes seguir las instrucciones para generar tu clave privada antes de continuar, debés seleccionar "Let's create one now":


    Constata's API authenticates you using your own private key.  
     This key is never sent to our servers, and is stored encrypted in your drive.  
     We looked here for a config file named constata_conf.json and couldn't find any.  
     If you already have a config file bring it over, otherwise, we can create one now.


    ? What do you want to do? ›  
    ❯ Let's create one now.  
      Exit for now. I'll bring my config over.

###### 5) Debes introducir tu password de uso habitual (lo solicitará para sellar documentos)

    ? Type a daily password ›

Lo repites:

    ? Repeat password ›


###### 6) Debes introducir un password para la semilla de tu clave (solo se solicitará en caso de que pierdas el acceso a tus llaves):
    ? Type a different password for the master seed ›

Lo repites:

    ? Repeat password ›

###### 7) Observarás el siguiente mensaje, debes anotar las 12 palabras de recuperación de tu clave privada, si pierdes acceso las necesitarás junto al password master seed:

    A file has been created in constata_conf.json with your private key
     encrypted with your daily password.

    Now, we need you to write down these words on paper, in the order they're presented.
    They are your master seed. Don't write down your master seed password though.
    01. silver
    02. nominee
    03. tooth
    04. force
    05. squeeze
    06. aspect
    07. hair
    08. duck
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
<div id="stamp"></div>

### Firmar un documento

###### Para firmar un documento, simplemente ejecutas ./constata-cli-linux stamp *[DOCUMENTO]*  
Por ejemplo:

`./constata-cli-linux stamp mi_certificado.pdf`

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
        }


Aquí hay dos líneas muy importantes: "state" y "document_id". Puedes observar "state": "Draft", esto significa que el boletín en el que está incluido el sellado de tu documento aún no ha sido publicado y se encuentra como draft (borrador). Luego cambiará a submitted (enviado) y, finalmente, será publicado y podrás observar "state: published".  
"document_id" es la cadena de caracteres que identifica a tu documento, puedes observar en nuestra salida d ejemplo "document_id": "12-978ee01df6b3558105de59de795cfaa5e0acf3fc44c8958d81e77c832bc709cd". Nos será de utilidad para hacer consultas sobre el estado de este documento.

***
<div id="show"></div>

### Chequear estado de un documento

###### Para chequear el estado de nuestro documento podemos utilizar el subcomando show seguido del document_id de nuestro documento:

`./constata-cli-linux show "12-978ee01df6b3558105de59de795cfaa5e0acf3fc44c8958d81e77c832bc709cd"`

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
        }

El documento ya no se encuentra en draft, observamos que su estado a cambiado a enviado: ""state": "Submitted"".

***
<div id="list"></div>


### Listar todos los archivos sellados

###### Para listar todos aquellos documentos que hayas sellado, puedes utilizar el subcomando list:

`./constata-cli-linux list`

Solicitará tu password habitual:

`? Enter your password ›`

La salida te mostrará todos los documentos que hayas sellado, se encuentren publicados, enviados o todavía como borrador.

***

<div id="fetch"></div>

### Descarga el certificado


###### Los certificados de Constata se descargan en un html autocontenido.

Esto significa que el certificado html que descargas contiene el documento certificado
(puedes acceder a este sin conexión a Internet) y además lo valida consultando
la API de Constata (con conexión a Internet).

###### Para descargar un certificado utilizas el subcomando fetch-proof seguido del "document_id" y rediriges la salida hacia el nombre que deseas para tu certificado html:

*./constata-cli-linux fetch-proof [DOCUMENT_ID] > [NOMBRE_DEL_CERTIFICADO].html*

Por ejemplo,

`./constata-cli-linux fetch-proof 12-978ee01df6b3558105de59de795cfaa5e0acf3fc44c8958d81e77c832bc709cd > mi_certificado.html`

***

<div id="verification"></div>

### Vincula tu firma a un website


###### Es posible vincular tu firma (public key) con un sitio web que administres.

Para ello debes crear un archivo llamado *miSitio_eu_domain_verification.txt* y guardarlo al nivel raíz de tu sitio.  
Este archivo debe contener el código que obtienes con el subcomando verify-website seguido de la url de tu sitio.

Por ejemplo,

`./constata-cli-linux verify-website https://misitio.eu`

Solicitará tu password habitual:

`? Enter your password ›`

Luego observarás la siguiente salida:

    We have a started the validation process for https://misitio.eu.
     To verify you manage https://misitio.eu we need you create a file at:
     https://misitio.eu/misitio_eu_domain_verification.txt
     The file constents should be:
     H4Rr11PZsWa20INjPpg5G/5AdE5jdkEfetkAFE89k34TnjKzSTQJKW343jkSjasdJv37hi51547357jshdjlmcccZA=

Copias el código que (la última línea de la salida anterior) dentro del archivo *miSitio_eu_domain_verification.txt* y lo alojas en el primer nivel de tu sitio.



######  Estado de la verificación de tu sitio

Para observar el estado de la verificación de tu sitio web, debes utilizar el subcomando website-verifications:

`./constata-cli-linux website-verifications`

***
<div id="multistamp"></div>
# Casos de Uso

Si deseas sellar varios documentos, puede resultar una tarea repetitiva en la que ocupas mucho de tu tiempo. Por ejemplo, si perteneces a una institución educativa y necesitas sellar diplomas o certificados de tus cursos para un número considerable de personas.
En ese caso, puedes utilizar nuestro script constata-multistamp. Se trata de un sencillo script escrito en *bash* que puedes <a href="#!">descargar de nuestro repositorio</a>.  
**Si necesitas asistencia para la integración de nuestro servicio a tu proyecto, contáctate con nosotros.**

***

### Firma múltiples documentos

1) <a href="#!">Descarga</a> constata-multistamp.sh

2) Guárdalo en el mismo directorio en el que se aloja constata-cli-linux.

3) Otórgale permisos de ejecución:

`chdmod +x constata-multistamp`

Para su ejecución, debes pasarle dos argumentos en orden: en primer lugar, el directorio en el que se encuentran todos los documentos a sellar; en segundo lugar, tu password de constata-cli.

    ./constata-multistamp.sh [DIRECTORIO] [PASSWORD]

Veamos un ejemplo. Para evitar rutas absolutas sumamente largas, recomendamos copiar el directorio que contiene los documentos a sellar en el mismo directorio desde el que ejecutas constata-cli. Si nuestra carpeta se llama "diploma", entonces el comando de ejecución es:

`./constata-multistamp diplomas mipassword`

Ya habrás enviado a sellar todos los documentos de tu directorio diplomas. Puedes revisarlo con el subcomando list. Además se ha generado un csv, en este ejemplo diplomas.csv, que contiene el nombre del archivo junto a su document_id y puedes consultar particularmente cada documento gracias al comando show. Este csv creado, podrás utilizarlo para descargar todos los certificados html en un solo para, como se explica en el siguiente punto.

***
<div id="multiproof"></div>

### Descarga múltiples certificados

1) <a href="#!">Descarga</a> constata-multiproof.sh

2) Guárdalo en el mismo directorio en el que se aloja constata-cli-linux.

3) Otórgale permisos de ejecución:

`chdmod +x constata-multiproof`


Para su ejecución, debes pasarle dos argumentos en orden: en primer lugar, archivo .csv en el que se encuentran los datos de los documentos (document_id y nombre). Aquí utilizarás el csv que generó constata-multistamp.sh y fue almacenado en el mismo directorio en el que ejecutaste constata-multistamp; en segundo lugar, tu password de constata-cli:

    ./constata-multiproof.sh [CSV] [PASSWORD]

Veamos un ejemplo. Para evitar rutas absolutas sumamente largas, recomendamos copiar el directorio que contiene los documentos a sellar en el mismo directorio desde el que ejecutas constata-cli. Si nuestro archivo csv se llama "diplomas.csv", entonces el comando de ejecución es:

`./constata-multiproof.sh diplomas.csv mipassword`
