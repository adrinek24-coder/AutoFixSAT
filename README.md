# AutoFix SAT

Inteligentny watchdog sieciowy dla dekoderów **Enigma2 (OpenPLi 9.x / 10.x)**, który pilnuje połączenia Wi-Fi, dostępu do internetu (WAN) oraz świeżości dekodowania ECM — w pełni asynchronicznie, bez zamrażania obrazu i interfejsu TV.

## Główne funkcje
- **Monitoring Wi-Fi, routera i internetu (WAN):** Osobny, nieblokujący test bramy lokalnej oraz wyjścia na świat (`1.1.1.1`). Wtyczka odróżnia awarię Wi-Fi od awarii internetu u dostawcy, dzięki czemu nie restartuje bez sensu karty sieciowej.
- **Cold-Boot Recovery (ochrona po zaniku prądu):** Jeśli po restarcie dekodera router wstaje wolniej niż odbiornik, wtyczka sama zrestartuje Wi-Fi (po 90 s braku sieci) lub Softcam (po 60 s braku pierwszego ECM).
- **Opcjonalny restart Softcam przed Wi-Fi:** Gdy sieć działa poprawnie, a stoi wyłącznie `/tmp/ecm.info`, wtyczka najpierw zrestartuje Softcam bez zrywania połączenia Wi-Fi.
- **Panel WebUI (port `8099`):** Lekki, mobilny panel działający w sieci lokalnej pod adresem `http://<IP_DEKODERA>:8099` — podgląd diagnostyki na żywo, ręczny restart Wi-Fi/Softcam, edycja ustawień oraz pełna zakładkowa Historia i Rejestrator Wi-Fi.
- **Auto-aktualizacja z GitHuba:** Sprawdzanie nowych wydań i instalacja paczek `.ipk` jednym kliknięciem z pilota (Ustawienia) lub z telefonu (WebUI).
- **Prywatność (Zero-Trust):** Wtyczka nie zapisuje ani nie eksportuje haseł, loginów, kluczy CW ani adresów serwerów.

## Instalacja (pierwszy raz)
1. Pobierz najnowszy plik `.ipk` z zakładki **Releases** i skopiuj go do `/tmp` na dekoderze.
2. Zainstaluj przez SSH/Telnet:
   ```bash
   opkg install --force-overwrite /tmp/enigma2-plugin-extensions-autofixsat_*.ipk
