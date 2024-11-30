# Evitar ANRs - Corrutinas

Los cambios en NetworkServiceAdapter durante el sprint anterior nos permitió seguir utilizando las fun getRequest y postRequest

![image](https://github.com/user-attachments/assets/4bb390df-28cb-4156-b329-6e3991b6789b)

para este sprint se implementó un nuevo metodo encargado del post de un album, se hizo uso del postReuqest, garantizando una corrutina cada vez que se crea un albúm.

![image](https://github.com/user-attachments/assets/84f44c71-132d-4658-8ad3-eae758a7b330)


_Repository_

![image](https://github.com/user-attachments/assets/22cbb425-e06a-4583-b761-76fe9a7cdef0)

_ViewModel_

![image](https://github.com/user-attachments/assets/40357d14-da65-4812-9366-21c46054862e)


# Optimizar consumo de memoria - Caching

Para la implementación de cache por medio de HasMap, para este sprint 3 este fue aplicado a toda la lógica del listado de álbumes. Esto nos permite mantener los álbumes en la memoria y evitar llamar continuamente al API, además cada vez que se crea un nuevo álbum, luego de hacer el POST al API se actualiza el cache de álbumes y cuando la aplicación se cierra, este cache se libera para no consumir memoria innecesariamente.

_CacheManager_

Se actualiza el cacheManager con los métodos que soportan el listado de álbumes.

![image](https://github.com/user-attachments/assets/d0fad1d3-929a-4183-a154-ba84283d0985)

para este sprint se hizo una implementación un poco distinta en donde la lógica de cache de álbumes quedo distribuida en el NetworkServiceAdapter, cada vez que se pretende obtener el listado de álbumes, se prioriza el cache.

![image](https://github.com/user-attachments/assets/51394b90-0c50-409b-bb3d-6ebdda96d7ab)

Luego implementamos una instancia del CacheManager en el AlbumViewModel, entonces cada vez que se crea un álbum nuevo, este es añadido al cache.

![image](https://github.com/user-attachments/assets/b342e41a-5768-4cd1-a2e0-f47a958370da)


Toda la implementación del cache se puede ver en el siguiente PR.
[Pull Request Cache Sprint 3](https://github.com/jcsanchezr1/vinilos-app-misw4203-2024-15/pull/43)





