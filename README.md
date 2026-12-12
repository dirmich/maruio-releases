# maruio

Rust로 만드는 S3 호환 오브젝트 스토리지 프로토타입입니다. 단일 바이너리에 한국어 웹 콘솔이 내장되어 있습니다.

> **운영에 사용하지 마세요.** 요청과 객체 전체를 메모리에 적재하며 TLS와 복구 도구가 없습니다. 신뢰할 수 없는 네트워크에 직접 노출하지 마세요.

소스 저장소는 비공개이며, 이 저장소는 바이너리와 공개 설명을 제공합니다.

## 특징

- **단일 바이너리**: 설치 없이 실행 파일 하나로 동작
- **내장 콘솔 UI**: 브라우저에서 버킷과 객체 관리 (기본 포트 9001)
- **S3 호환 API**: SigV4 서명, 버킷·객체 CRUD, ListObjectsV2, Range (기본 포트 9000)
- **가벼운 메모리**: 유휴 메모리 50MB 이하 목표
- **일반 파일 저장**: 객체 파일과 SQLite 메타데이터 사용. 자동 복구 기능은 미구현
- **크로스 플랫폼**: Windows, macOS, Linux × x86_64, arm64

## 다운로드

버전 **0.1.4**의 플랫폼별 파일을 내려받고 [SHA256SUMS](https://github.com/dirmich/maruio-releases/releases/download/v0.1.4/SHA256SUMS)와 비교하세요.

| OS | CPU | 파일 |
|---|---|---|
| Windows | x86_64 | [maruio-0.1.4-windows-x86_64.zip](https://github.com/dirmich/maruio-releases/releases/download/v0.1.4/maruio-0.1.4-windows-x86_64.zip) |
| Windows | arm64 | [maruio-0.1.4-windows-arm64.zip](https://github.com/dirmich/maruio-releases/releases/download/v0.1.4/maruio-0.1.4-windows-arm64.zip) |
| macOS | Apple Silicon | [maruio-0.1.4-macos-arm64.tar.gz](https://github.com/dirmich/maruio-releases/releases/download/v0.1.4/maruio-0.1.4-macos-arm64.tar.gz) |
| macOS | Intel | [maruio-0.1.4-macos-x86_64.tar.gz](https://github.com/dirmich/maruio-releases/releases/download/v0.1.4/maruio-0.1.4-macos-x86_64.tar.gz) |
| Linux | x86_64 | [maruio-0.1.4-linux-x86_64.tar.gz](https://github.com/dirmich/maruio-releases/releases/download/v0.1.4/maruio-0.1.4-linux-x86_64.tar.gz) |
| Linux | arm64 | [maruio-0.1.4-linux-aarch64.tar.gz](https://github.com/dirmich/maruio-releases/releases/download/v0.1.4/maruio-0.1.4-linux-aarch64.tar.gz) |

압축을 풀어 실행하세요. macOS 바이너리는 공증되지 않았고 Windows 바이너리는 코드 서명되지 않았습니다.

## 실행

압축을 푼 뒤 환경변수에 루트 계정을 설정하고 `./maruio serve --data-dir ./data`를 실행합니다. Windows에서는 `maruio.exe`를 사용합니다. 실제 비밀값을 셸 이력이나 공유 파일에 남기지 마세요.

```sh
export MARUIO_ROOT_USER='<액세스 키>'
export MARUIO_ROOT_PASSWORD='<비밀 키>'
./maruio serve --data-dir ./data
```

PowerShell에서는 `$env:MARUIO_ROOT_USER`와 `$env:MARUIO_ROOT_PASSWORD`를 설정합니다.

- S3 API: `http://localhost:9000`
- 콘솔 UI: `http://localhost:9001`

S3 클라이언트는 path-style 주소와 SigV4 헤더 서명을 사용해야 합니다. AWS CLI, rclone, boto3 등과의 호환성은 아직 검증하지 않았습니다.

curl을 이용한 버킷 목록 조회 예시입니다. `--user`의 값은 실행 중 로컬 프로세스 목록에 노출될 수 있으므로 신뢰할 수 있는 로컬 환경에서만 사용하세요.

```sh
EMPTY_SHA256=$(printf '' | shasum -a 256 | cut -d ' ' -f1)
curl --aws-sigv4 'aws:amz:us-east-1:s3' \
  --user "$MARUIO_ROOT_USER:$MARUIO_ROOT_PASSWORD" \
  -H "x-amz-content-sha256: $EMPTY_SHA256" \
  http://127.0.0.1:9000/
```

## 상태

presigned URL, 멀티파트, 스트리밍 서명, 객체 버전 관리, 서비스별 권한과 복구 도구는 미구현입니다. 강제 종료 복구와 Windows·Linux 실행도 미검증입니다.

## 라이선스

Apache-2.0. 자세한 내용은 [LICENSE](LICENSE)를 확인하세요.

---

# maruio (English)

An experimental, single-binary S3-compatible object storage server with a built-in Korean web console. The source repository is private; this repository distributes binaries.

**Not for production:** requests and objects are buffered in memory; TLS, recovery tooling, granular permissions, presigned URLs and multipart uploads are unavailable. Client compatibility remains unverified.

Download version 0.1.4 from the table above or [Releases](https://github.com/dirmich/maruio-releases/releases).

- Single binary, no installation
- Built-in console UI on port 9001, S3 API on port 9000
- SigV4 signing, bucket/object CRUD, ListObjectsV2, Range requests
- Idle memory target under 50MB
- Objects stored as plain files with SQLite metadata; recovery tooling is not yet available
- Windows, macOS, Linux × x86_64 and arm64

Licensed under Apache-2.0.
