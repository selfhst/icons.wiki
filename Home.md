The documentation covered on this page outlines the process for deploying a container to reference and colorize [selfh.st/icons](https://selfh.st/icons) via HEX color codes. 

**Note**: _The documentation below is only available for v2.0.0 and later._

## Tags

| Name | Tag |
| :---- | :---- | 
| Latest | `latest` |
| Release | `v2.0.0` `v2.0` `v2` |

## Supported Architectures

The following architectures are supported by this image. Docker will automatically detect the appropriate value for your machine - no special tags are required.

| Architecture | 
| :----: | 
| x86-64 | 
| arm64 | 
| arm/v7 | 

## Volumes

The image is configured to reference remote icons file by default. Users who prefer to host the assets locally should consider one of the following options (not covered in detail in this documentation):

* rsync
* Cloning the repository to a local folder
* External tools like [git-sync](https://github.com/AkashRajpurohit/git-sync)

When hosted locally, users will need to un-comment the volume mount in the docker-compose template below to grant the container access to the icon files.

## docker-compose

```yaml
services:
  selfhst-icons:
    image: ghcr.io/selfhst/icons:latest
    container_name: selfhst-icons
    restart: unless-stopped
    ports:
      - 4050:4050
    environment:
      PORT: 4050
      # Set to 'local' if icon files are hosted locally (requires volume mount) or 'remote' to use jsDelivr CDN
      ICON_SOURCE: remote
      # If icon source is set to local, a folder with this name should exist in the volume mount
      # By default, this is set to 'webp' as not all icons have SVG versions
      STANDARD_ICON_FORMAT: webp
    # Required if ICON_SOURCE is set to 'local'
    # Must point to folder containing local folder of selfh.st/icon files
    volumes:
      - /local/path/to/icons:/app/icons:ro
```

## Environment Variables

| Variable | Default |Description |
| :---- | :----: |:---- |
| PORT | `4050` | Internal port for communicating with the container |
| ICON_SOURCE | `remote` | `remote` or `local`|
| STANDARD_ICON_FORMAT | `webp` | Icon format used when color code not present in URL (`svg`, `png`, `webp`) |

## Reverse Proxy

While out of the scope of this guide, many applications will require users to leverage HTTPS when linking to icons served from the container.

The process to proxy the container and icons is straightforward. A sample Caddyfile configuration has been provided for reference:

`icons.selfh.st {
    reverse_proxy selfhst-icons:4050
}`

## Building Links

After deployment (docker compose up), icons be referenced with the following URL conventions:

| Icon | Link | 
| :---- | :---- |
| Standard | `https://example.com/bookstack` |
| Custom Color | `https://example.com/bookstack/8803fc` |

Note the URL does not accept the '#' portion of HEX color codes.