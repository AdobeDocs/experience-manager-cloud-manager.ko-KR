---
title: Cloud Manager 2026.12.0 릴리스 노트
description: Adobe Managed Services의 Cloud Manager 2026.12.0 릴리스에 대해 알아봅니다.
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
source-git-commit: f8852a4adcf4193b69455834e9bcc8ffb518993a
workflow-type: tm+mt
source-wordcount: '299'
ht-degree: 11%
---

# Adobe Managed Services의 Cloud Manager 2026.12.0 릴리스 노트 {#release-notes}

<!-- add "hold: true" to metadata above to be able to commit/merge to Main WITHOUT Publishig -->

<!-- RELEASE WIKI  https://wiki.corp.adobe.com/display/DMSArchitecture/Cloud+Manager+2025.04.0+Release -->

Adobe Managed Services의 [!UICONTROL Cloud Manager] 2026.12.0 릴리스에 대해 알아봅니다.

또한 [최신 Adobe Experience Manager as a Cloud Service 릴리스 정보](https://experienceleague.adobe.com/ko/docs/experience-manager-cloud-service/content/release-notes/home)도 살펴보십시오.

## 릴리스 일자 {#release-date}

[!UICONTROL Cloud Manager] 2026.12.0의 릴리스 날짜는 2026년 12월 3일 목요일입니다.
<!-- There are no significant new features or bug fixes in the May Cloud Manager release. -->

다음 예정 릴리스는 2027년 1월 21일 목요일입니다.

<!-- SAVE FOR FUTURE POSSIBLE USE There are no significant new features or bug fixes in the May Cloud Manager release. -->

## 새로운 기능 {#new-features}

이번 달 Cloud Manager 릴리스에는 새로운 기능이 없습니다.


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

* 예약된 프로덕션 배포를 중지하는 동안 오류가 반환되었습니다. cancel 명령이 내부적으로 잘못 해석되어 일정 단계에서 프로덕션 배포를 취소하지 못했습니다. HTTP 500 오류가 발생했습니다. 이제 예약된 프로덕션 배포 중지가 올바르게 작동합니다. (CMGR-82228)
* 파이프라인 실행 세부 정보가 결과의 첫 페이지 이후에 열리지 않았습니다. 현재 페이지에 없는 파이프라인의 실행 세부 정보를 잘못 열어 로드하지 못했습니다. 이제 선택한 파이프라인이 로드되고 프로그램의 파이프라인 수에 관계없이 실행 세부 정보가 안정적으로 열립니다. (CMGR-82574)
* Git 프록시를 통해 1MB보다 큰 Git 푸시가 실패했습니다. HTTP 헤더가 업스트림으로 잘못 전달되었기 때문에 팩이 약 1MB를 초과하는 Git 푸시가 실패했습니다. 이제 Cloud Manager Git 프록시를 통해 큰 푸시가 성공적으로 완료되었습니다. (CMGR-82704)
* 토큰을 만들거나 이름을 바꿀 때 액세스 토큰 이름 오류가 표시되지 않았습니다. 저장소 액세스 토큰을 만들거나 이름을 바꿀 때 이미 사용 중인 이름 또는 예약된 이름과 같은 오류가 UI에 표시되지 않아서 사용자에게 피드백이 없습니다. 이제 이러한 유효성 검사 메시지가 올바르게 표시됩니다. (CMGR-81582)


<!-- There are no significant bug fixes in the December 2027 Cloud Manager release. -->

<!-- ## Known issues {#known-issues} -->


