# Instalación y actualizaciones en Debian

> Estado: repositorio oficial previsto, aún no disponible.

## Repositorio APT oficial

Mediatheca prevé ofrecer un repositorio APT firmado,
configurado durante la instalación inicial.

Se admitirán AMD64 y ARM64.

## Actualizaciones manuales

Se utilizarán los comandos habituales de Debian:

    sudo apt update
    sudo apt upgrade

No será necesario descargar manualmente
cada paquete nuevo.

## Actualizaciones automáticas

Se prevé compatibilidad con unattended-upgrades.

El administrador decidirá si desea activarlas.

La instalación no debe modificar las reglas
globales de otros repositorios.

## Conservación de datos

Las actualizaciones deben conservar la configuración,
bibliotecas, usuarios, permisos, favoritos,
historiales y datos del servidor.

Se requiere una copia de seguridad verificada
antes de cualquier migración del esquema
de la base de datos.

Las direcciones de los repositorios, las claves
y los comandos de instalación se publicarán
después de validar los paquetes.

## Véase también

- [Canales de distribución](Canales-ES)
- [Regreso a una versión anterior](Restauracion-ES)
