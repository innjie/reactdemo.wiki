# 0.Start

2022.05.30 ~

리액트 기초 강의
[Lecture Link](https://www.inflearn.com/course/react-%EC%83%9D%ED%99%9C%EC%BD%94%EB%94%A9/dashboard)


***

# 1. Development Environment
## 디렉토리
>public
index.html이 있는 위치. html 파일에서 `<div id = "root"></div>` 부분에 컴포넌트가 들어가야 한다.
컴포넌트 파일은 src 내 파일을 수정해서 작동시킨다.

>src
js 파일이 있는 위치. 컴포넌트 구성 파일이 존재한다. 

## 컴포넌트
데이터가 주어지면 UI를 만들고 API로 변환 작업을 수행하는 요소

### 클래스형 컴포넌트
Stateful 컴포넌트라고도 한다. state 기능, 라이프 사이클 이용 가능. 구현 시 render 함수가 필요하다.

### 함수형 컴포넌트
Stateless 컴포넌트라고도 한다. 선언에 용이하고, 비교적 메모리 자원을 적게 활용한다. State를 직접 조작할 수 없어 setter를 사용해야 한다.
단순하게 데이터를 받아 UI에 뿌려주는데에 사용하면 좋다.

