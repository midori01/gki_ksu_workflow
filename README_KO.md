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

*GKI 커널 빌드 및 배포를 자동화하는 GitHub Actions CI/CD 파이프라인*

</div>

---

## 🚀 개요

본 레포지토리는 단일 워크플로우 실행만으로 여러 커널 버전에 걸쳐 다양한 **KernelSU** 배리언트를 일괄 컴파일할 수 있는 설정 기반의 통합 빌드 오케스트레이션 시스템입니다. 각 배리언트는 독립된 작업(Job)으로 캡슐화되어 있어 유지보수성을 높이고 장애 발생 시 원인 격리를 용이하게 합니다. 또한, 향후 새로운 배리언트나 커널 버전을 추가할 때도 유연하게 대응할 수 있는 수평적 확장성을 제공합니다.

---

## ⚙️ 설정

커널 버전별 설정은 모두 [`.github/config/kernel_versions.json`](.github/config/kernel_versions.json) 파일에서 통합 관리됩니다. 워크플로우 실행 시 `kernel_version`만 지정하면 커널 버전, 서브레벨, 컴파일러, Rust 사용 여부, AnyKernel3 브랜치 선택 등 빌드 매트릭스 전체가 자동으로 결정됩니다.

> [!NOTE]
> **커널 6.12.23 지원 중단 안내:** 커밋 [`650419b`](https://github.com/midori01/gki_ksu_workflow/commit/650419be4e0f4d976aa5f57bbfc9982d8bf130ed)를 통해 [더 이상 사용되지 않는(deprecated)](https://android.googlesource.com/kernel/common/+/refs/heads/deprecated/android16-6.12-2025-06) `android16-6.12-2025-06` 브랜치가 기본 빌드 매트릭스에서 제거되었습니다. 해당 버전의 빌드가 필요한 경우 해당 커밋을 되돌리기(revert, `git revert 650419b`)하면 됩니다. 다른 커널 버전이나 리비전이 필요한 경우 [`.github/config/kernel_versions.json`](.github/config/kernel_versions.json) 파일을 직접 수정하여 구성할 수 있습니다.

---

## 📦 빌드 배리언트

| 배리언트 | SUSFS | Droidspaces | 후크 방식 |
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

> \* **MidoriSU-BK 및 MidoriSU-XX 후크 방식:** `midorisu_bk_hook_mode` 및 `midorisu_xx_hook_mode` 옵션을 통해 각각 설정할 수 있습니다.
> - `midorisu_bk_hook_mode` — `manual` (기본값) / `tracepoint`
> - `midorisu_xx_hook_mode`:
>   - `branch link hijacking` — MidoriSU-XX의 기본값; `CONFIG_KSU_HACK_ARM64_BRANCH_LINK`를 사용하여 커널 text를 스캔하고 호출 위치의 분기 명령(`b`/`bl`)을 후크로 직접 덮어써 트램펄린 오버헤드를 우회하고 ARM64 CFI를 준수
>   - `syscall table tampering` — `CONFIG_KSU_TAMPER_SYSCALL_TABLE`를 사용하여 `sys_call_table` 항목을 직접 변조하여 간접 분기(`blr`) 오버헤드를 방지하고 Clang CFI를 준수
>   - `manual` — `scope-min-manual-hooks-v2.3.patch`를 통한 수동 후크
> - `midorisu_xx_kpatch_compat` — `branch link hijacking` 사용 시 MidoriSU-XX에 KernelPatch 호환 수정(execve 폴백 및 syscall table 미러 건너뛰기)을 적용
> - `None` — `ksu_variant`에서 선택하면 KernelSU 드라이버가 없는 커널을 빌드합니다. KernelSU, Extra Features & Fixes, SUSFS는 건너뛰며 나머지 기능(Re:Kernel, VPNHide, NoMount, fgetpriority, Droidspaces, ADIOS 등)은 평소대로 빌드됩니다. 결과물 이름은 `NoKSU_Kernel-*.zip`입니다. `None`은 `all`에 포함되지 않으므로 단독으로 선택해야 합니다.
> - SUSFS 배리언트는 디인라인(de-inlined) SUSFS(SUSFS 후크를 인라인 `#ifdef CONFIG_KSU_SUSFS` 블록에서 별도 패치로 분리한 것)를 사용합니다. 이는 후크 방식이 아니며, 대응하는 비 SUSFS 배리언트와 동일한 KernelSU 후크 방식을 유지합니다.

> [!TIP]
> **매트릭스 빌드 동작 방식:** 매트릭스는 항상 배리언트당 정확히 **단 하나의 결과물**만 생성합니다. 활성화된 기능(Droidspaces / SUSFS)은 해당 결과물에 함께 적용됩니다. 5개 배리언트를 모두 선택하면 각 커널 버전의 **각 서브레벨당 5개의 빌드**가 실행됩니다. `kernel_version`에서 `all`을 선택하면 6.1 / 6.6 / 6.12의 모든 서브레벨이 병렬로 컴파일되어 총 **40개의 작업(Job)**이 동시에 실행됩니다.

---

## 📱 MidoriSU 매니저

[**MidoriSU**](https://github.com/midori01/KernelSU)는 모든 MidoriSU 커널 배리언트를 지원하는 공식 동반 앱입니다. [**KowSU**](https://github.com/KOWX712/KernelSU)를 기반으로 심도 있는 커스텀 및 기능 확장을 거쳐, **KX, NX, OX, BK, XX** 전 배리언트는 물론 모든 SUSFS 및 Droidspaces 조합과 완벽히 호환됩니다.

| 기능 | 설명 |
| :--- | :--- |
| **현대적인 Bento 대시보드** | 탄력 있는 스프링 바운스 터치 피드백을 갖춘 Bento 스타일 반응형 대시보드: KSU 드라이버 이름(네이티브 드라이버명 및 LKM 동적 감지), 로마 숫자 UAPI 버전, 후크 방식, SUSFS 버전, Droidspaces 버전, Re:Kernel(-X) 버전, 커널 빌드 시각 및 OEM 언락 상태를 한눈에 표시합니다. |
| **내장 SUSFS 관리** | susfs4ksu 모듈을 대체하는 커널 도구 내장 SUSFS 제어판: SUS Path, SUS Kstat, SUS Map 및 Open Redirect 규칙, 커널 버전(`uname`) 및 부트 파라미터(`/proc/cmdline` / `bootconfig`) 위장, AVC 로그 위장, SUS 마운트 숨김, 선택한 앱을 `getpriority` / `ioprio` 탐지로부터 숨기는 우선순위 UID 필터를 지원합니다. 규칙은 부팅 시 `ksud`가 자동으로 적용하며(나중에 로드되는 SUSFS LKM 포함), 부팅별 적용 보고서, 설정 백업 및 복원, 기존 susfs4ksu 모듈 설정 원탭 가져오기를 제공합니다. 커널 내장 SUSFS와 susfs4ksu-lkm 모두에서 작동합니다. |
| **내장 KSU 툴킷** | backslashxx의 [ksu_toolkit](https://github.com/backslashxx/ksu_toolkit)을 커널 도구에 네이티브로 이식: 활성 매니저 전환, KSU 버전·커널 플래그·`uname` 위장, 커널 언마운트 목록 관리, 커널 SU 로그 확인, sucompat 오버헤드 벤치마크를 지원합니다. 설정은 부팅 시 `ksud`가 복원하며 기존 ksu_toolkit 모듈 설정을 원탭으로 가져올 수 있습니다. 커널이 지원하지 않는 인터페이스는 기능별로 감지해 비활성화합니다. |
| **듀얼 테마 및 외관 커스텀** | Material 3 Expressive 및 Miuix의 2가지 UI 스타일과 실시간 테마 미리보기를 완벽 지원하며, Material 플로팅 필 하단 내비게이션 바, 탭 재터치 시 상단 스크롤, 모듈 업데이트 배지, **MidoriSU**, **KowSU**, **공식 KernelSU** 간의 앱 이름, 아이콘 및 스플래시 화면 테마를 즉시 전환할 수 있습니다. |
| **OTA Payload 추출 및 ARB 분석** | 로컬 또는 온라인 OTA ZIP / `payload.bin`에서 `boot.img`를 수초 만에 직접 추출합니다. HTTP Range Request를 지원하여 수 GB에 달하는 전체 패키지를 다운로드할 필요가 없으며, 안티 롤백(ARB) 인덱스 및 부트 커널 버전 분석 기능이 내장되어 있습니다. |
| **플래싱 및 안전 사전 점검** | 앱 내에서 `boot.img`의 직접 백업 및 플래싱을 지원하며, AnyKernel3 ZIP 패키지 플래싱 및 대상 슬롯 선택(Slot A/B)을 지원합니다. 모듈 플래싱 전 자동 정적 안전 검사를 통해 위험한 스크립트를 감지하고 부트루프 위험을 사전에 차단합니다. |
| **커널 Panic 및 크래시 로그 분석기** | 전용 커널 크래시 분석 도구: `/proc/last_kmsg`, `/sys/fs/pstore/console-ramoops*`, dmesg를 정밀 스캔하여 Kernel Panic, OOPS 콜 트레이스, 메모리 오류 및 비정상 재부팅 원인을 진단합니다. |
| **허용 목록 백업 및 복원** | Superuser 권한 허용 목록과 앱 프로필 정책의 완벽한 백업 및 복원을 지원합니다. |
| **모듈 ZIP 내보내기** | 설치된 임의의 모듈을 플래시 가능한 표준 ZIP 아카이브로 직접 내보낼 수 있습니다. |
| **커널 모듈 (LKM) 관리자** | 로드된 커널 모듈을 확인하고 동적 로드 및 언로드 작업을 지원합니다. 또한 부팅 시 모듈 차단 목록으로 지정한 모듈을 커널이 로드하기 전에 차단할 수 있습니다. 커널 부팅 보호가 차단으로 인한 로드 실패를 무시하여 부트루프를 방지하며, 1단계 모듈이 의존하는 모듈을 차단할 때는 먼저 확인을 요청합니다. |
| **커널 진단 도구** | `/proc/kallsyms` 심볼 테이블, 실시간 dmesg 커널 로그, `CONFIG_*` 커널 빌드 구성의 앱 내 탐색·검색·필터링·공유를 지원하며 하단 바 퀵 스위처 위젯을 제공합니다. |
| **빠른 전환 및 기능 연동** | SELinux 모드(Enforcing / Permissive) 즉시 전환 및 KSU 드라이버 업데이트 확인 토글을 지원합니다. |

---

## 🔧 후크 방식 레퍼런스

| 방식 | 메커니즘 및 특징 |
| :--- | :--- |
| `Kprobes` | 실행 시 kprobe 브레이크포인트를 사용하여 커널 함수를 동적으로 후킹합니다. 커널에 미치는 영향을 최소화하며 광범위한 호환성을 제공합니다. |
| `Tracepoint` | 커널의 정적인 syscall tracepoint 인프라(`sys_enter`/`sys_exit`)에 후킹하므로 커널 소스를 수정하지 않습니다. |
| `Inline` | `#ifdef CONFIG_KSU_SUSFS` 블록을 커널 서브시스템 소스에 직접 삽입하는 컴파일 타임 주입 방식입니다. `static_key` 분기를 통해 런타임에 활성/비활성 전환이 가능하며, kprobe나 LSM 후크에 의존하지 않습니다. VFS(`exec`, `open`, `stat`, `readdir`, `statfs`), SELinux(`avc`, `hooks`, `services`), input, mounts, procfs에 내장됩니다. |
| `Manual` | 커널 소스에 대한 정적 패치 방식입니다. 컴파일 시 자체 후크를 코어 커널 서브시스템에 직접 주입합니다. |
| `Branch Link Hijacking` | 커널 text 섹션을 스캔하고 호출 위치의 분기 명령(`b`/`bl`)을 후크로 직접 덮어써 트램펄린 오버헤드를 우회하고 ARM64 Clang CFI를 준수합니다. `CONFIG_KSU_HACK_ARM64_BRANCH_LINK`로 활성화됩니다. |
| `Syscall Table Tampering` | sucompat(`sys_execve` 등)과 `sys_reboot`에 사용되는 `sys_call_table`의 함수 포인터를 직접 교체하는 고성능 후크 방식입니다. 간접 분기(`blr`) 오버헤드를 방지하고 Clang CFI를 준수합니다. `CONFIG_KSU_TAMPER_SYSCALL_TABLE`로 활성화됩니다. |

---

## 🧩 기타 기능

| 기능 | 설명 |
| :--- | :--- |
| **커널 버전** | `6.1`, `6.6`, `6.12` 중 단일 버전을 선택하거나 `all`을 통해 전체 버전을 선택할 수 있습니다. 서브레벨, 리비전, 컴파일러, Rust 설정 등은 중앙 집중식 config에서 자동으로 적용됩니다. |
| **소스 미러** | 커널 소스 및 툴체인 다운로드 시 Google 공식 AOSP 미러 또는 자체 호스팅 미러 중에서 선택할 수 있습니다. |
| **SUSFS** | SUSFS 커널 패치는 업스트림에서 자동으로 동기화되며, `kernel_versions.json`에 고정한 비 LTS 리비전을 포함해 지원되는 모든 서브레벨용으로 생성됩니다. 모든 배리언트의 SUSFS 버전은 단일 `susfs_commit` 입력값을 통해 통합 관리됩니다. SUSFS는 MidoriSU 매니저에서 직접 설정하므로 릴리스에 별도의 susfs4ksu 모듈이 포함되지 않습니다. |
| **KSU 툴킷** | 커널 측 툴킷 인터페이스를 활성화합니다. backslashxx의 [ksu_toolkit](https://github.com/backslashxx/ksu_toolkit) 기능은 MidoriSU 매니저에 내장되어 릴리스 노트에 별도 모듈 링크를 추가하지 않습니다. |
| **Droidspaces** | [Droidspaces-OSS](https://github.com/ravindu644/Droidspaces-OSS)를 활용한 컨테이너 지원 기능으로 SYSVIPC, IPC_NS, PID_NS, DEVTMPFS, NTSync, 네트워킹 기능을 제공합니다. 배리언트별로 `use_droidspaces` 옵션으로 제어합니다. |
| **Re:Kernel(-X)** | [Re:Kernel](https://github.com/Sakion-Team/Re-Kernel) 및 [Re:Kernel-X](https://github.com/myflavor/ReKernel-X) 모듈을 커널에 직접 내장합니다. 툼스톤(tombstone) 기반 프리즈 복구, 네트워크 트리거 해제, 바인더(binder) 비동기 정리를 제공합니다. `use_rekernel` 옵션으로 제어합니다. |
| **VPNHide Next** | In-tree kpatch(`CONFIG_VPNHIDE=y`)를 통해 [VPNHide Next](https://github.com/soranerai/vpnhide_next_backend)를 통합하여 동적 LKM에 의존하지 않고 커널 수준에서 VPN 네트워크 인터페이스, 라우팅 규칙 및 소켓 디스크립터를 은닉합니다. 함께 사용되는 `vpnhide-bridge.zip` 모듈 및 매니저 APK(`vpnhide.apk`)의 업스트림 다운로드 링크를 릴리스 노트에 추가합니다. `use_vpnhide` 옵션으로 제어합니다. |
| **NoMount** | [NoMount](https://github.com/maxsteeel/nomount)를 커널에 직접 내장합니다(`CONFIG_NOMOUNT=y`). 마운트를 생성하거나 `/proc/mounts`를 오염시키지 않고 모듈 파일을 주입·은닉하는 VFS 경로 리디렉션 프레임워크입니다. 함께 사용되는 `NoMount-*.zip` 메타모듈의 업스트림 다운로드 링크를 릴리스 노트에 추가합니다. `use_nomount` 옵션으로 제어합니다. |
| **fgetpriority** | [fgetpriority](https://github.com/aerath-stuff/fgetpriority)를 커널에 직접 내장합니다(`CONFIG_FGETPRIORITY=y`). 앱이 `getpriority` / `setpriority` / `ioprio_get` / `ioprio_set`로 다른 앱의 UID를 탐지하는 결과를 은닉하며, 모듈 설치가 필요 없습니다. `use_fgetpriority` 옵션으로 제어합니다(기본값은 꺼짐: Extra Features & Fixes를 사용하면 모든 MidoriSU 변형에 fgetpriority가 KernelSU에 내장되며, 매니저의 KSU Toolkit에서 앱별 예외를 설정할 수 있습니다). |
| **RKP 부팅 상태 green 처리** | 커널 내장 기능(`CONFIG_RKPVB=y`)을 통합하여 함께 사용되는 [RkpScope](https://github.com/midori01/RkpScope) 모듈과 연동해 선택한 앱에 보고되는 RKP verified-boot state를 green으로 만듭니다. 함께 사용되는 `RKP-Scope-*.zip` 모듈의 업스트림 릴리스 링크를 릴리스 노트에 추가합니다. `use_rkpvb` 옵션으로 제어합니다. |
| **유니코드 바이패스 수정 (CVE-2024-43093)** | 항상 활성화됩니다. 비표준 유니코드 인코딩을 이용한 파일시스템 우회 공격을 방지하기 위해 커널의 유니코드 정규화 로직을 패치합니다. |
| **FUSE-BPF 누출 수정** | 항상 활성화됩니다. 캐시된 항목에도 FUSE-BPF 조회 필터를 적용하여 다른 앱의 `Android/data` 및 `Android/obb` 디렉터리 탐지를 방지합니다. |
| **CVE 수정** | 항상 활성화됩니다. 커널 소스에서 CVE-2026-43499(rtmutex), CVE-2026-64560(sighand / POSIX CPU timers) 및 CVE-2026-98260(exec / POSIX CPU timers)을 검사하고, 수정이 없으면 패치를 적용합니다. 서브레벨별 결과는 릴리스 노트에 표시됩니다. |
| **네트워크 및 파일시스템** | 항상 활성화됩니다. TCP BBRv1(`bbr`) 및 BBRv3(`bbr3`), IPSET, 향상된 NAT(IPv6 NAT 및 REDIRECT), TMPFS xattr / POSIX ACL. |
| **TCP 혼잡 제어 모듈** | 각 릴리스에 Magisk / KernelSU용 ZIP이 포함됩니다. WebUI에서 기기 커널에 등록된 알고리즘을 확인하고 새 TCP 연결의 기본값을 변경할 수 있습니다. 선택한 값은 부팅 시 다시 적용되며 **시스템 설정 따르기**로 해제할 수 있습니다. 업데이트 시 설정을 유지하며, KernelSU 기본 핫 설치 또는 호환 파일 기반 설치 프로그램의 즉시 적용을 사용합니다. Magisk에서는 KernelSU 호환 WebUI 앱으로 모듈을 여세요. `build_tcp_congestion_module` 옵션으로 제어합니다(기본값: 꺼짐). |
| **ADIOS I/O 스케줄러** | [ADIOS](https://github.com/firelzrd/adios)를 커널 내장 기본 멀티큐 I/O 스케줄러로 통합합니다. `use_adios` 옵션으로 제어합니다. ADIOS 모듈은 전용 `Build ADIOS Module` 워크플로로 빌드되며, ADIOS가 내장되지 않은 커널(LKM 모드 KernelSU를 사용하는 순정 커널 등)에서는 ADIOS를 LKM으로 로드하고, 이미 내장된 경우에는 스케줄러 전환만 담당합니다. 기본 스케줄러는 WebUI 또는 Action 버튼으로 전환할 수 있으며, 다른 스케줄러를 선택하기 전까지는 시스템 스케줄러를 그대로 유지합니다. |
| **LZ4/ZSTD ZRAM 백엔드** | 선택적으로 커널의 LZ4 및 ZSTD 구현을 공식 LZ4 1.10.0 및 Zstandard 1.5.7 릴리스로 업데이트하고 커널 6.12(6.12.23에서만 테스트됨)의 ZRAM 백엔드를 활성화합니다. `use_lz4_zstd` 옵션으로 제어하며, 6.1 및 6.6 빌드는 변경되지 않습니다. |
| **Ccache** | 의존성 설치 완료 후 60초 대기 시간을 두어 컴파일러 캐시를 안전하게 통합합니다. 여러 워크플로우 실행에 걸쳐 안정적이고 강력한 증분 빌드 속도 향상을 제공합니다. |
| **빌드 메타데이터 커스터마이징** | 컴파일된 이미지에 포함되는 `커널 이름`, `빌드 타임스탬프`, `사용자 이름`, `호스트 이름` 문자열을 자유롭게 설정할 수 있습니다. |
| **추가 기능 및 수정** | [MidoriSU](https://github.com/midori01/KernelSU) 각 브랜치 상단에 포함된 추가 기능 및 수정 커밋을 해당 배리언트에 적용합니다. `use_extra_features` 옵션으로 제어합니다. |
| **KSU 디버그** | `CONFIG_KSU_DEBUG=y`로 빌드하고 eBPF 디버깅용 zstd 압축 `vmlinux` 아티팩트를 업로드합니다. `ksu_debug` 옵션으로 제어합니다. |
| **업스트림 동기화** | 빌드 전에 `kernel_versions.json`의 커널 버전과 소스를 업데이트하고 업스트림에서 SUSFS 패치를 다시 생성합니다. `sync_upstream` 옵션으로 제어합니다. |
| **릴리스 유형** | `release`는 정식 릴리스를 게시하고 커널 버전별로 최신 2개를 유지하며, `pre-release`는 프리릴리스를 게시하고, `no-release`는 빌드 산출물만 업로드합니다. |

---

## ✅ 테스트 완료 기기

본 워크플로우로 빌드한 커널에서 아래 기기들의 동작을 확인했습니다.

| 브랜드 | 모델 |
| :--- | :--- |
| Google | Pixel 7/8/9/10/11 시리즈 (Tensor) |
| Xiaomi | Xiaomi 17 시리즈 (Snapdragon) |
| Xiaomi | REDMI K90 Pro Max (Snapdragon) |
| Xiaomi | POCO F8 Ultra (Snapdragon) |
| Tecno | Tecno Camon 40 Pro 4G (Helio) |
| Motorola | Moto Edge 70 Max (Snapdragon) |
| Lenovo | Legion Y70 2026 (Snapdragon) |
| Lenovo | Legion Y700 Infinite (Snapdragon) |

> [!NOTE]
> **호환성 안내**
> - 나열된 모든 기기는 Android 16 이상, GKI 커널(6.1/6.6/6.12) 환경에서 동작합니다
> - SUSFS 및 Droidspaces 기능은 전 시리즈에서 검증되었습니다
> - 순정 ROM 이용 시 MidoriSU 매니저 또는 Kernel Flasher로 플래시하는 것을 권장합니다

> [!TIP]
> **목록에 없는 기기를 사용 중이라면?**  
> 커널이 정상 동작하는 것을 확인하셨다면 Issue 또는 Pull Request로 알려주세요. 목록에 추가하겠습니다.

---
