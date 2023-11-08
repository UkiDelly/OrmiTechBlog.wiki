# Django Mini Blog

Django 미니 프로젝트

## 목차

1. [프로젝트 목표](#프로젝트-목표)
2. [요구사항 정리](#요구사항-정리)
3. [ERD](#erd)
4. [WBS](#wbs)
5. [아키텍쳐](#아키텍쳐)
6. [폴더 구조](#폴더-구조)
7. [API 명세서](#API-명세서)
8. [페이지](#페이지)
9. [배포 URL](#배포-url)
10. [이슈 및 해결](#이슈-및-해결)

## 개요

카테고리 내에서 유저들이 원하는 주제로 자유롭게 글을 쓰는 서비스입니다.

## 프로젝트 목표

이번 프로젝트는 템플릿도 같이 개발해야하기 때문에, 기간내에 UI를 포함한 요구기능을 모두 구현하는것이 프로젝트의 목표

## 요구사항 정리

![요구사항](https://github.com/UkiDelly/OrmiTechBlog/assets/60603701/8c606d0a-16dc-41a9-9834-56a2896a693f)

- 요구사항중 닉네임 등록 필드를 추가하고, 제가 원하는 추가필드를 위해 `AbstractBaseUser`과 `BaseUserManager`를 이용하여 커스텀 유저 모델을 정의
- 게시글 작성시, 본문에도 이미지를 넣을 수있데 `ckeditor` 모듈을 추가

## ERD

![TechBlog](https://github.com/UkiDelly/OrmiTechBlog/assets/60603701/baef0bd4-fc26-498a-bc89-1c4b71314dc8)

- `User`

  1. `nickname` 필드 추가
  2. `description` 필드 추가
  3. `profile_image` 필드 추가

- `Like`

  1.  `User`과 `N-N` 관계
  2.  `Post`와 `N-N` 관계

- `Comment`
  - 댓글과 대댓글 테이블 분리

## WBS

![wbs](https://github.com/UkiDelly/OrmiTechBlog/assets/60603701/4e9a3789-d9db-4be7-99eb-2f413f502254)

1. 프로젝트 초반에 API들을 모두 구현
2. 중후반에 UI에 집중

> Notion url: https://daehyeonsong.notion.site/d023754d574f470a8808a596a0574cd8?v=e6251746092841799a69f14b26aebba6&pvs=4

## 서버구조

**초반**

![초기 아키텍처](Initial%20Architecture.png)

- `EC2` : 장고, uWSGI, Nginx가 설치된 인스턴스
- `RDS` : `MarieaDB` 데이터 베이스 (`EC2` 내부 접속 이외엔 외부 접속 허용 X)
- `S3` : 이미지 스토리지 (AWS 키가 있어야 접근 가능)

**중후반**

![현재 아키텍처](Current%20Architecture.png)

- `LightSail` : 장고, uSWGI, Nginx가 설치된 인스턴스
- `RDS` : 데이터 베이스 (`LightSail` 내부 접속 이외엔 외부 접속 허용 X)
- `S3` : 이미지 스토리지 (AWS 키가 있어야 접근 가능)

## 프로젝트 구조

```
├── README.md
├── accounts
│   ├── __init__.py
│   ├── __pycache__
│   ├── admin.py
│   ├── apps.py
│   ├── forms.py
│   ├── migrations
│   ├── models.py
│   ├── tests.py
│   ├── urls.py
│   └── views.py
├── blog
│   ├── __init__.py
│   ├── __pycache__
│   ├── admin.py
│   ├── apps.py
│   ├── forms.py
│   ├── migrations
│   ├── models.py
│   ├── tests.py
│   ├── urls.py
│   └── views.py
├── comments
│   ├── __init__.py
│   ├── __pycache__
│   ├── admin.py
│   ├── apps.py
│   ├── forms.py
│   ├── migrations
│   ├── models.py
│   ├── tests.py
│   ├── urls.py
│   └── views.py
├── config.env
├── config
│   ├── nginx
│   │   └── myblog.conf
│   └── uwsgi
│       ├── myblog.ini
│       └── uwsgi.service
├── manage.py
├── myblog
│   ├── __init__.py
│   ├── __pycache__
│   ├── asgi.py
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
├── requirements.txt
├── static
│   ├── 404.svg
│   ├── css
│   │   ├── blog_detail.css
│   │   └── styles.css
│   ├── heartbutton_1.svg
│   ├── heartbutton_2.svg
│   └── js
│       ├── blog_detail
│       └── scripts.js
└── templates
    ├── 404.html
    ├── accounts
    │   ├── my_info.html
    │   ├── user_change_form.html
    │   ├── user_create_form.html
    │   ├── user_login_form.html
    │   └── user_password_change_form.html
    └── blog
        ├── blog_delete.html
        ├── blog_detail.html
        ├── blog_form.html
        ├── blog_list.html
        ├── category_search.html
        ├── index.html
        ├── my_blog.html
        └── search.html
```

- `config/` 폴더에 배포 관련 설정 파일들 관리
- `config.env`에 AWS, DB 정보 등 민감한 정보를 따로 관리

### API 명세서

API 명세서 : [[API 명세서|API 명세서]]

### 페이지

페이지 : [[페이지]]

### 배포 URL

> 배포 URL : http://3.38.241.155:8080/

### 이슈 및 해결

1. 댓글 / 대댓글

   <strong style=" color: red;">문제</strong>

   - 댓글 UI는 게시글 상세페이지에 같이 존재
   - 댓글 작성 `form`의 `submit` 버튼을 클릭시 페이지가 리프레쉬됨 -> 스크롤이 최상단으로 이동
   - 리프레쉬가 발생하면 조회수 카운트가 올라감

   <strong style=" color: green;">해결 방법</strong>

   - 댓글 API는 `JsonResponse`를 사용
   - `form`의 `submit` 대신 `JavaScript`를 사용해서 처리
   - `JavaScript`로 댓글을 처리하기에 페이지 리프레쉬 발생 X -> 조회수 카운트 되지 않음

2. 404 페이지

   - 디버그 모드를 해제했을때 404 페이지의 정적 파일들이 로드되지 않은 문제가 발생
   - `collectstatic` 명령어를 사용했음에도 로드되지 않음
   - 시간이 부족하여 해결하지 못한게 아쉬움

3. 배포

   - 무료 티어 EC2의 메모리 한계로, 원격 접속이 잘 되지 않고 끊겨 원할한 설정이 불가능

     - 서버구조를 수정하고 LightSail로 변경 (2GB RAM) -> 원격 접속이 원할해짐

   - uWSGI 사용하여 서버 실행해도 접속이 불가능
     - 시간 부족으로 문제 해결 실패 및 배포 실패
