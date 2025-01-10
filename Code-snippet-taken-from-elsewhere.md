# Spotify

## Web playback SDK

Afin de pouvoir ecouter la musique directement depuis Vinyl, nous avons utilisé le système de Playback fourni par Spotify.

Pour ce faire, nous avons utilisé le SDK officiel et nous nous sommes basés sur leur documentation:
- [Playback SDK](https://developer.spotify.com/documentation/web-playback-sdk)

Cela nous permet de faire passer le flux du son sur le navigateur.

## Web API

Afin de faire communiquer Vinyl avec Spotify, nous avons opté pour un SDK utilisant l'API de Spotify, permettant à la fois de faciliter son utilisation mais aussi de gagner du temps.

Pour ce faire, nous nous sommes basés sur la documentation du SDK ainsi que celle de la web API:
- [Web API](https://developer.spotify.com/documentation/web-api)
- [SDK](https://github.com/spotify/spotify-web-api-ts-sdk)

Celle-ci nous permets de s'authentifier, ajouter de la musique dans la queue, mettre sur pause ainsi que de lancé une musique.

