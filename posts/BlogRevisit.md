---
title: "실무 찍먹하고 다시 본 내 블로그 👀"
date: "2026-12-07"
description: "잘 돌아가는 줄 알았던 내 블로그에서 에러 하나 없이 새고 있던 구멍 3개"
category: "Dev"
---

# 다시 열어본 이유

회사에서 남이 짠 코드를 보다 보면 화면에선 멀쩡한데 뒤에선 따로 노는 코드를 진짜 자주 만난다.

어디서부터 어디까지가 하드코딩인지 모르겠는 코드, 내 pc에선 되는데 다른 사람 pc에선 안 되는 버그 같은 거..

그런 걸 몇 달 잡다 보니까 문득 이런 생각이 들었다.

'4월에 배포한 내 블로그는 괜찮나?'

그래서 프론트, 백, content 레포를 전부 다시 열어봤다. 왜 이따위로 만들었지 싶은 게 있으면 고치고, 아니면 그냥 두기로 하고.

결과는 운영 중인데 아무도 몰랐던 구멍 세 개.

---

# 6하원칙으로 정리하면

누가 : 나 (이 블로그 만든 사람, 지금은 실무 찍먹 중)

언제 : 4월에 배포하고 12월 7일에 다시 봄

어디서 : TaeSeungBlog (React + Spring Boot) 와 seung-content (글, 댓글, 방명록, 방문자 통계를 담고 있는 레포)

무엇을 : 잘 돌아가는 것처럼 보였지만 실제론 새고 있던 구멍 3개

어떻게 : 코드 다시 읽기 -> 운영 데이터 확인 -> 로컬에서 재현 -> 수정 -> 배포 후 운영에서 다시 확인

왜 : 맨 아래에 따로

---

# 구멍 1. 방문자 통계가 4월 23일 이후로 한 번도 저장된 적이 없었다

이 블로그는 db가 없다. 그래서 방문자 수는 서버 메모리에 모아두고 5분마다 GitHub 이슈 본문에 json으로 저장하는 식으로 만들었었다. (서버가 재시작돼도 이슈에서 다시 불러오게)

