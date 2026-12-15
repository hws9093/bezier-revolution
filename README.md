# 베지에 회전체 렌더러

C++17 · Direct3D 11 · HLSL

베지에 곡선 하나를 바꿔 구, 토러스, 절두체 같은 회전체를 만드는 그래픽스 실습입니다.

![베지에 단면과 그 단면을 회전해 생성한 토러스](media/torus.jpg)

## 구현에서 고민한 점

곡선 위의 점을 축 주위로 돌려 표면을 만들고, 접선 방향을 이용해 표면 법선을 계산합니다. 곡선의 모양뿐 아니라 조명에서 드러나는 표면 방향까지 확인할 수 있게 했습니다.

## 코드 읽는 순서

[BezierRevolvedSurfaceGenerator.cpp](src/BezierRevolvedSurfaceGenerator.cpp) → [BasicVS.hlsl](shaders/BasicVS.hlsl) → [BasicPS.hlsl](shaders/BasicPS.hlsl).

## 구현 흐름

베지에 단면에서 반지름과 높이를 구한 뒤 축 주위로 여러 번 샘플링해 정점을 만듭니다. 단면의 접선과 회전 방향에서 법선을 구해, 단면을 바꿨을 때 조명이 따라 변하는 것을 확인할 수 있습니다.

## 실행·공개 범위

Windows, Visual Studio C++ 도구, Windows SDK, CMake가 필요합니다.

~~~sh
cmake -S . -B build
cmake --build build --config Release
~~~

## 검증과 한계

Windows에서 Release 빌드를 확인했습니다. README 이미지에서 단면과 토러스 결과를 비교할 수 있습니다.

## 포트폴리오

[전체 프로젝트 목록](https://github.com/hws9093/project-portfolio)
