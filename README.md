# maruio

Rust로 만드는 가볍고 빠른 S3 호환 오브젝트 스토리지입니다.
단일 바이너리로 실행하고, 웹 콘솔 UI가 내장되어 있습니다.

> 현재 프로토타입 개발 중입니다. 첫 바이너리 릴리스가 나오면 이 저장소의
> [Releases](https://github.com/dirmich/maruio-releases/releases)에서 받을 수 있습니다.

## 특징

- **단일 바이너리**: 설치 없이 실행 파일 하나로 동작
- **내장 콘솔 UI**: 브라우저에서 버킷과 객체 관리 (기본 포트 9001)
- **S3 호환 API**: SigV4 서명, 버킷·객체 CRUD, ListObjectsV2, Range (기본 포트 9000)
- **가벼운 메모리**: 유휴 메모리 50MB 이하 목표
- **일반 파일 저장**: 객체를 파일로 저장해 백업과 복구가 단순함
- **크로스 플랫폼**: Windows, macOS, Linux × x86_64, arm64

## 다운로드

플랫폼에 맞는 파일을 [Releases](https://github.com/dirmich/maruio-releases/releases)에서 받으세요.

| OS | CPU | 파일 |
|---|---|---|
| Windows | x86_64 | `maruio-<버전>-windows-x86_64.zip` |
| Windows | arm64 | `maruio-<버전>-windows-arm64.zip` |
| macOS | Apple Silicon | `maruio-<버전>-macos-arm64.tar.gz` |
| macOS | Intel | `maruio-<버전>-macos-x86_64.tar.gz` |
| Linux | x86_64 | `maruio-<버전>-linux-x86_64.tar.gz` |
| Linux | arm64 | `maruio-<버전>-linux-arm64.tar.gz` |

각 릴리스에는 SHA-256 체크섬 파일이 함께 올라갑니다.

## 실행

```bash
# 데이터 폴더와 루트 계정을 지정해 실행
MARUIO_ROOT_USER=admin MARUIO_ROOT_PASSWORD=<비밀번호> ./maruio serve --data-dir ./data
```

- S3 API: `http://localhost:9000`
- 콘솔 UI: `http://localhost:9001`

S3 클라이언트(aws-cli, rclone, boto3 등)는 엔드포인트를 `http://localhost:9000`으로,
액세스 키와 시크릿 키를 루트 계정으로 설정하면 됩니다.

## 상태

프로토타입 단계입니다. presigned URL, 멀티파트 업로드, 다중 노드 구성은
아직 포함되지 않았습니다. 운영 데이터는 백업을 함께 유지하세요.

## 라이선스

Apache-2.0. 자세한 내용은 [LICENSE](LICENSE)를 확인하세요.

---

# maruio (English)

A lightweight, fast S3-compatible object storage server written in Rust.
Single binary with a built-in web console UI.

> Currently in prototype development. The first binary release will be
> available from [Releases](https://github.com/dirmich/maruio-releases/releases).

- Single binary, no installation
- Built-in console UI on port 9001, S3 API on port 9000
- SigV4 signing, bucket/object CRUD, ListObjectsV2, Range requests
- Idle memory target under 50MB
- Objects stored as plain files for simple backup and recovery
- Windows, macOS, Linux × x86_64 and arm64

Licensed under Apache-2.0.