근데 그 통계 이슈(#15)를 열어보니까 마지막 수정 시간이 만든 시간이랑 똑같았다. 2026-04-23.

즉, 7달 넘게 저장이 한 번도 안 된 거다;;

원인은 이 한 줄이었다.

```java
// VisitorService.persist()
gitHubApiClient.patch(url, Map.of("body", body));
```

RestTemplate을 `new RestTemplate()`로 그냥 만들면 안쪽에서 HttpURLConnection을 쓰는데, 얘는 PATCH 메서드를 못 보낸다. 로컬에 가짜 서버 하나 띄워놓고 보내보니까 바로 이렇게 터졌다.

```text
I/O error on PATCH request for "http://127.0.0.1:59307/repos/o/r/issues/15": Invalid HTTP method: PATCH
```

진짜 어이없는 건 이거다. 4월 14일에 방명록 삭제(이슈 닫기)를 만들 때 똑같은 에러를 이미 겪었고, 그때 POST로 보내면서 헤더로 PATCH라고 알려주는 `patchWithPost()`를 만들어서 해결했었다. 근데 9일 뒤에 방문자 통계를 만들면서 그걸 까먹고 또 그냥 PATCH를 쓴 거..

4월 소개글에 GitHub 호출을 한 클래스로 모아놔서 '한 곳만 수정하면 되는 구조'라고 자랑까지 해놨는데 , 그 한 곳 안에 PATCH 보내는 방법이 두 개 있었고 하나는 안 되는 거였다 ㅋ

그럼 7달 동안 왜 몰랐냐면

```java
} catch (Exception e) {
    log.warn("방문자 통계 저장 실패: {}", e.getMessage());
}
```

실패하면 warn 로그 한 줄 찍고 끝이었거든. 서버 로그를 들어가 볼 일이 없으니 볼 사람도 없고, 통계 화면은 메모리에 있는 값을 보여주니까 멀쩡해 보였다. 배포해서 서버가 재시작될 때마다 조용히 0부터 다시 쌓이고 있었을 뿐..

고친 건 단촐하다. 이미 검증된 방식으로 맞추고, 안 되는 `patch()`는 아예 지워버렸다. 남겨두면 또 누가(아마 나) 쓴다.

```java
// 기본 RestTemplate 은 PATCH 를 못 보내므로 방명록 삭제와 같은 방식(POST + X-HTTP-Method-Override)으로 보낸다
gitHubApiClient.patchWithPost(url, Map.of("body", body));
```

## 덤. 비로그인 방문자가 anonymousUser로 찍히고 있었다

이슈에 남아있던 4월 데이터를 보니까 키가 `anonymous`가 아니라 `anonymousUser`였다.

```java
String key = (username != null && !username.isBlank()) ? username : "anonymous";
```

난 로그인 안 하면 username이 null로 들어올 줄 알았거든? 근데 permitAll로 열어둔 경로에선 Spring Security가 비로그인 요청에도 익명 인증 객체(AnonymousAuthenticationToken)를 넣어주고, `@AuthenticationPrincipal String`에는 null이 아니라 "anonymousUser"라는 문자열이 들어온다. 즉 저 null 체크는 한 번도 true가 된 적이 없었다.

```java
boolean isMember = username != null && !username.isBlank() && !"anonymousUser".equals(username);
String key = isMember ? username : "anonymous";
```

---

# 구멍 2. 글 수정만 하면 카테고리가 Dev로 바뀐다

블로그 안에 관리자 전용 글쓰기, 수정 화면을 만들어놨다. (지금 이 글도 거기서 쓰는 중) 수정 화면은 기존 글을 불러와서 칸을 채우는데

```ts
setCategory(post.category || CATEGORIES[0]); // CATEGORIES[0] = 'Dev'
```

서버의 글 상세 응답(PostDetailDto)에 category가 아예 없었다. 그러니 `post.category`는 항상 undefined -> 항상 Dev.

예를들어 Act. 카테고리인 이모지 글을 오타 하나 고치려고 수정 저장하면 카테고리가 Dev로 덮어써진다. 에러 하나 없이.

웃긴 건 프론트 타입에는 있다고 되어 있었다는 거.

```ts
export interface PostDetail extends Post {   // Post 안에 category 있음
    content: string;
}
```

타입스크립트 타입은 내가 정한 약속일 뿐이지 서버가 진짜 그 값을 보내는지는 확인해주지 않는다. 운영 api 응답 json 키를 찍어보니까 `content, date, description, filename, title` 다섯 개가 전부였다.

서버 dto에 category를 넣어서 해결.

```java
.category(frontmatter.getOrDefault("category", "기타"))
```

근데 서버만 고치면 끝인 줄 알았는데 수정 화면 선택지가 Dev, Etc. 두 개뿐이라 Act.는 화면에 또 Dev로 보였다. (저장은 Act.로 되는데 눈에는 Dev..) 그래서 선택지에 없는 카테고리면 붙여서 보여주게 프론트도 한 줄 고쳤다.

```ts
const categoryOptions = CATEGORIES.includes(category) ? CATEGORIES : [...CATEGORIES, category];
```

---

# 구멍 3. 설정 파일은 5분, 주석은 10분, 실제는 무한

글 목록이랑 상세는 매번 GitHub API를 부르면 느리고 호출 횟수도 아까워서 캐시를 걸어놨었다. 근데 캐시 만료 시간을 세 군데서 다 다르게 말하고 있었다.

```yaml
# application.yml
spring:
  cache:
    type: caffeine
    caffeine:
      spec: maximumSize=100,expireAfterWrite=5m
```

```java
// PostService 주석
// 새 글을 올린 직후 10분 자동 만료를 기다리지 않고 즉시 반영하고 싶을 때 호출

// CacheConfig
@Bean
public CacheManager cacheManager() {
    return new ConcurrentMapCacheManager("posts", "postDetail");
}
```

Spring Boot는 내가 CacheManager 빈을 직접 만들면 그쪽 자동설정을 통째로 빼버린다. 그래서 yml의 caffeine 설정은 그냥 무시되고, 만료 없는 ConcurrentMap으로 돌고 있었다.

content 레포에 글을 직접 올리면 헤더에 만들어둔 '전송!!🚀' 버튼(캐시 초기화)을 누르거나 서버가 재시작되기 전까지 목록에 영영 안 뜨는 구조였던 거다. 편하라고 만든 버튼인 줄 알았는데 사실상 필수였던 셈 ㅋ

고친 건 빈을 지우고 Boot가 yml대로 만들게 둔 것뿐이다.

```java
@Configuration
@EnableCaching
public class CacheConfig {
    // CacheManager 를 여기서 직접 만들지 않는다 -> yml 의 caffeine 설정(5분 만료)이 그대로 적용된다
}
```

---

# 어떻게 확인했냐면

감으로 고치고 싶진 않아서 순서를 정해놓고 했다.

1. 운영 데이터 먼저 확인 : 이슈 #15 수정 시간, 운영 api 응답 json 키
2. 원래 코드로 로컬에서 재현 : GitHub 호출은 전부 가짜로 막아두고 테스트로 찍어봄
3. 고친 코드로 같은 테스트 다시
4. 커밋 4개로 나눠서 push -> GitHub Actions로 서버 배포 (프론트는 gh-pages) -> 운영에서 다시 확인

로컬에서 찍어본 결과는 이랬다.

```text
[원래 코드]
비로그인 방문 키   : anonymousUser
글 상세 category  : 없음
실제 캐시         : ConcurrentMapCacheManager (만료 없음)
patch()          : Invalid HTTP method: PATCH

[고친 코드]
비로그인 방문 키   : anonymous
글 상세 category  : Act.
실제 캐시         : CaffeineCacheManager (expireAfterWrite PT5M)
통계 저장         : POST + X-HTTP-Method-Override: PATCH
```

배포하고 나서 운영도 다시 봤다. 글 상세 응답에 category가 들어오고, 수정 화면에서도 Act.가 제대로 뜬다.

근데 통계 이슈 #15는.. 배포하고 방문 한 번 찍고 저장 주기(5분)를 넘겨서 기다렸는데도 그대로였다;;

하나씩 지워보면

- GitHub에 서버랑 똑같은 모양으로(POST + X-HTTP-Method-Override) 직접 보내보면 200으로 잘 받는다. 요청 모양은 문제 없음
- 서버가 이슈 읽는 건 된다. (방명록 목록이 잘 나옴)
- 근데 4월 23일 이후로 서버가 이슈를 새로 쓰거나 고친 흔적이 하나도 없다
- 6월 27일에 서버 토큰 바꾸는 워크플로를 돌렸는데 실패로 끝나 있었다 (로그는 이미 만료돼서 못 봄)

그럼 남는 건 서버가 쓰는 토큰이다. 지금 서버에 들어가 있는 토큰에 이슈 쓰기 권한이 없는 거 아닌가 싶다.

코드 구멍 하나 막았더니 그 뒤에 구멍이 또 있었던 셈.. 서버 로그 까보고 확인되면 여기에 덧붙이겠다.

---

# 알고는 있지만 지금은 안 고친 것

다 고치면 좋겠지만 지금 규모에선 문제 안 되는 것들이라 메모만 해둔다.

- 글 목록을 parallelStream으로 병렬 호출하는데, 이건 cpu 코어 수만큼만 도는 공용 풀을 쓴다. 서버가 1 OCPU라 주석에 써놓은 '10개가 한꺼번에'처럼은 안 돈다. (캐시가 있어서 체감은 없음)
- 토큰이 없거나 만료되면 서버는 401이 아니라 403을 준다. 프론트 axios에 401 처리를 해놨는데 실제로 탈 일이 거의 없고, 프론트에서 만료시간을 미리 체크하는 쪽이 일을 다 하고 있다.
- 관리자 아이디가 프론트 파일 여섯 군데에 하드코딩돼 있다. 권한 검사는 서버에서 하니까 보안 문제는 아닌데 , 아이디 바꿀 일 생기면 여섯 번 고쳐야 한다..

---

# 왜 이게 이제서야 보였냐면

이번에 걸린 세 개는 공통점이 있다. 전부 에러 하나 없이 잘 돌아가는 것처럼 보였다는 거.

4월의 나는 화면에 잘 나오면 끝인 줄 알았거든. 근데 회사에서 '내 pc에선 되는데' 같은 버그를 몇 번 잡다 보니까 이제는 화면보다 실제 데이터를 먼저 까보게 된다. 이번에도 시작은 이슈 수정 시간 하나 확인한 거였다.

실무 찍먹하고 바뀐 시야라면 딱 이 정도인 듯..

4월의 나한테 하나만 말해주자면 catch에 log.warn 한 줄 넣고 끝내지 말자. 아무도 안 본다 ㅋ
