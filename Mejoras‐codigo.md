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



### Code Análisis

![imagen](https://github.com/WillyBallesteros/MISW-4203-ISAM/assets/124172912/c91ba890-89ba-450b-a3a5-6ce5363fcc04)


C:\proyectos\Q4\Moviles\code\MISW-4203-ISAM\AndroidApp\app\src\main\java\com\example\vinyls_equipo_16\ui\CollectorDetailFragment.kt
Warning:(3, 1) Unused import directive
Warning:(5, 1) Unused import directive
Warning:(10, 1) Unused import directive
Warning:(16, 1) Unused import directive
Warning:(17, 1) Unused import directive
Warning:(57, 12) 'onCreateView' always returns non-null type
Warning:(87, 18) This declaration overrides deprecated member but not marked as deprecated itself. This deprecation won't be inherited in future releases. Please add @Deprecated annotation or suppress. See https://youtrack.jetbrains.com/issue/KT-47902 for details
Warning:(100, 57) Redundant SAM-constructor
Warning:(141, 13) Redundant SAM-constructor
Warning:(164, 13) Function "newInstance" is never used
C:\proyectos\Q4\Moviles\code\MISW-4203-ISAM\AndroidApp\app\src\main\java\com\example\vinyls_equipo_16\ui\AlbumDetailFragment.kt
Warning:(6, 1) Unused import directive
Warning:(24, 1) Unused import directive
Warning:(56, 12) 'onCreateView' always returns non-null type
Warning:(74, 18) This declaration overrides deprecated member but not marked as deprecated itself. This deprecation won't be inherited in future releases. Please add @Deprecated annotation or suppress. See https://youtrack.jetbrains.com/issue/KT-47902 for details
Warning:(83, 24) To get local formatting use `getDateInstance()`, `getDateTimeInstance()`, or `getTimeInstance()`, or use `new SimpleDateFormat(String template, Locale locale)` with for example `Locale.US` for ASCII dates.
Warning:(84, 25) To get local formatting use `getDateInstance()`, `getDateTimeInstance()`, or `getTimeInstance()`, or use `new SimpleDateFormat(String template, Locale locale)` with for example `Locale.US` for ASCII dates.
Warning:(90, 53) Redundant SAM-constructor
Warning:(93, 54) Remove redundant calls of the conversion method
Warning:(131, 13) Redundant SAM-constructor
Warning:(154, 13) Function "newInstance" is never used
C:\proyectos\Q4\Moviles\code\MISW-4203-ISAM\AndroidApp\app\src\main\java\com\example\vinyls_equipo_16\ui\MusicianFragment.kt
Warning:(15, 1) Unused import directive
Warning:(18, 1) Unused import directive
Warning:(33, 12) 'onCreateView' always returns non-null type
Warning:(46, 18) This declaration overrides deprecated member but not marked as deprecated itself. This deprecation won't be inherited in future releases. Please add @Deprecated annotation or suppress. See https://youtrack.jetbrains.com/issue/KT-47902 for details
Warning:(54, 57) Redundant SAM-constructor
Warning:(59, 65) Redundant SAM-constructor
C:\proyectos\Q4\Moviles\code\MISW-4203-ISAM\AndroidApp\app\src\main\java\com\example\vinyls_equipo_16\ui\AlbumFragment.kt
Warning:(17, 1) Unused import directive
Warning:(36, 12) 'onCreateView' always returns non-null type
Warning:(53, 18) This declaration overrides deprecated member but not marked as deprecated itself. This deprecation won't be inherited in future releases. Please add @Deprecated annotation or suppress. See https://youtrack.jetbrains.com/issue/KT-47902 for details
Warning:(60, 54) Redundant SAM-constructor
Warning:(65, 65) Redundant SAM-constructor
C:\proyectos\Q4\Moviles\code\MISW-4203-ISAM\AndroidApp\app\src\main\java\com\example\vinyls_equipo_16\ui\CollectorFragment.kt
Warning:(31, 12) 'onCreateView' always returns non-null type
Warning:(44, 18) This declaration overrides deprecated member but not marked as deprecated itself. This deprecation won't be inherited in future releases. Please add @Deprecated annotation or suppress. See https://youtrack.jetbrains.com/issue/KT-47902 for details
Warning:(52, 58) Redundant SAM-constructor
Warning:(57, 65) Redundant SAM-constructor
C:\proyectos\Q4\Moviles\code\MISW-4203-ISAM\AndroidApp\app\src\main\java\com\example\vinyls_equipo_16\viewmodels\AlbumDetailViewModel.kt
Warning:(42, 21) Variable is never modified, so it can be declared using 'val'
C:\proyectos\Q4\Moviles\code\MISW-4203-ISAM\AndroidApp\app\src\main\java\com\example\vinyls_equipo_16\viewmodels\CollectorDetailViewModel.kt
Warning:(42, 21) Variable is never modified, so it can be declared using 'val'
C:\proyectos\Q4\Moviles\code\MISW-4203-ISAM\AndroidApp\app\src\main\java\com\example\vinyls_equipo_16\ui\MusicianDetailFragment.kt
Warning:(50, 12) 'onCreateView' always returns non-null type
Warning:(65, 18) This declaration overrides deprecated member but not marked as deprecated itself. This deprecation won't be inherited in future releases. Please add @Deprecated annotation or suppress. See https://youtrack.jetbrains.com/issue/KT-47902 for details
Warning:(74, 24) To get local formatting use `getDateInstance()`, `getDateTimeInstance()`, or `getTimeInstance()`, or use `new SimpleDateFormat(String template, Locale locale)` with for example `Locale.US` for ASCII dates.
Warning:(75, 25) To get local formatting use `getDateInstance()`, `getDateTimeInstance()`, or `getTimeInstance()`, or use `new SimpleDateFormat(String template, Locale locale)` with for example `Locale.US` for ASCII dates.
Warning:(81, 56) Redundant SAM-constructor
Warning:(84, 59) Remove redundant calls of the conversion method
Warning:(121, 13) Redundant SAM-constructor
Warning:(144, 13) Function "newInstance" is never used
C:\proyectos\Q4\Moviles\code\MISW-4203-ISAM\AndroidApp\app\src\main\java\com\example\vinyls_equipo_16\network\NetworkServiceAdapter.kt
Warning:(242, 13) Redundant qualifier name
