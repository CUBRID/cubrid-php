CUBRID PHP Driver
=================

[![English](https://img.shields.io/badge/language-English-orange.svg)](README.md) [![Korean](https://img.shields.io/badge/language-Korean-blue.svg)](README_KR.md)

[CUBRID](https://www.cubrid.org) 데이터베이스용 공식 PHP 확장 모듈(`cubrid_*` 함수)입니다.
CUBRID CCI 라이브러리가 포함되어 있으며(`cci-src` 서브모듈) 드라이버와 함께 빌드되므로,
클라이언트에 CUBRID를 설치할 필요가 없습니다.

11.3.0.0001 버전부터는 아래 표의 PHP 버전만 지원합니다.
PHP 7.4, 7.1, 5.6을 사용하려면 11.2 버전의 드라이버를 사용해야 합니다.

지원 플랫폼
-----------

| 플랫폼 | PHP | 패키지 |
|---|---|---|
| Linux x86_64 | 8.3, 8.4, 8.5 | `php_cubrid-<version>-src.tgz` (설치 시 빌드) |
| Windows x64 | 8.4, 8.5 (NTS, TS) | `php_cubrid-<version>-<8.4\|8.5>-<nts\|ts>-vs17-x86_64.zip` |

이 버전은 PHP 8.2 이하를 지원하지 않습니다.
패키지는 [GitHub Releases](https://github.com/CUBRID/cubrid-php/releases)에 배포되며,
각 파일마다 `.sha256` 체크섬 파일이 함께 제공됩니다.

설치
----

### PIE로 설치 (Linux, Windows)

[PIE](https://github.com/php/pie)는 확장 모듈을 다운로드하고 빌드(Linux)한 뒤 활성화합니다.
`pie`는 `sudo` 없이 실행하고, Windows에서는 `pie.exe`를 `--with-php-path=C:\path\to\php.exe`와 함께 사용합니다.
자세한 내용은 [build-guide.md](build-guide.md#4-installing-with-pie)를 참고하세요.

```
pie install cubrid/cubrid
pie install cubrid/cubrid:<version>     # 특정 버전
```

Linux에서는 확장 모듈을 소스에서 빌드하므로 컴파일러, CMake, autoconf, PHP
개발 파일(`phpize`)과 ncurses 개발 패키지가 필요합니다. 예: `dnf install gcc gcc-c++ make cmake autoconf php-devel ncurses-devel`.

### 소스 패키지로 설치 (Linux)

```
sha256sum -c php_cubrid-<version>-src.tgz.sha256
tar xzf php_cubrid-<version>-src.tgz
cd php_cubrid-<version>-src
phpize
./configure --with-php-config=/usr/bin/php-config
make
sudo make install
```

그런 다음 `php.ini`(또는 `/etc/php.d/cubrid.ini`)에 `extension=cubrid`를 추가하고 `php --ri cubrid`로 확인합니다.
네트워크에 접속할 수 없는 환경에서는 압축을 푼 패키지를 PIE로 설치할 수도 있습니다:
`pie repository:add path /path/to/php_cubrid-<version>-src` 후 `pie install cubrid/cubrid:*@dev`.

### 바이너리 패키지로 설치 (Windows)

1. PHP 버전과 스레드 안전성(`php -v`: NTS 또는 ZTS/TS)에 맞는 zip 파일의 압축을 풉니다.
2. `php_cubrid-<...>.dll`을 PHP `ext` 디렉터리에 `php_cubrid.dll`로 복사합니다.
3. `cascci.dll`을 `php.exe`와 같은 디렉터리(또는 `PATH`에 포함된 디렉터리)에 복사합니다.
4. `php.ini`에 `extension=cubrid`를 추가합니다.

Microsoft Visual C++ 2015-2022 재배포 가능 패키지(x64)가 필요합니다.

빌드
----

```
git clone --recursive https://github.com/CUBRID/cubrid-php.git
cd cubrid-php
./build.sh 84            # Linux, PHP 8.3/8.4/8.5 -> build_linux/84/modules/cubrid.so
.\build_win.ps1 84       # Windows, PHP 8.4/8.5  -> build_win\84-nts\modules\php_cubrid.dll
```

요구 사항, 테스트 및 릴리스 방법(`script/release.sh`, `script/release.ps1`)은
[build-guide.md](build-guide.md)를 참고하세요.

문서
----

- CUBRID PHP 드라이버 매뉴얼: https://www.cubrid.org/manual/ko/11.4/api/php.html
- CUBRID API: https://www.cubrid.org/manual/ko/11.4/api/index.html
- 릴리스 노트: https://github.com/CUBRID/cubrid-php/releases

라이선스
--------

드라이버와 CCI는 BSD 3-Clause License로 배포됩니다(CUBRID 데이터베이스 서버
엔진은 Apache License 2.0). 바이너리에는 OpenSSL이 포함되어 있습니다. [LICENSE](LICENSE)를 참고하세요.
