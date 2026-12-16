# Calibre Keep Awake: a KOReader plugin

Keeps your e-reader or tablet awake **only while KOReader is connected to the calibre wireless server**. When the connection ends, the device goes back to KOReader's normal sleep behavior.

It fixes a common problem with large wireless transfers from calibre: the device dozes off in the middle of the transfer, Wi-Fi goes down and calibre loses the connection.

## ✅ Tested devices

| Device | OS / firmware | KOReader | Stays awake while connected | Back to normal after disconnect |
|---|---|---|---|---|
| **Amazon Kindle Colorsoft** | Kindle firmware (jailbroken) | v2026.07.2 | ✅ Verified | ✅ Verified |
| **Samsung Galaxy Tab S10 FE** (SM-X520) | Android 16 | v2026.07.1 | ✅ Verified | ✅ Verified |
| **Bigme B6** (e-ink; model ID "HiBreak") | Android 14 | v2026.07.2 | ✅ Verified (needs *modify system settings*, see below) | ✅ Verified |

*"Verified" means the device log and system state were checked during a real calibre wireless session in November 2026. The Bigme B6 was re-tested unplugged in December 2026: the first version did not keep it awake, the current one does.*

Other Kindles and Android devices running a recent KOReader should behave the same way, because the plugin uses the same mechanisms on every model. Kobo and other platforms have a generic fallback that has **not** been tested.

## What it does

The plugin hooks into the start and end of the calibre connection in KOReader's built-in calibre plugin. It does not change calibre's code or any other part of KOReader.

| Platform | While connected to calibre | After disconnecting |
|---|---|---|
| **Android** | Keeps the screen on (`android.timeout.set(-1)`), the same mechanism as KOReader's own *Screen timeout* setting. If KOReader may modify system settings, also raises the system screen timeout to 24 h | Puts back both screen timeouts that were active before |
| **Kindle** | Blocks the Kindle screensaver (`lipc-set-prop com.lab126.powerd preventScreenSaver 1`), the same command as KOReader's built-in *Keep alive* plugin, and pauses KOReader's auto suspend | Puts back the previous screensaver value and auto suspend setting, and restarts the auto suspend timer |
| **Others** (Kobo, etc. — untested) | Pauses KOReader's auto suspend and prevents standby | Restores both |

- **When the connection ends:** settings come back whether you disconnect, calibre closes the connection, the connection times out or it fails to start.
- **If you already use *Keep alive*:** it stays on after you disconnect from calibre.
- **If KOReader exits during a connection:** the plugin restores everything first. On Android, if KOReader is killed instead, the previous system screen timeout is restored the next time KOReader starts.
- **If a future KOReader update changes the calibre plugin:** this plugin does nothing and writes a warning to the log. It never crashes KOReader.

## Installation

1. Download this repository (**Code → Download ZIP**) or clone it.
2. Copy the `calibrekeepawake.koplugin` folder into KOReader's `plugins` folder:
   - **Android:** `/sdcard/koreader/plugins/`
   - **Kindle:** `/mnt/us/koreader/plugins/` (the `koreader/plugins` folder over USB or MTP)
3. Restart KOReader.

You will see **Calibre keep awake** under *Tools → More tools → Plugin management*. There is nothing to configure: connect to calibre as usual.

To confirm it loaded, look for this line in the log (`crash.log` on Kindle, `adb logcat` on Android):

```
calibrekeepawake: calibre wireless patched
```

### Bigme and other Android e-readers

Some Android e-readers ignore an app's request to keep the screen on. On the **Bigme B6** the system's own power manager drops it (`PowerStandbyManager: skip acquire wake lock for SCREEN_BRIGHT_WAKE_LOCK` in `adb logcat`) and sleeps on the **system** screen timeout, turning Wi-Fi off. To cover these devices the plugin also raises the system screen timeout during the connection, which needs one permission:

- In KOReader: *Settings → Screen → Screen timeout → Allow system settings override*, then allow KOReader in the Android screen that opens, **or**
- over USB: `adb shell appops set org.koreader.launcher WRITE_SETTINGS allow`

Without it the plugin works as before and logs `cannot change system screen timeout`. Test unplugged, or with *Stay awake while charging* off: plugged in, the device never sleeps anyway.

The plugin cannot stop sleep that **you** start: pressing the power or sleep button, or closing a cover that puts the device to sleep, still ends the calibre connection.

## Português

Plugin para o KOReader que mantém o aparelho acordado **somente enquanto ele está conectado ao calibre sem fio**. Ao desconectar, volta o comportamento normal de descanso. Testado no **Kindle Colorsoft** (KOReader v2026.07.2): fica acordado durante a conexão e volta ao normal ao desconectar, as duas coisas verificadas. Também testado no **Samsung Galaxy Tab S10 FE** (Android 16, KOReader v2026.07.1) e no **Bigme B6** (e-ink, Android 14, KOReader v2026.07.2), com os mesmos resultados. No Bigme B6 e em outros leitores Android que ignoram o pedido de tela ligada, o plugin também aumenta o tempo de tela do sistema durante a conexão; para isso, permita que o KOReader modifique as configurações do sistema (*Configurações → Tela → Tempo limite da tela → Permitir a substituição das configurações do sistema*). Apertar o botão liga/desliga ou fechar a capa ainda encerra a conexão. Para instalar, copie a pasta `calibrekeepawake.koplugin` para `koreader/plugins/` e reinicie o KOReader.

## License

[AGPL-3.0](LICENSE), the same license as KOReader.
