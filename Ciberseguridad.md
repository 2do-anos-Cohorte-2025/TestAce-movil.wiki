- ## [Plan de Seguridad](https://docs.google.com/document/d/1HM_ztGZIm83eSjkTcrJaQ6LiFvBWff9F/edit?usp=sharing&ouid=104832010654657698512&rtpof=true&sd=true)

- ### Aspectos de ciberseguridad a considerar
>* Debido a fallos en graddle con dependencias para la implementación de un .env, la ip ha sido hardcodeada hasta encontrar una solución alternativa y más segura.
>* Durante la fase de desarrollo de la aplicación, la base de datos permitirá  todos los host (ALLOWED_HOSTS = ['*']). Dicha configuración sera modificada durante el deploy de la base de datos.

- ### Test Cases de Ciberseguridad
    - Lara Gele
        - [TC-IE-07](https://docs.google.com/spreadsheets/d/1H28F6mse43veETeqWimiep322Pli-zCs/edit?gid=1710040107#gid=1710040107&range=A11)
        - [TC-IE-08](https://docs.google.com/spreadsheets/d/1H28F6mse43veETeqWimiep322Pli-zCs/edit?gid=1710040107#gid=1710040107&range=A12)