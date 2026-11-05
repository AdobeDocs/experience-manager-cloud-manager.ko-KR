---
title: Cloud Manager 2026.11.0 릴리스 노트
description: Adobe Managed Services의 Cloud Manager 2026.11.0 릴리스에 대해 알아봅니다.
feature: Release Information
exl-id: cc1dc94b-129d-4de7-8e57-8fc5dcba7d9f
TQID: 'https://experienceleague.adobe.com/4zfTpSYuFwrJZ-oeL1SObT14v2Rd--Z1hKn5JllHAro'
product_v2:
  - id: c68cd75e-5bca-4bc3-a60e-9e183f816441
    internal-label: Experience Manager Cloud Manager
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
feature_v2:
  - id: ed762d86-a04b-452b-a08f-86359bb8ff27
    internal-label: Configuration and operations
subfeature_v2:
  - id: c21ccc2b-e0c8-4853-bf41-f12259ed93f8
    internal-label: Release information
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: b48085c8209c0802f6f2d321865bd1a1ee786139
workflow-type: tm+mt
source-wordcount: '324'
ht-degree: 10%
---

# Adobe Managed Services의 Cloud Manager 2026.11.0 릴리스 노트 {#release-notes}

<!-- add "hold: true" to metadata above to be able to commit/merge to Main WITHOUT Publishig -->

<!-- RELEASE WIKI  https://wiki.corp.adobe.com/display/DMSArchitecture/Cloud+Manager+2025.04.0+Release -->

Adobe Managed Services의 [!UICONTROL Cloud Manager] 2026.11.0 릴리스에 대해 알아봅니다.

또한 [최신 Adobe Experience Manager as a Cloud Service 릴리스 정보](https://experienceleague.adobe.com/ko/docs/experience-manager-cloud-service/content/release-notes/home)도 살펴보십시오.

## 릴리스 일자 {#release-date}

[!UICONTROL Cloud Manager] 2026.11.0의 릴리스 날짜는 2026년 11월 5일 목요일입니다.
<!-- There are no significant new features or bug fixes in the May Cloud Manager release. -->

다음 예정 릴리스는 2026년 12월 3일 목요일입니다.

<!-- SAVE FOR FUTURE POSSIBLE USE There are no significant new features or bug fixes in the May Cloud Manager release. -->

## 새로운 기능 {#new-features}

### AEM Managed Services용 웹 계층 파이프라인 {#web-tier-pipelines}

이제 Cloud Manager은 AMS 프로그램에 전용 웹 계층 파이프라인을 지원하므로 팀이 전체 스택 배포와 독립적으로 Dispatcher 및 웹 계층 구성을 배포할 수 있습니다. 이렇게 하면 불필요한 전체 파이프라인 실행을 줄이면서 웹 계층 변경 사항을 더 빠르게 반복할 수 있습니다.

웹 계층 파이프라인이 구성되면 전체 스택 파이프라인은 배포 충돌을 방지하기 위해 해당 환경에 대한 웹 계층 배포를 자동으로 건너뜁니다. 웹 계층 파이프라인을 제거하면 기본 배포 동작이 자동으로 복원됩니다. <!-- CMGR-27553 -->

[웹 계층 구성 파이프라인](/help/overview/ci-cd-pipelines.md#web-tier-config-pipelines)을 참조하십시오.

## Beta 프로그램 {#beta-program}

현재 사용 가능한 베타 프로그램 기회가 없습니다.

<!--
To get exclusive access to upcoming features before their general release, participate in Cloud Manager's beta programs.

>[!IMPORTANT]
>
>Beta releases contain issues and are provided without warranty of any kind. Adobe has no obligation to maintain, correct, update, change, modify or otherwise support (through Adobe Support Services or otherwise) the beta releases. Customers use beta releases at their own risk. Do not rely on the correct functioning or performance of beta releases, or on any accompanying documentation or materials. Features and APIs in beta are subject to change without notice. Any use of the beta releases is entirely at the customer's own risk.

The following beta program opportunity is currently available:
-->

## 버그 수정 {#bug-fixes}


* 대규모 프로젝트에서 코드 품질 검사에 실패합니다. 코드 품질(SonarQube) 스캔은 멀티기가바이트 디버그 로그를 생성하고 특정 번들 라이브러리를 스캔할 때 종료되어 빌드가 실패합니다. 영향을 받는 프로젝트에서 정상적으로 완료되도록 스캔이 수정되었습니다. (CMGR-80025)

* 사이트 사용 CSV 내보내기에 월 레이블이 1개월 이동되었습니다. 라이선스 > 사이트 사용 세부 정보 페이지에서 CSV 내보내기는 UTC 이후 시간대의 사용자에 대해 월 레이블이 1개월 앞으로 이동했음을 보여 줍니다. 이제 사용자의 시간대에 관계없이 내보내기에 올바른 월 레이블이 표시됩니다. (CMGR-80903)

* 액세스 토큰 이름을 다시 사용하면 더 이상 기존 토큰을 덮어쓰지 않습니다. 프로그램 내에서 기존 액세스 토큰 이름을 다시 사용하면 공유 토큰이 덮어쓰기되고 중복 액세스 비밀이 생성됩니다. 이제 Cloud Manager은 토큰 이름 재사용을 올바르게 처리하므로 실수로 덮어쓰거나 중복되지 않습니다. (CMGR-81236)


<!--
Known Issues {#known-issues}
-->
