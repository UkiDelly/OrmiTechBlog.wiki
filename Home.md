# Django Mini Blog

## 목차

1. [프로젝트 목표](#프로젝트-목표)
2. [기능 명세서](기능%20명세서/API%20명세서.md)
3. 개발 일정
4. ERD
5. 데이터 플로우
6. 아키텍쳐
7. 프로젝트 구조
8. 배포 URL
9. 문제점

### 프로젝트 목표

이번 프로젝트는 템플릿도 같이 개발해야하기 때문에, UI의 인터렉션에 많은 시간을 할애하게 될껄 알기에 복잡도를 낮추고 요구기능을 모두 구현하는것이 프로젝트의 목표

> 배포 URL : http://ec2-3-36-31-98.ap-northeast-2.compute.amazonaws.com:8080/

https://daehyeonsong.notion.site/d023754d574f470a8808a596a0574cd8?v=e6251746092841799a69f14b26aebba6&pvs=4

![Alt text](image/WBS.png)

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

## 특징

## 기능
