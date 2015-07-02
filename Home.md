# FFani.Mation
### (Fire and Forget Animation Toolkit for Unity)

유니티용 Fire and Forget 애니메이션 툴킷

#### 현재 버전
0.9.0

#### 개요

이 툴킷은 iTween을 사용하면서 직면했던 문제점들을 해결하기 위해 제작되었다.
유니티용으로 게임을 만들면서 가장 유명한 Fire and Forget (이하 FaF) 애니메이션 툴킷인 iTween을 사용하고 있었으나,
많은 부분에서 불편함을 느끼고
이를 해결할 새로운 애니메이션 툴킷을 필요하다고 생각하여 직접 개발하였다.

#### 설치 방법
- 아래의 유니티 패키지를 다운로드하여 임포트할 것.
https://github.com/unseon/FFani.Mation/raw/master/FFaniMation.unitypackage

#### 사용 방법

#### 현재의 iTween의 문제점
iTween은 상당히 강력한 기능을 가지고 있으나, 현재 iTween은 아래와 같은 문제가 있다.

1. 사용할 수 있는 컴포넌트가 제한
2. iTween 애니메이션을 이어 붙여서 사용하는 등의 구조화하기가 힘듬
3. 불편한 콜백
4. 코드 가독성
5. 성능 문제: iTween 하나당 컴포넌트 하나가 생성됨

#### 앞으로의 과제
툴킷 자체의 완성도를 높임
- 이징 커브 옵션 설정
- 반복, 반복 회수
- FFani.Moment
- FFaniMomentBehaviour

iTween기능을 Following
- 곡선 패스 애니메이션
- 에디터
