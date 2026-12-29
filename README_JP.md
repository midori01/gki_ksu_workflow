<div align="center">

🌐 [English](README.md) &nbsp;|&nbsp; [简体中文](README_CN.md) &nbsp;|&nbsp; [日本語](README_JP.md) &nbsp;|&nbsp; [한국어](README_KO.md)

</div>

<div align="center">

# 🌀 GKI KSU Workflow

![License](https://img.shields.io/github/license/midori01/gki_ksu_workflow?style=flat-square&color=blue)
![Last Commit](https://img.shields.io/github/last-commit/midori01/gki_ksu_workflow?style=flat-square&color=green)
![Release](https://img.shields.io/github/v/release/midori01/gki_ksu_workflow?style=flat-square&color=orange)

![Android](https://img.shields.io/badge/Android-GKI-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Kernel](https://img.shields.io/badge/Kernel-6.1_~_6.12-2F363D?style=for-the-badge&logo=linux&logoColor=white)
![Architecture](https://img.shields.io/badge/Arch-arm64-blue?style=for-the-badge)
![CI](https://img.shields.io/badge/CI-GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)

*GKIカーネルのビルドと配布を自動化する GitHub Actions CI/CD パイプライン*

</div>

---

## 🚀 概要

本リポジトリは、単一のワークフローから複数のカーネルバージョン向けに、多様な **KernelSU** バリアントを一括コンパイルできる設定駆動型の統合ビルドシステムです。各バリアントは独立したジョブとしてカプセル化されており、保守性を高め、障害の切り分けを容易にするとともに、将来的なバリアントやカーネルバージョンの追加にもシームレスに対応できる柔軟なスケーリングを実現します。

---

## ⚙️ 設定

カーネルバージョン固有の設定は、すべて [`.github/config/kernel_versions.json`](.github/config/kernel_versions.json) に集約されています。ワークフロー実行時に `kernel_version` を指定するだけで、カーネルバージョン、サブレベル、コンパイラ、Rust の要否、AnyKernel3 のブランチ選択など、ビルドマトリクス全体が自動的に決定されます。

> [!NOTE]
> **カーネル 6.12.23 の非推奨化について：** コミット [`650419b`](https://github.com/midori01/gki_ksu_workflow/commit/650419be4e0f4d976aa5f57bbfc9982d8bf130ed) により、[非推奨（deprecated）](https://android.googlesource.com/kernel/common/+/refs/heads/deprecated/android16-6.12-2025-06)となった `android16-6.12-2025-06` ブランチがデフォルトのビルドマトリクスから削除されました。このバージョンが引き続き必要な場合は、該当コミットを revert（`git revert 650419b`）してください。また、その他のカーネルバージョンやリビジョンが必要な場合は、[`.github/config/kernel_versions.json`](.github/config/kernel_versions.json) を直接編集してカスタマイズできます。

---

## 📦 ビルドバリアント

| バリアント | SUSFS | Droidspaces | フック方式 |
| :--- | :---: | :---: | :--- |
| [MidoriSU-KX](https://github.com/KOWX712/KernelSU) | ❌ | ❌ | `Tracepoint` |
| [MidoriSU-KX-DS](https://github.com/KOWX712/KernelSU) | ❌ | ✅ | `Tracepoint` |
| [MidoriSU-KX-SUSFS](https://github.com/KOWX712/KernelSU) | ✅ | ❌ | `Tracepoint` |
| [MidoriSU-KX-SUSFS-DS](https://github.com/KOWX712/KernelSU) | ✅ | ✅ | `Tracepoint` |
| [MidoriSU-NX](https://github.com/KernelSU-Next/KernelSU-Next) | ❌ | ❌ | `Tracepoint` |
| [MidoriSU-NX-DS](https://github.com/KernelSU-Next/KernelSU-Next) | ❌ | ✅ | `Tracepoint` |
| [MidoriSU-NX-SUSFS](https://github.com/KernelSU-Next/KernelSU-Next) | ✅ | ❌ | `Tracepoint` |
| [MidoriSU-NX-SUSFS-DS](https://github.com/KernelSU-Next/KernelSU-Next) | ✅ | ✅ | `Tracepoint` |
| [MidoriSU-OX](https://github.com/tiann/KernelSU) | ❌ | ❌ | `Tracepoint` |
| [MidoriSU-OX-DS](https://github.com/tiann/KernelSU) | ❌ | ✅ | `Tracepoint` |
| [MidoriSU-OX-SUSFS](https://github.com/tiann/KernelSU) | ✅ | ❌ | `Tracepoint` |
| [MidoriSU-OX-SUSFS-DS](https://github.com/tiann/KernelSU) | ✅ | ✅ | `Tracepoint` |
| [MidoriSU-BK](https://github.com/Baka-SU/BakaSU) | ❌ | ❌ | `Manual` |
| [MidoriSU-BK-DS](https://github.com/Baka-SU/BakaSU) | ❌ | ✅ | `Manual` |
| [MidoriSU-BK-SUSFS](https://github.com/Baka-SU/BakaSU) | ✅ | ❌ | `Manual` |
| [MidoriSU-BK-SUSFS-DS](https://github.com/Baka-SU/BakaSU) | ✅ | ✅ | `Manual` |
| [MidoriSU-XX](https://github.com/RexxSU/KernelSU) | ❌ | ❌ | `Branch Link` |
| [MidoriSU-XX-DS](https://github.com/RexxSU/KernelSU) | ❌ | ✅ | `Branch Link` |
| [MidoriSU-XX-SUSFS](https://github.com/RexxSU/KernelSU) | ✅ | ❌ | `Branch Link` |
| [MidoriSU-XX-SUSFS-DS](https://github.com/RexxSU/KernelSU) | ✅ | ✅ | `Branch Link` |
| NoKSU | ❌ | ❌ | `—` |
| NoKSU-DS | ❌ | ✅ | `—` |

> \* **MidoriSU-BK および MidoriSU-XX のフック方式:** `midorisu_bk_hook_mode` および `midorisu_xx_hook_mode` で個別に設定可能です。
> - `midorisu_bk_hook_mode` — `manual`（デフォルト）/ `tracepoint`
> - `midorisu_xx_hook_mode`:
>   - `branch link hijacking` — MidoriSU-XX のデフォルト。`CONFIG_KSU_HACK_ARM64_BRANCH_LINK` を使用してカーネル text 内の呼び出し箇所の分岐命令（`b`/`bl`）を直接フックへ書き換え、トランポリンのオーバーヘッドを回避しつつ ARM64 CFI に適合
>   - `syscall table tampering` — `CONFIG_KSU_TAMPER_SYSCALL_TABLE` を使用して `sys_call_table` のエントリを直接改変し、間接分岐（`blr`）のオーバーヘッドを回避しつつ Clang CFI に適合
>   - `manual` — `scope-min-manual-hooks-v2.3.patch` による手動フック
> - `midorisu_xx_kpatch_compat` — `branch link hijacking` 使用時、MidoriSU-XX に KernelPatch 互換修正（execve フォールバックおよび syscall table ミラーのスキップ）を適用
> - `None` — `ksu_variant` で選択すると KernelSU ドライバーを含まないカーネルをビルドします。KernelSU、Extra Features & Fixes、SUSFS はスキップされ、その他の機能（Re:Kernel、VPNHide、NoMount、fgetpriority、Droidspaces、ADIOS など）は通常どおりビルドされます。成果物名は `NoKSU_Kernel-*.zip` です。`None` は `all` に含まれないため、単独で選択してください。
> - SUSFS バリアントは非インライン化（de-inlined）SUSFS（SUSFS フックをインラインの `#ifdef CONFIG_KSU_SUSFS` ブロックから別パッチへ移動したもの）を使用します。これはフック方式ではありません。非 SUSFS バリアントと同じ KernelSU フック方式を維持します。

> [!TIP]
> **マトリクスビルドの仕組み:** マトリクスは常にバリアントごとに **1 つの成果物** のみを生成します。有効化した機能（Droidspaces / SUSFS）は、その単一の成果物に適用されます。5 つのバリアントすべてを選択した場合、カーネルバージョンの **各サブレベルごとに 5 つのビルド** が実行されます。`kernel_version` で `all` を選択すると、6.1 / 6.6 / 6.12 の全サブレベルが並列コンパイルされ、合計 **40 のジョブ** が同時に実行されます。

---

## 📱 MidoriSU マネージャー

[**MidoriSU**](https://github.com/midori01/KernelSU) は、MidoriSU 全カーネルバリアント対応の公式コンパニオンアプリです。[**KowSU**](https://github.com/KOWX712/KernelSU) をベースに大幅な独自拡張を施しており、**KX、NX、OX、BK、XX** の全バリアント、および SUSFS / Droidspaces の全組み合わせにシームレスに対応します。

| 機能 | 説明 |
| :--- | :--- |
| **モダンな Bento ダッシュボード** | 弾むようなプレスフィードバックを備えた Bento スタイルのレスポンシブダッシュボード。KSU ドライバ名（ネイティブ名および LKM 動的検出）、ローマ数字 UAPI バージョン、フック方式、SUSFS バージョン、Droidspaces バージョン、Re:Kernel(-X) バージョン、カーネルビルド時刻、OEM ロック解除状態を一目で確認可能。 |
| **内蔵 SUSFS 管理** | susfs4ksu モジュールに代わる、カーネルツール内蔵の SUSFS コントロールパネル。SUS Path / SUS Kstat / SUS Map / Open Redirect ルール、カーネルバージョン（`uname`）と起動パラメータ（`/proc/cmdline` / `bootconfig`）の偽装、AVC ログ偽装、SUS マウントの隠蔽、指定アプリを `getpriority` / `ioprio` による検出から隠す優先度 UID フィルタに対応。ルールは起動時に `ksud` が自動適用し（後から読み込まれる SUSFS LKM にも対応）、起動ごとの適用レポート、設定のバックアップ／復元、既存の susfs4ksu モジュールからのワンタップ移行も可能です。カーネル内蔵 SUSFS と susfs4ksu-lkm の両方で動作します。 |
| **内蔵 KSU ツールキット** | backslashxx 氏の [ksu_toolkit](https://github.com/backslashxx/ksu_toolkit) をカーネルツールにネイティブ移植：有効なマネージャーの切り替え、KSU バージョン・カーネルフラグ・`uname` の偽装、カーネルアンマウントリストの管理、カーネル内 SU ログの閲覧、sucompat オーバーヘッドのベンチマークに対応。設定は起動時に `ksud` が復元し、既存の ksu_toolkit モジュールからのワンタップ移行も可能です。カーネルが対応しないインターフェースは機能ごとに検出して無効化します。 |
| **デュアルテーマと外観カスタマイズ** | Material 3 Expressive と Miuix の両 UI スタイルおよびリアルタイムプレビューに完全対応。Material 向けフローティングピル型ボトムナビゲーション、タブ再タップによるトップへのスムーズスクロール、モジュール更新バッジ、さらに **MidoriSU**、**KowSU**、**公式 KernelSU** のアプリ名・アイコン・起動画面テーマの即時切り替えを搭載。 |
| **OTA Payload 抽出と ARB 解析** | ローカルまたはオンラインの OTA ZIP / `payload.bin` から `boot.img` をすばやく抽出。HTTP Range Request により大容量パッケージ全体をダウンロードすることなく直接抽出可能。アンチロールバック（ARB）インデックスおよびブートカーネルバージョンの解析機能を内蔵。 |
| **フラッシュ・安全事前検査** | アプリ内で `boot.img` のバックアップと直接フラッシュが可能。AnyKernel3 ZIP の直接フラッシュおよび対象スロット選択（Slot A/B）に対応。モジュールフラッシュ前の自動静的セキュリティ検査により、危険なスクリプトを検知しブートループを未然に防止。 |
| **カーネル Panic・クラッシュログ解析** | 専用のクラッシュ解析ツール：`/proc/last_kmsg`、`/sys/fs/pstore/console-ramoops*`、dmesg をスキャンし、Kernel Panic、OOPS コールトレース、メモリエラー、予期せぬ再起動の根本原因を特定。 |
| **許可リストのバックアップと復元** | Superuser 許可リストとアプリプロファイル設定の完全なバックアップ・復元に対応。 |
| **モジュールを ZIP としてエクスポート** | インストール済みモジュールを標準のフラッシュ可能な ZIP アーカイブとして直接書き出し可能。 |
| **カーネルモジュール (LKM) 管理** | ロードされているカーネルモジュールの確認、動的ロードおよびアンロードをサポート。さらに起動時のモジュールブロックリストにより、指定したモジュールをカーネルがロードする前にブロックできます。カーネルの起動ガードがブロックによるロード失敗を無視してブートループを防ぎ、第 1 ステージのモジュールが依存するモジュールをブロックする際は事前に確認を求めます。 |
| **カーネル診断ツール** | `/proc/kallsyms` シンボルテーブル、リアルタイム dmesg ログ、`CONFIG_*` カーネルビルド設定の閲覧・検索・フィルタ・共有が可能。ボトムバーのクイックスイッチャーウィジェットに対応。 |
| **クイック切替と統合機能** | SELinux 動作モード（Enforcing / Permissive）の即時切替と、KSU ドライバ更新確認トグルを搭載。 |

---

## 🔧 フック方式リファレンス

| 方式 | メカニズムと特徴 |
| :--- | :--- |
| `Kprobes` | 実行時に kprobe ブレークポイントを用いてカーネル関数を動的にフックします。カーネルへの影響が最小限で、幅広い互換性を持ちます。 |
| `Tracepoint` | カーネルの静的な syscall tracepoint 基盤（`sys_enter`/`sys_exit`）にフックするため、カーネルソースの改変を行いません。 |
| `Inline` | `#ifdef CONFIG_KSU_SUSFS` ブロックをカーネルサブシステムのソースに直接埋め込む、コンパイル時注入方式です。`static_key` 分岐により実行時の切り替えが可能です。kprobe や LSM フックには依存しません。VFS（`exec`、`open`、`stat`、`readdir`、`statfs`）、SELinux（`avc`、`hooks`、`services`）、input、mounts、procfs に組み込まれます。 |
| `Manual` | カーネルソースへの静的なパッチ適用方式です。コンパイル時に独自のフックをコアカーネルサブシステムへ注入します。 |
| `Branch Link Hijacking` | カーネル text セクションをスキャンし、呼び出し元の分岐命令（`b`/`bl`）を直接フックへ書き換えることで、トランポリンオーバーヘッドを回避し ARM64 Clang CFI に適合します。`CONFIG_KSU_HACK_ARM64_BRANCH_LINK` で有効化。 |
| `Syscall Table Tampering` | sucompat（`sys_execve` など）と `sys_reboot` 向けに `sys_call_table` 内の関数ポインタを直接差し替える高性能フック方式。間接分岐（`blr`）オーバーヘッドを回避し、Clang CFI に適合します。`CONFIG_KSU_TAMPER_SYSCALL_TABLE` で有効化。 |

---

## 🧩 その他の機能

| 機能 | 説明 |
| :--- | :--- |
| **カーネルバージョン** | `6.1`、`6.6`、`6.12`、または `all` から、単一または全バージョンを選択できます。サブレベル、リビジョン、コンパイラ、Rust の各設定は、一元化された config から自動解決されます。 |
| **ソースミラー** | カーネルソースおよびツールチェーンの取得先として、Google 公式の AOSP ミラー、またはセルフホストミラーを選択可能です。 |
| **SUSFS** | SUSFS カーネルパッチは上流から自動同期され、`kernel_versions.json` で固定した非 LTS リビジョンを含む、サポート対象の全サブレベル向けに生成されます。全バリアントの SUSFS バージョンは単一の `susfs_commit` 入力で一元管理されます。SUSFS は MidoriSU マネージャーで直接設定するため、リリースに susfs4ksu モジュールは同梱されません。 |
| **KSU ツールキット** | カーネル側のツールキットインターフェースを有効化。backslashxx 氏の [ksu_toolkit](https://github.com/backslashxx/ksu_toolkit) の機能は MidoriSU マネージャーに内蔵されたため、リリースノートに別モジュールのリンクは記載されません。 |
| **Droidspaces** | [Droidspaces-OSS](https://github.com/ravindu644/Droidspaces-OSS) を利用したコンテナ対応。SYSVIPC、IPC_NS、PID_NS、DEVTMPFS、NTSync、ネットワーク機能を提供します。バリアントごとに `use_droidspaces` スイッチで制御します。 |
| **Re:Kernel(-X)** | [Re:Kernel](https://github.com/Sakion-Team/Re-Kernel) および [Re:Kernel-X](https://github.com/myflavor/ReKernel-X) モジュールをカーネルに直接組み込みます。tombstone によるフリーズ復旧、ネットワークトリガーによる解除、binder 非同期クリーンアップを提供します。`use_rekernel` スイッチで制御します。 |
| **VPNHide Next** | In-tree kpatch（`CONFIG_VPNHIDE=y`）を介して [VPNHide Next](https://github.com/soranerai/vpnhide_next_backend) を統合し、動的 LKM に依存することなくカーネルレベルで VPN ネットワークインターフェース、ルーティングルール、ソケット記述子を隠蔽します。付属の `vpnhide-bridge.zip` モジュールおよびマネージャー APK（`vpnhide.apk`）の上流ダウンロードリンクをリリースノートに記載します。`use_vpnhide` スイッチで制御します。 |
| **NoMount** | [NoMount](https://github.com/maxsteeel/nomount) をカーネルに直接組み込みます（`CONFIG_NOMOUNT=y`）。マウントを作成せず `/proc/mounts` を汚すことなくモジュールファイルの注入・隠蔽を行う VFS パスリダイレクトフレームワークです。付属の `NoMount-*.zip` メタモジュールの上流ダウンロードリンクをリリースノートに記載します。`use_nomount` スイッチで制御します。 |
| **fgetpriority** | [fgetpriority](https://github.com/aerath-stuff/fgetpriority) をカーネルに直接組み込みます（`CONFIG_FGETPRIORITY=y`）。アプリが `getpriority` / `setpriority` / `ioprio_get` / `ioprio_set` を用いて他アプリの UID を探知する結果を隠蔽し、モジュールのインストールは不要です。`use_fgetpriority` スイッチで制御します（デフォルトはオフ：Extra Features & Fixes を有効にすると、すべての MidoriSU バリアントで fgetpriority が KernelSU に内蔵され、マネージャーの KSU Toolkit でアプリごとの例外を設定できます）。 |
| **RKP ブート状態 green 化** | カーネル内蔵機能（`CONFIG_RKPVB=y`）を統合し、付属の [RkpScope](https://github.com/midori01/RkpScope) モジュールと連携して、選択したアプリに報告される RKP verified-boot state を green にします。付属の `RKP-Scope-*.zip` モジュールの上流リリースリンクをリリースノートに記載します。`use_rkpvb` スイッチで制御します。 |
| **Unicode バイパス修正（CVE-2024-43093）** | 常に有効です。非標準の Unicode エンコーディングを用いたファイルシステムバイパス攻撃を防ぐため、カーネルの Unicode 正規化処理にパッチを適用します。 |
| **FUSE-BPF 漏洩修正** | 常に有効です。キャッシュ済みのエントリにも FUSE-BPF のルックアップフィルタを適用し、他アプリの `Android/data` および `Android/obb` ディレクトリの探知を防ぎます。 |
| **CVE 修正** | 常に有効です。カーネルソース内の CVE-2026-43499（rtmutex）、CVE-2026-64560（sighand / POSIX CPU timers）および CVE-2026-98260（exec / POSIX CPU timers）を検出し、未修正の場合は修正を適用します。各サブレベルの結果はリリースノートに表示されます。 |
| **ネットワークとファイルシステム** | 常に有効です。TCP BBRv1（`bbr`）と BBRv3（`bbr3`）、IPSET、拡張 NAT（IPv6 NAT および REDIRECT）、TMPFS xattr / POSIX ACL。 |
| **TCP 輻輳制御モジュール** | 各リリースに Magisk / KernelSU 用の ZIP を同梱します。WebUI で端末のカーネルに登録されたアルゴリズムを一覧表示し、新しい TCP 接続の既定値を変更できます。設定は起動時に再適用され、**システムに従う**を選ぶと解除できます。更新時も設定は保持されます。KernelSU のネイティブホットインストールに対応し、それ以外の互換ファイルベースのインストーラーでも即時に有効化できます。Magisk では KernelSU 互換の WebUI アプリで開いてください。`build_tcp_congestion_module` スイッチで制御します（デフォルトで無効）。 |
| **ADIOS I/O スケジューラ** | [ADIOS](https://github.com/firelzrd/adios) をカーネル内蔵のデフォルト・マルチキュー I/O スケジューラとして統合します。`use_adios` スイッチで制御します。ADIOS モジュールは専用の `Build ADIOS Module` ワークフローでビルドされ、ADIOS を内蔵していないカーネル（LKM モードの KernelSU を使う純正カーネルなど）では LKM として ADIOS を読み込み、内蔵済みの場合はスケジューラの切り替えのみを行います。デフォルトスケジューラは WebUI または Action ボタンから切り替えられ、別のスケジューラを選ぶまではシステムの設定を維持します。 |
| **LZ4/ZSTD ZRAM バックエンド** | オプションでカーネルの LZ4 と ZSTD 実装を公式 LZ4 1.10.0 および Zstandard 1.5.7 に更新し、カーネル 6.12（6.12.23 でのみテスト済み）の ZRAM バックエンドを有効化します。`use_lz4_zstd` スイッチで制御し、6.1 および 6.6 ビルドは変更されません。 |
| **Ccache** | 依存関係のインストール完了後に 60 秒間の待機プロセスを設けることでコンパイラキャッシュを安全に統合。ワークフロー実行をまたいだ、安定かつ堅牢な増分ビルドの高速化を実現します。 |
| **ビルドメタデータのカスタマイズ** | コンパイル済みイメージに埋め込む `カーネル名`、`ビルド日時`、`ユーザー名`、`ホスト名` を任意に設定できます。 |
| **追加機能と修正** | [MidoriSU](https://github.com/midori01/KernelSU) の各ブランチ先頭に載せた追加機能・修正コミットを対応するバリアントに適用します。`use_extra_features` スイッチで制御します。 |
| **KSU デバッグ** | `CONFIG_KSU_DEBUG=y` でビルドし、eBPF デバッグ用に zstd 圧縮した `vmlinux` をアーティファクトとしてアップロードします。`ksu_debug` スイッチで制御します。 |
| **上流同期** | ビルド前に `kernel_versions.json` のカーネルバージョンとソースを更新し、上流から SUSFS パッチを再生成します。`sync_upstream` スイッチで制御します。 |
| **リリース種別** | `release` は正式リリースを公開し、カーネルバージョンごとに最新 2 件を保持します。`pre-release` はプレリリースを公開し、`no-release` はビルド成果物のアップロードのみ行います。 |

---

## ✅ 動作確認済み端末

本ワークフローでビルドしたカーネルにて、下記端末での動作を確認済みです。

| ブランド | モデル |
| :--- | :--- |
| Google | Pixel 7/8/9/10/11 シリーズ (Tensor) |
| Xiaomi | Xiaomi 17 シリーズ (Snapdragon) |
| Xiaomi | REDMI K90 Pro Max (Snapdragon) |
| Xiaomi | POCO F8 Ultra (Snapdragon) |
| Tecno | Tecno Camon 40 Pro 4G (Helio) |
| Motorola | Moto Edge 70 Max (Snapdragon) |
| Lenovo | Legion Y70 2026 (Snapdragon) |
| Lenovo | Legion Y700 Infinite (Snapdragon) |

> [!NOTE]
> **互換性について**
> - 記載の端末はいずれも Android 16 以降・GKI カーネル（6.1/6.6/6.12）環境で動作しています
> - SUSFS / Droidspaces は全シリーズで検証済みです
> - 純正 ROM をご利用の場合は、MidoriSU マネージャーもしくは Kernel Flasher からの書き込みを推奨します

> [!TIP]
> **お使いの端末がリストにない場合**  
> カーネルの動作確認ができましたら、Issue または Pull Request でお知らせください。リストに追記します。

---
