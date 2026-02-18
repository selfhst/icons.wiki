The documentation covered on this page outlines the process for deploying a container to reference and colorize [selfh.st/icons](https://selfh.st/icons) via HEX color codes. 

**Note**: _The documentation below assumes users are deploying the latest container version._

## AI Disclaimer

This project leverages AI to assist with development. Code contributions generated or modified with the help of AI tools are reviewed and tested by maintainers before release.

## Tags

| Name | Tag |
| :---- | :---- | 
| Latest | `latest` |
| Release | `3.2.0`, `3.2`, `3` |

## Supported Architectures

The following architectures are supported by this image. Docker will automatically detect the appropriate value for your machine - no special tags are required.

| Architecture | 
| :----: | 
| x86-64 | 
| arm64 | 
| arm/v7 | 

## Icon Files

The image is configured to reference remote icons file by default. Users who prefer to host the assets locally should consider one of the following options (not covered in detail in this documentation):

* rsync
* Cloning the repository to a local folder
* External tools like [git-sync](https://github.com/AkashRajpurohit/git-sync)

When hosted locally, users will need to un-comment the volume mount(s) in the detailed docker-compose template below to grant the container access to the icon files.

## docker-compose

By default, no environment variables or volume mounts are required to deploy the container:

```yaml
services:
  selfhst-icons:
    image: ghcr.io/selfhst/icons:latest
    container_name: selfhst-icons
    restart: unless-stopped
    ports:
      - 4050:4050
```

Additional customization can be achieved through several optional variables and volume mounts:

```yaml
services:
  selfhst-icons:
    image: ghcr.io/selfhst/icons:latest
    container_name: selfhst-icons
    restart: unless-stopped
    ports:
      - 4050:4050
    environment:

      # Specify a different internal port for communication with the application
      PORT: 4050

      # Specify a primary custom icon color to easily apply or update icons in bulk
      # Note: See the 'Building Links' section below for how to reference the primary color in URLs
      PRIMARY_COLOR: 0f60d9

      # Set to 'local' to use local icon files (requires volume mount)
      ICON_SOURCE: remote

      # Specify a remote URL to serve icons from somewhere other than this repository
      # Note: The URL must serve paths for /svg and the STANDARD_ICON_FORMAT below from its root
      REMOTE_URL: https://cdn.jsdelivr.net/gh/selfhst/icons@main

      # Specify an icon format to use when a custom color is not specified
      # By default, this is set to 'webp' as not all icons have SVG versions
      STANDARD_ICON_FORMAT: webp

    # Volumes are only required if ICON_SOURCE is set to 'local'
    volumes:
      - /local/path/to/svg:/app/icons/svg:ro  # Always required if ICON_SOURCE is 'local'
      - /local/path/to/png:/app/icons/png:ro  # Only required if ICON_SOURCE is 'local' and STANDARD_ICON_FORMAT is 'png'
      - /local/path/to/webp:/app/icons/webp:ro  # Only required if ICON_SOURCE is 'local' and STANDARD_ICON_FORMAT is 'webp'
      - /local/path/to/avif:/app/icons/avif:ro  # Only required if ICON_SOURCE is 'local' and STANDARD_ICON_FORMAT is 'avif'
      - /local/path/to/ico:/app/icons/ico:ro  # Only required if ICON_SOURCE is 'local' and STANDARD_ICON_FORMAT is 'ico'
      - /local/path/to/custom:/app/icons/custom:ro  # Optional mount for custom local icons
```

## Environment Variables

| Variable | Default |Description |
| :---- | :----: |:---- |
| `PORT` | `4050` | Internal port for communicating with the container |
| `PRIMARY COLOR` | `none` | HEX color code variable for easily applying a single color in bulk from the `/primary` path |
| `ICON_SOURCE` | `remote` | Set `local` to leverage local icon files (requires volume mounts) |
| `REMOTE_URL` | `https://cdn.jsdelivr.net/gh/selfhst/icons@main` | Remote URL for icons when not using local files |
| `STANDARD_ICON_FORMAT` | `webp` | Default format when a color code is not specified (`svg`, `png`, `webp`, `avif`, `ico`) |

## Reverse Proxy

While out of the scope of this guide, many applications will require users to leverage HTTPS when linking to icons served from the container.

The process to proxy the container and icons is straightforward. A sample Caddyfile configuration has been provided for reference.

```
icons.selfh.st {
    reverse_proxy selfhst-icons:4050  
}
```

## Building Links

After deployment (docker compose up), icons can be referenced with the following URL conventions:

| Icon | Link | Result |
| :---- | :---- | :---- |
| Standard | `https://example.com/bookstack` | Serves a standard icon without a custom color |
| Primary Color | `https://example.com/bookstack/primary` | Applies the custom color specified by the `PRIMARY_COLOR` variable |
| Custom Color | `https://example.com/bookstack/8803fc` | Applies a custom color via HEX color code |
| Custom Icon | `https://example.com/custom/bookstack.png` | Serves an icon from a user's custom collection |