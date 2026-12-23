# Gimg

Gimg is a Go implementation of [zimg](https://github.com/buaazp/zimg), a lightweight image storage and processing server.

It is fully compatible with zimg's on-disk directory layout and supports both local file storage and SSDB (Redis-protocol) storage. Images can be uploaded over HTTP and retrieved with on-the-fly resizing, cropping and format conversion.

## Features

- HTTP upload and download of images, addressed by MD5
- On-the-fly thumbnail generation (resize / crop / proportion scaling) via URL parameters
- Image info endpoint (`/info?md5=...`)
- Storage backends: local filesystem, SSDB
- Optional memcache layer and ETag support
- Configurable output format and JPEG quality

## Requirements

- Go >= 1.21 (Go modules)
- ImageMagick 7 with MagickWand development headers
  - Ubuntu/Debian: `sudo apt-get install libmagickwand-dev pkg-config`
  - macOS: `brew install imagemagick pkg-config`

## Build

```bash
git clone https://github.com/Leon2012/gimg.git
cd gimg
go build -o gimg ./build
```

## Run

```bash
./gimg --config=./build/conf/config.ini
```

The server listens on the host/port from the `[system]` section of the config file (default `0.0.0.0:4869`).

## Usage

Upload an image:

```bash
curl -F "upload_file=@photo.jpg" http://127.0.0.1:4869/upload
```

The response contains the MD5 of the stored image. Fetch it back, optionally scaled:

```
http://127.0.0.1:4869/<md5>
http://127.0.0.1:4869/<md5>?w=200&h=200
http://127.0.0.1:4869/info?md5=<md5>
```

## Configuration

See [`build/conf/config.ini`](build/conf/config.ini) for all options: listen address, cache headers, ETag, logging, default output format/quality, cache and storage backends.

## License

[Apache-2.0](LICENSE)
