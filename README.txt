Free Fire: Winterlands 1.135.1 (versionCode 2019121489) - libil2cpp.so + global-metadata.dat
====================================================================================================
Fonte: APKMirror (bundle .apkm, variante arm64-v8a + armeabi-v7a, nodpi, Android 5.0+)
Pacote: com.dts.freefireth
Arquivo baixado: com.dts.freefireth_1.135.1-2019121489_2arch_1feat_apkmirror.com.apkm
Tamanho do bundle: 511399497 bytes (487.71 MB)
SHA-256 do bundle: 6e9accd2084b481a7ed22b8b87ff041834d540b38b552d6f5f57684d71fac887 (confere com o publicado no APKMirror)
Upload APKMirror: 2026-12-16 05:05 UTC

Arquivos extraidos:
- libil2cpp.so: caminho no bundle split_config.arm64_v8a.apk > lib/arm64-v8a/libil2cpp.so
- global-metadata.dat: caminho no bundle split_asset_pack_install_time.apk > assets/bin/Data/Managed/Metadata/global-metadata.dat

libil2cpp.so: 181263608 bytes (181.26 MB / 172.87 MiB)
  SHA-256 original: 53aea63448c2e7b35a7bbcf6987254e5179c592ccb02c323f713bc69007c63a7
global-metadata.dat: 45767356 bytes (45.77 MB / 43.65 MiB)
  SHA-256 original: a7e0df475c8f0a589759bac55221127a7aeeab83f23a770960e47460a4170e6c

Partes (maximo 25000000 bytes cada, para caber no limite do GitHub):
  global-metadata.dat.part01: 25000000 bytes  SHA-256 f3ea392bbc8d874515319b5bd54d22838cf48242112eae16e985015772fbe9b7
  global-metadata.dat.part02: 20767356 bytes  SHA-256 98656abf9c9d8444213641a7bebf5429b3ab971abee55bf227b29458252ca06a
  libil2cpp.so.part01: 25000000 bytes  SHA-256 3b617608b1b48015d87c14a31d2c69201c8c445bf1098c2775545a1c87a3c4ea
  libil2cpp.so.part02: 25000000 bytes  SHA-256 c72ff4c9fb0370c53264caf16fe60a40c7a29e467ff26cc736a54b5238a1a7ec
  libil2cpp.so.part03: 25000000 bytes  SHA-256 88ba5e76ba1451c5e3fe030a5b16ace81c25b880761d89374c4adc16051c562d
  libil2cpp.so.part04: 25000000 bytes  SHA-256 77d03c910ee62d1b0de4ec86389e187833c9182371e257951bbdf3c799f9a141
  libil2cpp.so.part05: 25000000 bytes  SHA-256 279be0cf48fced8a4128e0abb97b6e24e4c21966008656ef0ebb536101d9a448
  libil2cpp.so.part06: 25000000 bytes  SHA-256 de5c264f5b0c9f56545b7d16102932d39dd9f688d65cba1e0642049f486a2ecb
  libil2cpp.so.part07: 25000000 bytes  SHA-256 be2bd65205eb6cad93243dac73a79e13dacb9bd5bab627a8502c49955d6eb6d2
  libil2cpp.so.part08: 6263608 bytes  SHA-256 c62223b5afbb96152aeadb825d0bd633792e56b0f92790a35d43832bb32fd005

Remontagem - Windows (cmd, dentro da pasta das partes):
  copy /b libil2cpp.so.part01+libil2cpp.so.part02+libil2cpp.so.part03+libil2cpp.so.part04+libil2cpp.so.part05+libil2cpp.so.part06+libil2cpp.so.part07+libil2cpp.so.part08 libil2cpp.so
  copy /b global-metadata.dat.part01+global-metadata.dat.part02 global-metadata.dat

Remontagem - Linux/macOS (dentro da pasta das partes):
  cat libil2cpp.so.part01 libil2cpp.so.part02 libil2cpp.so.part03 libil2cpp.so.part04 libil2cpp.so.part05 libil2cpp.so.part06 libil2cpp.so.part07 libil2cpp.so.part08 > libil2cpp.so
  cat global-metadata.dat.part01 global-metadata.dat.part02 > global-metadata.dat

Conferencia depois de remontar:
  Windows: certutil -hashfile libil2cpp.so SHA256
  Linux/macOS: sha256sum libil2cpp.so global-metadata.dat
  Os hashes tem que bater com os SHA-256 originais acima.

Verificacao feita na extracao (2026-12-29): cat das partes | sha256sum bateu com o original nos dois arquivos.
