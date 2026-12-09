# hello-docker

A minimal custom Docker image: nginx serving my own `index.html`.

## Build and run

    docker build -t hello-arsen .
    docker run -d --name hello -p 8080:80 hello-arsen

Open http://SERVER_IP:8080 in a browser.

## How it works

- `FROM nginx` starts from the official nginx image.
- `COPY index.html ...` bakes my page into the image at build time.
- The image is immutable: after editing `index.html`, rebuild the image.

## Cleanup

    docker stop hello && docker rm hello
