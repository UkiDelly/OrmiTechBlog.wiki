# Django Mini Blog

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

## 프로젝트 목표

이번 프로젝트는 템플릿도 같이 개발해야하기 때문에, UI의 인터렉션에 많은 시간이 걸릴것으로 판단되어서 복잡도를 낮추고 요구기능을 모두 구현하는것이 프로젝트의 목표

## 요구사항 정리

![요구사항](https://github.com/UkiDelly/OrmiTechBlog/assets/60603701/8c606d0a-16dc-41a9-9834-56a2896a693f)

- 요구사항중 프로필 사진 등록을 위해 `AbstractBaseUser`과 `BaseUserManager`를 이용하여 커스텀 유저 모델을 정의

![Alt text](image-20.png)

## ERD

![TechBlog](https://github.com/UkiDelly/OrmiTechBlog/assets/60603701/baef0bd4-fc26-498a-bc89-1c4b71314dc8)

- 기획 초반에 댓글/대댓글을 모두 하나의 테이블에서 관리하도록 설계
- 복잡도로 인해 시간을 많이 걸릴것으로 판단하여, 두 테이블로 나눠 관리

## WBS

![wbs](https://github.com/UkiDelly/OrmiTechBlog/assets/60603701/4e9a3789-d9db-4be7-99eb-2f413f502254)

- Task 목록

<img width="1512" alt="WBS" src="https://github.com/UkiDelly/OrmiTechBlog/assets/60603701/feac60a6-4bbe-40d8-90cd-a73eaa675b25">

- UI 및 인터렉션 작업이 길어질거라 판단해서 UI 구현에 많은 시간을 투자
- 댓글/대댓글 작업

> Notion url: https://daehyeonsong.notion.site/d023754d574f470a8808a596a0574cd8?v=e6251746092841799a69f14b26aebba6&pvs=4

## 아키텍쳐

**초반 기획**

![초기 아키텍처](Initial%20Architecture.png)

- `EC2` : 장고, uWSGI, Nginx가 설치된 인스턴스
- `RDS` : 데이터 베이스 (`EC2` 내부 접속 이외엔 외부 접속 허용 X)
- `S3` : 이미지 스토리지 (AWS 키가 있어야 접근 가능)

**중간 기획**

![현재 아키텍처](Current%20Architecture.png)

- `LightSail` : 장고, uSWGI, Nginx가 설치된 인스턴스
- `RDS` : 데이터 베이스 (`LightSail` 내부 접속 이외엔 외부 접속 허용 X)
- `S3` : 이미지 스토리지 (AWS 키가 있어야 접근 가능)

**EC2에서 LightSail으로 바꾼 이유**

EC2 t2.micro의 한정된 자원으로 원격 접속할때 끊기는 문제가 발생해서 원할한 작업이 불가능하다는것을 느껴, (3개월) 무료티어에 RAM 2GB가 가능한 LightSail로 변경

변경 이후, 원격 접속이 원할해져 수월할게 배포 준비 가능

## 폴더 구조

```
├── README.md
├── accounts
│   ├── admin.py
│   ├── apps.py
│   ├── forms.py
│   ├── models.py
│   ├── tests.py
│   └── views.py
├── blog
│   ├── admin.py
│   ├── apps.py
│   ├── models.py
│   ├── tests.py
│   └── views.py
├── config.env
├── manage.py
├── myblog
│   ├── asgi.py
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
├── requirements.txt
├── static
└── templates
    ├── accounts
    └── blog
```

- `Blog`와 `Comment`을 분리하여 Blog의 `views.py`에 코드가 몰려 가독성이 떨어지는 것을 방지
- `config.env`에 AWS, DB 정보 등 민감한 정보를 따로 관리

### API 명세서

API 명세서 : [[API 명세서|API 명세서]]

### 페이지

페이지 : [[페이지]]

### 배포 URL

> 배포 URL : http://3.38.241.155:8080/

### 이슈 및 해결

1. 댓글 / 대댓글

   - 댓글은 블로그 상세페이지에 종속되어 있으므로 따로 템플릿을 가질 수 없음
   - `form`의 `submit` 버튼을 클릭시 페이지가 리프레쉬됨 -> 스크롤이 최상단으로 이동
   - 리프레쉬가 발생하면 조회수 카운트가 올라감

2. 배포
   - 무료 티어 EC2의 하드웨어 한계로, 원격 접속이 잘 이루어지지 않음
   - 배포 모드에서는 정적 파일을 부르지 못함
   - uWSGI로 배포할때 접속이 안됌
   - uWSGI가 작동이 안돼니 nginx도 사용하지 못함
