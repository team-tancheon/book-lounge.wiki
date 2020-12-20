- [리포지토리에 Github WIKI를 하위 모듈로 포함하는 방법](https://brendancleary.com/2013/03/08/including-a-github-wiki-in-a-repository-as-a-submodule/)
- Git bash 사용 시 한글 깨지는 문제는 https://recoveryman.tistory.com/328 링크에서 해결 가능

```
git clone https://github.com/team-tancheon/book-lounge.git

cd 'book-lounge/토비의 스프링/1주차'

-- ex. git submodule add https://github.com/ksw6169/toby-of-spring.wiki.git '김성원_1주차'
git submodule add {git wiki path} {alias}

git commit -m {commit message}

git push
```