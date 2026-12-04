# Changelog

## 2.38.0-0003

- en: Fix an empty shared folder list in the installation and upgrade wizards on DSM 7.2.1
- zh-TW: 修正 DSM 7.2.1 安裝與升級精靈的共用資料夾清單空白問題
- zh-CN: 修复 DSM 7.2.1 安装和升级向导中的共享文件夹列表空白问题
- ja: DSM 7.2.1 のインストールおよびアップグレードウィザードで共有フォルダー一覧が空になる問題を修正
- ko: DSM 7.2.1 설치 및 업그레이드 마법사에서 공유 폴더 목록이 비어 있는 문제 수정
- de: Fehler mit leerer Liste freigegebener Ordner in den Installations- und Upgrade-Assistenten unter DSM 7.2.1 behoben
- fr: Correction de la liste vide des dossiers partagés dans les assistants d’installation et de mise à niveau sous DSM 7.2.1
- es: Se corrige la lista vacía de carpetas compartidas en los asistentes de instalación y actualización de DSM 7.2.1
- it: Corretto l’elenco vuoto delle cartelle condivise nelle procedure guidate di installazione e aggiornamento su DSM 7.2.1

## 2.38.0-0002

- en: Fix the empty shared-folder list in the install wizard on DSM 7.2.1
- zh-TW: 修正 DSM 7.2.1 安裝精靈的共用資料夾清單空白問題
- zh-CN: 修复 DSM 7.2.1 安装向导中的共享文件夹列表空白问题
- ja: DSM 7.2.1 のインストールウィザードで共有フォルダーの一覧が空になる問題を修正
- ko: DSM 7.2.1 설치 마법사에서 공유 폴더 목록이 비어 있는 문제 수정
- de: Leere Liste der freigegebenen Ordner im Installationsassistenten unter DSM 7.2.1 beheben
- fr: Corriger la liste vide des dossiers partagés dans l’assistant d’installation sous DSM 7.2.1
- es: Corregir la lista vacía de carpetas compartidas en el asistente de instalación de DSM 7.2.1
- it: Correggere l’elenco vuoto delle cartelle condivise nella procedura guidata di installazione su DSM 7.2.1

Rebuilt with CLI 0.54.17. The legacy install wizard now shows shared folder
names and explains when the list is empty or could not be loaded.

## 2.38.0-0001

- en: Update to Audiobookshelf 2.38.0 with library scan and access control fixes
- zh-TW: 更新至 Audiobookshelf 2.38.0，修正媒體庫掃描與存取控制問題
- zh-CN: 更新至 Audiobookshelf 2.38.0，修复媒体库扫描与访问控制问题
- ja: Audiobookshelf 2.38.0 に更新（ライブラリースキャンとアクセス制御の問題を修正）
- ko: Audiobookshelf 2.38.0으로 업데이트(라이브러리 스캔 및 액세스 제어 문제 수정)
- de: Auf Audiobookshelf 2.38.0 mit Korrekturen für Bibliotheksscan und Zugriffskontrolle aktualisieren
- fr: Mise à jour vers Audiobookshelf 2.38.0 avec corrections de l’analyse de bibliothèque et du contrôle d’accès
- es: Actualización a Audiobookshelf 2.38.0 con correcciones del análisis de la biblioteca y del control de acceso
- it: Aggiornamento a Audiobookshelf 2.38.0 con correzioni alla scansione della libreria e al controllo degli accessi

Upstream upgrade to Audiobookshelf v2.38.0 (official image
`docker.io/advplyr/audiobookshelf:2.38.0@sha256:60064c23f32fd9099fd39e82c5132c51701d1221135bbca04cd099b589e1edc3`; the amd64 and arm64 revision labels match the tag
commit `1430c9fc`). Upstream fixes server crashes during library scans and book
saves and tightens access checks for playback sessions, media progress,
libraries, tags, collections and socket events. The upstream tag is merged
into the fork without changes to upstream files. SDK/App 0.53.25, CLI 0.53.16,
templates 0.41.5 and the packaging are unchanged.

## 2.37.2-0013

- en: Improve installation reliability in Package Center
- zh-TW: 提升在套件中心安裝的穩定性
- zh-CN: 提升在套件中心安装的稳定性
- ja: パッケージセンターでのインストールの安定性を向上
- ko: 패키지 센터에서의 설치 안정성 향상
- de: Zuverlässigkeit der Installation im Paket-Zentrum verbessern
- fr: Améliorer la fiabilité de l’installation dans le Centre de paquets
- es: Mejorar la fiabilidad de la instalación en el Centro de paquetes
- it: Migliorare l’affidabilità dell’installazione nel Centro pacchetti

