### 개요
vue-news는 Hacker News API를 사용하여 뉴스를 조회하는 간단한 뉴스 애플리케이션입니다. Vue.js의 HTTP 통신, 컴포넌트, 디렉티브, 이벤트 처리 등의 기본적인 기능을 살펴볼 수 있습니다.

### 설치 및 실행 방법

1. repository 설치
```
> git clone https://github.com/baewoonsik/internship.git
```
2. vue-todo 디렉토리로 이동
```
> cd internship/vue-news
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
- 뉴스, 질문, 구직정보 조회 / 상세 내용 보기
- 각 페이지별 작성한 유저 상세 정보 보기


### 사용 기술
- Vue.js (version: vue 3.2.13)
- vuex(상태 관리 라이브러리, version: 4.1.0)
- vue-router (version: 4.0.3)
- axios (HTTP 통신 라이브러리, version: 1.3.5)


### 파일구조
```
├── public
│   ├── index.html
│   └── favicon.ico
├── src
│   └── api
│       └── index.js
│   └── assets
│   ├── components
│       └── HeaderToolBar.vue
│       └── ListItem.vue
│   ├── routes
│       └── index.js
│       └── routes.js
│   ├── store
│       └── action.js
│       └── getters.js
│       └── index.js
│       └── mutations.js
│       └── state.js
│   ├── views
│       └── AskView.vue
│       └── ItemView.vue
│       └── JobsView.vue
│       └── NewsView.vue
│       └── UserView.vue
│   ├── App.vue
│   ├── main.js
├── package.json
├── README.md
└── vue.config.js
```

### 시연 화면
![news-list-video](https://user-images.githubusercontent.com/108710990/233008616-e1f38409-37c8-4559-b22c-d3bcfe774a82.gif)

