# 변경점

## 릴리스 전

- `itda::State<T>`가 `T`의 생성자 인자를 받습니다: `itda::State<Db> db("board.db");`
- `Response::json`에 `Json` 값이나 구조체를 넘기면 본문이 줄바꿈으로 끝납니다.

## v0.3.0 (2026-12-14)

### 올릴 때 확인할 것

- `find_package(ieum 0.2)`처럼 버전을 적었다면 `0.3`으로 바꾸세요. 가운데 숫자가 같은 버전끼리만 호환됩니다.
- SIGINT, SIGTERM을 받으면 처리 중인 요청을 최대 10초 기다린 뒤 끝냅니다(`Options::shutdown_timeout`).
- 압축 모듈을 링크하면 1 KiB 이상의 텍스트, JSON 응답을 gzip으로 보냅니다(`Limits::min_compress_size`, 0이면 끔).

### 추가

- 미들웨어 `Router::use`(경로를 정할 수 있음), CORS, 쿠키, 세션, 요청 수 제한
- 비밀번호 해시 `hash_password`, `verify_password`(TLS 모듈)
- 파일 업로드(multipart), urlencoded 폼 `Request::form`
- `"*name"` 경로, `Router::route`로 `OPTIONS` 등 다른 메서드 등록
- `Limits::max_body`, `Request::remote_address`
- 접속 로그와 Prometheus 지표(`Options::monitor`)
- 인증서 다시 읽기(`TlsContext::reload`, SIGHUP), 클라이언트의 TLS 세션 재사용
- `http::Client::with`로 요청 헤더 지정
- `write_all`에 문자열 전달
- TCP io_uring(`ITDA_IOURING`, 기본 꺼짐)

### 고침

- WebSocket: 프로토콜 위반 뒤 연결을 끝까지 닫습니다.
- multipart: 크기 한도 근처에서 본문이 잘려 도착해도 거절하지 않습니다.
- 500으로 답한 이유를 로그에 남깁니다.
- 등록할 수 없는 형태의 핸들러는 컴파일 오류가 이유를 알려 줍니다.
