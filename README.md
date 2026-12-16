# Vitral

Reproductor personal que arma sets de música nuevos según mis gustos y los hace sonar en Spotify. Proyecto personal, sin fines comerciales.

## Qué hace

- Lee lo que ya escuché: artistas y canciones top, reproducidas recientemente, canciones guardadas, artistas que sigo y, si está conectado, todo el historial de Last.fm.
- Arma cada set con cinco fuentes que se ajustan con sliders: lanzamientos nuevos de mis artistas, artistas parecidos que nunca he oído (vía Last.fm), viaje por décadas en los géneros que elija, comodín de géneros que no suelo oír y una dosis pequeña de favoritas.
- No repite canciones servidas durante N días (30 por defecto), máximo 2 por artista por set y nunca dos seguidas del mismo artista.
- Reproduce en la app de Spotify del celular (Spotify Connect, requiere Premium).
- "Guardar para Mix DJ" crea una playlist privada; en Spotify se abre y se toca Mix → Auto para tener transiciones de DJ.
- Veto de artistas y canciones, botón para guardar en la biblioteca.

## Instalación

1. Publicar este repositorio con GitHub Pages (Settings → Pages → Deploy from branch → `main` / root).
2. En https://developer.spotify.com/dashboard crear una app con Web API y poner como Redirect URI la dirección de Pages, por ejemplo `https://usuario.github.io/vitral/`.
3. Abrir esa dirección en el celular, pegar el Client ID en Ajustes y conectar.
4. En Chrome Android: menú → Agregar a la pantalla principal / Instalar app.
5. Opcional: usuario y API key de Last.fm en Ajustes.

## Límites conocidos

- Spotify no deja que apps externas mezclen el audio ni entrega BPM/tonalidad desde la API para apps nuevas; por eso las transiciones se hacen con Mix dentro de Spotify.
- La API de Spotify en el tier Personal limita la búsqueda a 10 resultados por llamada y pide cuenta Premium al dueño de la app.
- Todo se guarda en el navegador del celular (localStorage). Si se borran los datos del navegador, se pierde la memoria de lo servido.

## Archivos

- `index.html`: toda la app (HTML, CSS y JS).
- `manifest.json`, `sw.js`, `icon-*.png`: para instalarla como app.
