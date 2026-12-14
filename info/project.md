---
ficha_version: 2
slug: uax-releases
title: uax-releases
version: 1.0.0
owner: SKRIFNA
category: Software
status: activo
visibility: public
featured: false
source: github
repo: skrifna4-lab/uax-releases
branch: main
license: MIT / Open-Source
build: passing
icon: package
images:
  cover: cover.webp
  og: og.jpg
  card: card.webp
diagram:
  title: CANAL DE DISTRIBUCIÓN OTA PARA UAX APK
  footer: GitHub Releases · uax.skrifna.uk · ApkUpdaterPlugin
  nodes:
    - id: rel
      name: uax-releases
      role: GitHub Releases
      tip: Aloja APK firmados y changelogs por versión
    - id: api
      name: Version Manifest
      role: Check OTA
      tip: Compara versionCode instalado vs remoto
      accent: true
    - id: app
      name: UAX Android
      role: ApkUpdaterPlugin
      tip: Descarga e instala actualización en un toque
  edges:
    - from: rel
      to: api
      label: Tag / Asset APK
    - from: api
      to: app
      label: Descarga directa HTTPS
      accent: true
specs:
  platform: GitHub Releases / Android
  delivery: Canal OTA Público
  rating: 5
deliverables:
  - Canal público de descargas verificadas para UAX Android
  - Versionado semántico conectado a ApkUpdaterPlugin
stack:
  - name: Android APK
    ext: .APK
    role: Binarios firmados de distribución
    version: Release
    icon: default
  - name: GitHub Releases
    ext: GH
    role: CDN de artefactos binarios
    version: v1
    icon: default
ecosystem:
  - OTA Updates
  - UAX Ecosystem
  - Android APK
cta:
  title: Iniciar implementación
  badge: Disponible
  text: ¿Necesitas adaptar o desplegar este proyecto en tu propia infraestructura? Solicita soporte directo.
  guarantees:
    - icon: shield
      label: Soporte 1-a-1
    - icon: refresh-cw
      label: Updates incluidos
request_options:
  - Instalación y configuración asistida
  - Despliegue dedicado en VPS / Docker
  - Adaptación personalizada a tu flujo
card:
  summary: Canal público oficial de distribución de releases y paquetes APK para la aplicación móvil UAX.
  tag: Software
  icon: package
---
