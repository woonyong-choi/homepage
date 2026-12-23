---
navigation:
  - label: Search
    href: /docs/
    match: [/docs/, /search/, /tags/]
  - label: Blog
    href: /blog/
    match: [/blog/]
sections:
  - id: hero
    type: hero
    enabled: true
    video:
      src: /media/woonyong-interview.mp4
      poster: /media/woonyong-interview-poster.jpg
      title: 최우녕 인터뷰
    action:
      label: 프로젝트 영상 보기
  - id: projects
    type: projects
    enabled: true
    items:
      - title: 직접 만든 SQL 엔진
        description: SQL의 해석부터 B+트리 탐색, 페이지 단위 파일 입출력과 메모리 관리까지 연결한 작은 SQL 엔진을 설계하고 구현했습니다.
        link:
          label: 글 읽기
          href: /blog/disk-bplus-tree-sql-engine/
        image:
          src: /assets/sql-postgresql-execution-flow.gif
          alt: SQL 문장이 파서와 계획, 실행을 거쳐 저장 접근까지 이어지는 흐름도
  - source: pages/tech.md
  - source: interviews/index.md
  - id: contact
    type: contact
    enabled: true
    mode: newsletter
    title: 소식 받아보기
    description: 새 글과 프로젝트 소식을 이메일로 보내 드립니다.
    button: 구독
    icon:
      src: /theme/assets/icons/communication/newsletter.png
      alt: ""
    email: woonyong.contact@gmail.com
---

# 백엔드 개발자 최우녕입니다

기능 개발과 프로젝트 운영을 맡아 왔으며, 지금은 백엔드 개발에 집중하고 있습니다.
