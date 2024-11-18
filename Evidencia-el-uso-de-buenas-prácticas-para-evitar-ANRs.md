# Evitar ANRs - Corrutinas

Nosotros optamos por hacer un refactor completo de las fun del NetworkServiceAdapter, alli se implemento el suspendCouritine, incialmente se encasuplo las funciones de getRequest y postRequest y asi reutilizarlas

![image](https://github.com/user-attachments/assets/4bb390df-28cb-4156-b329-6e3991b6789b)

esto permite garantizar el uso de una corutina y la creacion de un hilo independiente para cada request hecho en la aplicación.

Luego se hizo el refactor de cada function, ahora cada uno de estos necesita ser de tipo `suspend fun`
![image](https://github.com/user-attachments/assets/2f252207-3738-4663-8cda-c2645bb00a9c)

Al haber realizado estos cambios, fue necesario modificar los llamados de estas funciones a lo largo de las capas de la aplicación:

_Repository_

![image](https://github.com/user-attachments/assets/903588d1-7856-4033-a4da-163b005a9d80)

_ViewModel_
Para este es necesario la implementación de un bloque `viewModelScope` este con el fin de poder generar un bloque que va ser ejecutado en un hilo diferente al hilo principal, además es necesario para poder implementar un fun de tipo suspend

![image](https://github.com/user-attachments/assets/96e262f6-a95e-4086-a34a-cbd1d827a506)

_Activity_
y finalmente para terminar con toda la implementación de coroutines, fue necesario modificar los bindings del activity y el VieModel esto especificando un bloque de `lifecycleScope`

![image](https://github.com/user-attachments/assets/098d14ab-66a0-47d9-bf7e-d58b39de8469)

toda esta implementación se hizo en todos los activities, VieModel, Repositories y NetworkServiceAdapter de la aplicación, los cambios se pueden ver más claramente en este PR.

[Pull Request Coroutines Sprint 2](https://github.com/jcsanchezr1/vinilos-app-misw4203-2024-15/pull/27/files)

# Optimizar consumo de memoria - Caching