Rebuilt with CLI 0.53.16, which declares the nginx reload only for start and
stop; INFO no longer has `instuninst_restart_services`. SDK/App, templates and
the official image are unchanged.

## 2.37.2-0012

- en: Keep temporary files on disk instead of memory
- zh-TW: 暫存檔改存於磁碟而非記憶體
- zh-CN: 临时文件改存于磁盘而非内存
- ja: 一時ファイルをメモリーではなくディスクに保存
- ko: 임시 파일을 메모리 대신 디스크에 저장
- de: Temporäre Dateien auf dem Datenträger statt im Arbeitsspeicher ablegen
- fr: Conserver les fichiers temporaires sur le disque plutôt qu’en mémoire

Rebuilt with SDK/App 0.53.25, CLI 0.52.16 and executor v0.53.6. `/tmp` is SDK
disk scratch instead of a memory tmpfs.

## 2.37.2-0011

Select media subfolders with SDK 0.53.23 and CLI 0.52.15; retain existing share selections on upgrade


## 2.37.2-0010

- en: Fix DSM sign-in when opening over HTTP
- zh-TW: 修正以 HTTP 開啟時的 DSM 登入
- zh-CN: 修复通过 HTTP 打开时的 DSM 登录
- ja: HTTP で開いた際の DSM サインインを修正
- ko: HTTP로 열 때 DSM 로그인 문제 수정
- de: DSM-Anmeldung beim Öffnen über HTTP korrigieren
- fr: Corriger la connexion DSM lors de l’ouverture via HTTP

## 2.37.2-0008

- en: Install wizard: port conflicts only warn; shared folder selection fixed
- zh-TW: 安裝精靈：連接埠衝突僅顯示警告；修正共享資料夾選取
- zh-CN: 安装向导：端口冲突仅显示警告；修复共享文件夹选择
- ja: インストールウィザード：ポートの競合は警告のみ表示し、共有フォルダーの選択を修正
- ko: 설치 마법사: 포트 충돌은 경고만 표시하며 공유 폴더 선택 문제 수정
- de: Installationsassistent: Portkonflikte zeigen nur eine Warnung an; Auswahl freigegebener Ordner korrigiert
- fr: Assistant d’installation : les conflits de ports affichent un avertissement ; sélection du dossier partagé corrigée

## 2.37.2-0007

- Pin CLI 0.47.1 for DSM data-share grants on selected existing Shared Folders
- Use the generated upgrade wizard's retained folder selection and native grant
- Keep SDK/App 0.44.1, administrator-only ingress, the official image and read-only media
- Validate one in-place WebAPI upgrade from 0006 without repeating broader acceptance

## 2.37.2-0006

- Pin SDK/App 0.44.1 to fix installer commands inheriting the DSM CGI environment
- Keep CLI 0.44.0, templates 0.38.1 and executor/v0.39.0
- Preserve administrator-only access and the same upstream-authenticated path set
- Reproduce the exact artifact already verified by the 0005-to-0006 WebAPI upgrade

## 2.37.2-0005

- Use DSM HTTPS path ingress at `/audiobookshelf/` with CLI/SDK/App 0.44.0 and templates 0.38.1
- Remove the dedicated public gateway listener and installer port fields
- Scope API, share, Socket.IO and OIDC callback declarations relative to the ingress base
- Keep the official image, administrator-only entry, read-only media share and private data

## 2.37.2-0003

- Rebuild unchanged upstream 2.37.2 with CLI 0.42.2 and SDK/App 0.42.0
- Align the explicit templates pin with CLI 0.42.2 at published version 0.37.0
- Preserve the immutable upstream image, administrator-only entry and dedicated read-only share
- Prepare a review-only rebuild without a tag, release or catalog change

## 2.37.2-0002

- Repackage upstream 2.37.2 with SDK/App 0.38.2, CLI 0.41.9 and templates 0.35.5
- Default to the dedicated read-only Audiobookshelf share and validated installer ports
- Preserve administrator-only entry and use the selected OIDC issuer port
- Add the CLI app-open A/N/X smoke with an authenticated upstream Appbar marker


## 2.37.1-0010: SDK entry-gate migration

Built with SDK/App/templates 0.32.0, CLI 0.34.0 and executor v0.32.0.
Every request retains the DSM entry gate. No upstream-authenticated path exceptions are enabled in this build.
Protected executor payloads changed: administrator approval is required again after upgrading.
No NAS installation or device acceptance was performed for this rebuild.

## 2.37.1-0007

- Improve opening the App from the DSM menu and external access settings
- 改善從 DSM 選單開啟 App 與外網存取設定
