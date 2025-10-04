# Dockerfile para crear una ISO booteable desde el binario generado por cargo bootimage
FROM ubuntu:22.04

RUN apt-get update && \
    apt-get install -y xorriso && \
    rm -rf /var/lib/apt/lists/*

WORKDIR /workspace

# Copia el binario y la carpeta iso_root al contenedor (se hará en el comando docker run)
# ENTRYPOINT para crear la ISO
ENTRYPOINT ["/bin/bash", "-c", "xorriso -as mkisofs -b boot.bin -no-emul-boot -boot-load-size 4 -boot-info-table -o mini_os.iso iso_root"]
