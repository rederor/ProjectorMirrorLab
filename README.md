# ProjectorMirrorLab 1.0

Jeden kombajn testowy zamiast kolejnych jednorazowych APK.

## Co można zmieniać w aplikacji

- Rozdzielczość: `800x480`, `640x360`, `480x270`
- FPS: `30`, `24`, `15`, `10`
- Bitrate: `1200000`, `800000`, `500000`, `300000`
- Czekanie na handshake: `3500`, `7000`, `1000`, `0` ms
- Heartbeat:
  - `ACK_ZERO`
  - `IGNORE`
  - `ACK_ZERO_ONCE`
- Pakietowanie:
  - `RAW`
  - `LEN_LE_TOTAL`
  - `LEN_LE_PAYLOAD`
  - `LEN_BE_TOTAL`
  - `LEN_BE_PAYLOAD`
- CSD / SPS/PPS:
  - `AS_PACKET_MODE`
  - `RAW_ALWAYS`
  - `SKIP_CSD`
- Echo pierwszego niezerowego pakietu USB
- Opóźnienie wideo do handshake / timeout
- Wysyłanie SPS/PPS przed klatkami

## Budowanie

Wrzuć zawartość projektu do root repozytorium GitHub.

`Actions → Build debug APK → Run workflow`

Artefakt:

`ProjectorMirrorLab-debug-apk`

## Log

```bash
adb pull /sdcard/Android/data/pl.test1.projectormirrorlab/files/projector_mirror_lab_log.txt
```

## Sensowna pierwsza sekwencja testów

Zostaw większość domyślnie i zmieniaj tylko jedną rzecz naraz.

1. `ACK_ZERO`, `LEN_LE_TOTAL`, echo pierwszego pakietu ON, wait `3500`, `800x480`, `30 fps`.
2. Jeśli EIO szybko: `LEN_LE_PAYLOAD`.
3. Jeśli EIO szybko: `RAW`.
4. Jeśli trwa dłużej, zmniejsz bitrate i fps.
5. Jeśli brak handshake: wait `7000`.
