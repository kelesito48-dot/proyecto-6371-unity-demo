# Proyecto 6371

Juego incremental de excavación en 3D para una a ocho personas. Empiezas abriendo un círculo de tierra con las manos, en un valle alpino, y terminas a 6.371 km de profundidad, en el centro de la Tierra.

Este repositorio publica solo el juego ya compilado para Windows, sus instrucciones y sus licencias. El código fuente no está aquí.

## Descargar y jugar

1. Descarga el ZIP de la última versión en **Releases** y el archivo `.sha256` que lo acompaña.
2. Comprueba la descarga en PowerShell y compara el resultado con el archivo `.sha256`:
   `Get-FileHash .\Proyecto6371_v0.13.0_Windows_x64.zip -Algorithm SHA256`
3. Extrae el ZIP completo y abre `Proyecto 6371.exe`. No tiene instalador ni pide permisos de administrador.

Windows puede avisar que no reconoce la aplicación, porque el ejecutable no está firmado.

**Solo hace falta una vez.** Desde la 0.12.1 el juego avisa cuando hay una versión nueva y se actualiza en su misma carpeta, bajando solo lo que cambió. También está en el menú principal, **Buscar actualizaciones**. Se puede apagar en Ajustes, Juego.

**Requisitos:** Windows 10 u 11 de 64 bits, una tarjeta gráfica con DirectX 11 o posterior y 2,5 GB libres para el juego extraído, aparte del ZIP.

Se midió en un solo equipo (Ryzen 7 7800X3D y RTX 4070 Ti, a 1080p). No se ha probado en equipos modestos ni en portátiles: ahí conviene empezar en el nivel gráfico Bajo.

## Qué hay

- Una historia de minuto y medio para empezar, que se puede saltar, y una foto del grupo en la que cada quien arregla su personaje. Sigue mientras bajas, con llamadas por radio, una decisión y tres finales.
- Un personaje que se cambia entero: alto o enano, flaco, gordo o musculoso, con su cara, pelo, barba, ropa, gorros, accesorios y colores.
- Diez estratos con sus propias rocas y minerales, con criaturas a partir del segundo, cavernas enormes con cáscara y escenas escondidas, 83 piezas de colección y una pelea final en el centro.
- Huecos redondos o cuadrados (tecla Alt), de cualquier tamaño, para hacer túneles o salas con el suelo plano donde montar tu base.
- Diez herramientas que se abren con dinero y, desde la tercera, con piezas de las criaturas que vences; cuatro armas y cuatro robots, todos con mejoras, y módulos de campo con una ficha que explica cada uno.
- Un árbol de mejoras para todo el grupo, con cinco ramas y mejoras que suben de nivel según bajas.
- Un traje de profundidad con 21 mejoras, del basalto al centro, que se ve puesto en todo el grupo. Sus planos están en campamentos escondidos que delatan un haz de luz y una campanilla.
- Batallas dentro de las cavernas, con escudo, cinco movimientos de espada y su propia rama de mejoras, además de guardia, parada, esquiva y fijar objetivo. Hay catorce especies de criaturas, más grandes y rápidas cuanto más abajo, y avisan antes de golpear. Un bestiario guarda las que vas viendo.
- Un jetpack que se mejora y un cable para viajar: no hay ascensor. Q lleva a la estación; mantenla para elegir destino, incluido un amigo o el punto más hondo de tu grupo.
- Un valle alpino para descansar: rancho con animales que puedes acariciar y cuidar, aldea, lago, un club con cinco juegos de mesa, tragamonedas y una barra, una torre con instrumentos para tocar y un recorrido de saltos con cronómetro.
- Primera y tercera persona (tecla Bloq Mayús) y un mapa vertical de toda la expedición (tecla M).
- Diez emotes para el grupo (tecla Z), del saludo al trompo, con dos de humor gamberro: regar a tus amigos y fumar mientras picas. Los robots se suman a algunos. En la misma rueda hay dieciocho muecas.
- Cinco niveles gráficos, de Muy bajo a Ultra.
- Volcanes que estallan, criaturas con barra de vida que sueltan mineral, y una mochila que se queda donde caes, con la mitad de lo que llevabas.
- Cooperativo por dirección IP, en red local o con Tailscale, con contraseña opcional, sala de espera, voz para todo el grupo y lista de jugadores con país y ping. El juego no tiene servidores ni cuentas; lo único que consulta por su cuenta es si hay una versión nueva en este repositorio.

Para jugar por internet, quien aloja tiene que compartir su equipo de Tailscale con cada amigo o invitarlo a su red. Los pasos, los controles y qué hacer si no conecta están en `README_JUGAR_ES.txt`, dentro del ZIP.

## Licencias

Los recursos de terceros son CC0 u OFL. La lista completa está en `LICENCIAS_TERCEROS.txt`, dentro del ZIP. Unity es una marca de Unity Technologies.
