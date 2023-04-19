### 개요
vue-todo는 할 일 목록을 관리할 수 있는 간단한 To-Do List 애플리케이션입니다. Vue.js의 데이터 바인딩, 컴포넌트, 디렉티브, 이벤트 처리 등의 기본적인 기능을 살펴볼 수 있습니다.

### 설치 및 실행 방법

1. 해당 repository 설치
```
> git clone https://github.com/baewoonsik/internship.git
```
2. vue-todo 디렉토리로 이동
```
> cd internship/vue-todo
```
3. 패키지 설치
```
> npm install
```
4. 실행
```
> npm run serve
```

### 주요 기능
- todo 추가/삭제
- 완료된 todo 체크/체크 해제
- todo 목록 삭제/모두 삭제

### 사용 기술
- Vue.js (version: vue 3.2.13)
- Vuex (상태 관리 라이브러리, version: 4.1.0)

### 파일구조
```
├── public
│   ├── index.html
│   └── favicon.ico
├── src
│   └── assets
│   ├── components
│       └── common
│           └── TodoModal.vue
│       └── TodoFooter.vue
│       └── TodoHeader.vue
│       └── TodoInput.vue
│       └── TodoList.vue
│   ├── store
│       └── store.js
│   ├── App.vue
│   ├── main.js
├── package.json
├── README.md
└── vue.config.js
```

### 시연 화면
![todo-list-video](https://user-images.githubusercontent.com/108710990/233008370-eb66d801-61a6-4ba4-820a-d12a92c8ee56.gif)
