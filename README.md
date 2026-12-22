# L2026_Cpp_Review

Unreal C++에서 Pawn, PlayerController, 로켓과 메시 컴포넌트를 복습하는 프로젝트입니다.

## 처음 실행하기

1. Unreal Engine **5.7**과 Git LFS를 설치합니다. C++ 모듈을 빌드하려면 Visual Studio와 **C++를 사용한 게임 개발** 워크로드, Windows SDK도 설치합니다.
2. PowerShell에서 저장소를 받아 에셋까지 내려받습니다.

~~~powershell
git lfs install
git clone https://github.com/baekjunha/L2026_Cpp_Review.git
cd L2026_Cpp_Review
git lfs pull
~~~

3. [`L2026_Cpp_Review.uproject`](./L2026_Cpp_Review.uproject)를 엽니다. 기본 시작 맵은 `/Game/CPP_REVIEW`입니다.

## 어디부터 보면 되나요?

| 파일 | 역할 |
| --- | --- |
| [`Content/CPP_REVIEW.umap`](./Content/CPP_REVIEW.umap) | C++ 동작 확인용 레벨 |
| [`Source/L2026_Cpp_Review/MyPawn.cpp`](./Source/L2026_Cpp_Review/MyPawn.cpp) | Pawn 구현 |
| [`Source/L2026_Cpp_Review/MyPlayerController.cpp`](./Source/L2026_Cpp_Review/MyPlayerController.cpp) | 플레이어 제어 |
| [`Source/L2026_Cpp_Review/MyRocket.cpp`](./Source/L2026_Cpp_Review/MyRocket.cpp) | 로켓 구현 |

## 확인 순서

CPP_REVIEW 맵에서 Play를 누르고, PlayerController와 Pawn의 연결을 먼저 확인하세요. 이어서 로켓 코드와 정적 메시 컴포넌트를 읽어 보면 레벨 속 객체와 C++ 클래스의 관계를 파악할 수 있습니다.

콘텐츠 브라우저에서 `/Game`은 저장소의 `Content` 폴더입니다. 맵을 열었는데 에셋이 비어 보이면 먼저 프로젝트 폴더에서 `git lfs pull`을 실행했는지 확인하세요.
