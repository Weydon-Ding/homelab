```mermaid
classDiagram
class seerr
class sonarr
class radarr
class jproxy
class prowlarr
class flaresolverr
class qbittorrent
class transmission
class DownloadClient

<<abstract>> DownloadClient

jellyfin : Trakt

DownloadClient <|-- qbittorrent
DownloadClient <|-- transmission

seerr --> jellyfin
seerr --> sonarr
seerr --> radarr
sonarr --> jproxy
radarr --> jproxy
jproxy --> prowlarr
prowlarr --> flaresolverr
sonarr --> DownloadClient
radarr --> DownloadClient
```