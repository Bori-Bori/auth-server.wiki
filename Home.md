# Bori-Bori Auth Server Wiki!

## Server API

|API Name|Link|
|:------:|:------:|
|Login|[✅ Login](https://simyeon-workspace.notion.site/Login-29e8879af67d430c8b5069a7ac0ef51d)|
|Refresh|[✅ Refresh](https://simyeon-workspace.notion.site/Token-Refresh-e437e767b1ff47ca9981b3886708e9cc)|

## 전체 서버 Architecture
<img width="623" alt="스크린샷 2022-12-01 오후 5 34 30" src="https://user-images.githubusercontent.com/79268661/205045604-89d13d6d-0be5-492d-b0e1-41ae7e00da3d.png">

## 서버 Architecture

<img width="888" alt="image" src="https://user-images.githubusercontent.com/79268661/205047640-82299aef-5222-4038-a7c3-d62b263c8cbe.png">

## 📒 Stack Version
* Framework : Spring Boot (2.7.5)

* Language : Java 17 (open jdk 17)

* Web Server : Netty

* Web Library :spring reactive web mvc (Spring Web)

* Database : Cassandra

* Event Queue : kafka, zookeeper
  * topics : profile, reply

* tool : Docker

* Build : Gradle (7.5.1)

* Deploy : MicroSoft Azure VM

* 1core, 1Ram (Swap Memory 8G), 30G HDD


## DB ERD
<img width="924" alt="스크린샷 2022-12-01 오후 8 34 31" src="https://user-images.githubusercontent.com/79268661/205043152-9beb94d1-98e8-4ed5-a3e1-e10856eca984.png">

### 🔗 Reference

* [✅ Auth Server Repository](https://github.com/Bori-Bori/auth-server)

* [✅ Book Server Repository](https://github.com/Bori-Bori/book-server)
책 정보를 외부 API를 통하여 수집 및 제공해주는 서비스입니다.

* [✅ Board Server Repository](https://github.com/Bori-Bori/board-server)
보리보리 서비스의 게시글 서비스를 제공하는 서버입니다.

* [✅ BoriBori Wiki](https://simyeon-workspace.notion.site/Bori-Bori-881dcdee1688425bb8c887d637cac598)

* [✅ API 명세서](https://simyeon-workspace.notion.site/API-eb991d72d50d4f5c8069334874fc6442)
