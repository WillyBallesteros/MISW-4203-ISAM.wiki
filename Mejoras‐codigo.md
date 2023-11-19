## Mejoras al código

A continuación se realacionan las mejoras al código sugeridas por diferentes herramientas android, entre ellas algunas lint y compilador

### Compilador:

![imagen](https://github.com/WillyBallesteros/MISW-4203-ISAM/assets/124172912/8b2d6592-34e6-4ceb-ab9c-de3623dd42f5)


Task :app:compileDebugKotlin
w: file:///C:/proyectos/Q4/Moviles/otros/borrrar/MISW-4203-ISAM/AndroidApp/app/src/main/java/com/example/vinyls_equipo_16/network/NetworkServiceAdapter.kt:98:45 Variable 'trackItem' initializer is redundant

w: file:///C:/proyectos/Q4/Moviles/otros/borrrar/MISW-4203-ISAM/AndroidApp/app/src/main/java/com/example/vinyls_equipo_16/network/NetworkServiceAdapter.kt:128:45 Variable 'albumItem' initializer is redundant

w: file:///C:/proyectos/Q4/Moviles/otros/borrrar/MISW-4203-ISAM/AndroidApp/app/src/main/java/com/example/vinyls_equipo_16/network/NetworkServiceAdapter.kt:143:45 Variable 'prizeItem' initializer is redundant

w: file:///C:/proyectos/Q4/Moviles/otros/borrrar/MISW-4203-ISAM/AndroidApp/app/src/main/java/com/example/vinyls_equipo_16/network/NetworkServiceAdapter.kt:176:47 Variable 'commentItem' initializer is redundant

w: file:///C:/proyectos/Q4/Moviles/otros/borrrar/MISW-4203-ISAM/AndroidApp/app/src/main/java/com/example/vinyls_equipo_16/network/NetworkServiceAdapter.kt:187:57 Variable 'favoritePerformerItem' initializer is redundant

w: file:///C:/proyectos/Q4/Moviles/otros/borrrar/MISW-4203-ISAM/AndroidApp/app/src/main/java/com/example/vinyls_equipo_16/network/NetworkServiceAdapter.kt:202:54 Variable 'collectorAlbumItem' initializer is redundant

w: file:///C:/proyectos/Q4/Moviles/otros/borrrar/MISW-4203-ISAM/AndroidApp/app/src/main/java/com/example/vinyls_equipo_16/ui/AlbumDetailFragment.kt:75:15 'onActivityCreated(Bundle?): Unit' is deprecated. Deprecated in Java

w: file:///C:/proyectos/Q4/Moviles/otros/borrrar/MISW-4203-ISAM/AndroidApp/app/src/main/java/com/example/vinyls_equipo_16/ui/AlbumDetailFragment.kt:92:30 Type mismatch: inferred type is Date? but Date was expected

w: file:///C:/proyectos/Q4/Moviles/otros/borrrar/MISW-4203-ISAM/AndroidApp/app/src/main/java/com/example/vinyls_equipo_16/ui/AlbumDetailFragment.kt:154:41 Parameter 'param2' is never used

w: file:///C:/proyectos/Q4/Moviles/otros/borrrar/MISW-4203-ISAM/AndroidApp/app/src/main/java/com/example/vinyls_equipo_16/ui/AlbumFragment.kt:53:15 'onActivityCreated(Bundle?): Unit' is deprecated. Deprecated in Java

w: file:///C:/proyectos/Q4/Moviles/otros/borrrar/MISW-4203-ISAM/AndroidApp/app/src/main/java/com/example/vinyls_equipo_16/ui/CollectorDetailFragment.kt:88:15 'onActivityCreated(Bundle?): Unit' is deprecated. Deprecated in Java

w: file:///C:/proyectos/Q4/Moviles/otros/borrrar/MISW-4203-ISAM/AndroidApp/app/src/main/java/com/example/vinyls_equipo_16/ui/CollectorDetailFragment.kt:164:41 Parameter 'param2' is never used

w: file:///C:/proyectos/Q4/Moviles/otros/borrrar/MISW-4203-ISAM/AndroidApp/app/src/main/java/com/example/vinyls_equipo_16/ui/CollectorFragment.kt:44:15 'onActivityCreated(Bundle?): Unit' is deprecated. Deprecated in Java

w: file:///C:/proyectos/Q4/Moviles/otros/borrrar/MISW-4203-ISAM/AndroidApp/app/src/main/java/com/example/vinyls_equipo_16/ui/MusicianDetailFragment.kt:66:15 'onActivityCreated(Bundle?): Unit' is deprecated. Deprecated in Java

w: file:///C:/proyectos/Q4/Moviles/otros/borrrar/MISW-4203-ISAM/AndroidApp/app/src/main/java/com/example/vinyls_equipo_16/ui/MusicianDetailFragment.kt:83:30 Type mismatch: inferred type is Date? but Date was expected

w: file:///C:/proyectos/Q4/Moviles/otros/borrrar/MISW-4203-ISAM/AndroidApp/app/src/main/java/com/example/vinyls_equipo_16/ui/MusicianDetailFragment.kt:144:41 Parameter 'param2' is never used

w: file:///C:/proyectos/Q4/Moviles/otros/borrrar/MISW-4203-ISAM/AndroidApp/app/src/main/java/com/example/vinyls_equipo_16/ui/MusicianFragment.kt:46:15 'onActivityCreated(Bundle?): Unit' is deprecated. Deprecated in Java

w: file:///C:/proyectos/Q4/Moviles/otros/borrrar/MISW-4203-ISAM/AndroidApp/app/src/main/java/com/example/vinyls_equipo_16/ui/data/LoginDataSource.kt:11:15 Parameter 'username' is never used
w: file:///C:/proyectos/Q4/Moviles/otros/borrrar/MISW-4203-ISAM/AndroidApp/app/src/main/java/com/example/vinyls_equipo_16/ui/data/LoginDataSource.kt:11:33 Parameter 'password' is never used

w: file:///C:/proyectos/Q4/Moviles/otros/borrrar/MISW-4203-ISAM/AndroidApp/app/src/main/java/com/example/vinyls_equipo_16/viewmodels/AlbumDetailViewModel.kt:20:23 Unnecessary non-null assertion (!!) on a non-null receiver of type MutableLiveData<AlbumDetail>

w: file:///C:/proyectos/Q4/Moviles/otros/borrrar/MISW-4203-ISAM/AndroidApp/app/src/main/java/com/example/vinyls_equipo_16/viewmodels/AlbumDetailViewModel.kt:43:27 Unnecessary safe call on a non-null receiver of type MutableLiveData<AlbumDetail>

w: file:///C:/proyectos/Q4/Moviles/otros/borrrar/MISW-4203-ISAM/AndroidApp/app/src/main/java/com/example/vinyls_equipo_16/viewmodels/CollectorDetailViewModel.kt:20:27 Unnecessary non-null assertion (!!) on a non-null receiver of type MutableLiveData<CollectorDetail>

w: file:///C:/proyectos/Q4/Moviles/otros/borrrar/MISW-4203-ISAM/AndroidApp/app/src/main/java/com/example/vinyls_equipo_16/viewmodels/CollectorDetailViewModel.kt:43:31 Unnecessary safe call on a non-null receiver of type MutableLiveData<CollectorDetail>

w: file:///C:/proyectos/Q4/Moviles/otros/borrrar/MISW-4203-ISAM/AndroidApp/app/src/main/java/com/example/vinyls_equipo_16/viewmodels/MusicianDetailViewModel.kt:17:26 Unnecessary non-null assertion (!!) on a non-null receiver of type MutableLiveData<MusicianDetail>

Task :app:compileDebugAndroidTestKotlin
w: file:///C:/proyectos/Q4/Moviles/otros/borrrar/MISW-4203-ISAM/AndroidApp/app/src/androidTest/java/com/example/vinyls_equipo_16/GenericIdlingResource.kt:31:28 The corresponding parameter in the supertype 'Observer' is named 'value'. This may cause problems when calling this function with named arguments.
