# pandas 소프트웨어 설계

Flexible and powerful data analysis / manipulation library for Python, providing labeled data structures similar to R data.frame objects, statistical functions, and much more


### 실행과 구성

`meson.build`, `web/pandas/index.html`, `pyproject.toml`, `generate_pxi.py`, `generate_version.py`, `ci/import_pandas_check.py`, `doc/make.py`, `pandas/__init__.py`

### 모듈 연결

| 호출 또는 재노출 모듈 | 참조하는 로컬 모듈 |
|---|---|
| `pandas/__init__.py` | `pandas/core/api.py`, `pandas/core/col.py`, `pandas/core/dtypes/dtypes.py`, `pandas/tseries/api.py`, `pandas/core/computation/api.py`, `pandas/core/reshape/api.py`, `pandas/util/_print_versions.py`, `pandas/io/api.py`, `pandas/io/json/_normalize.py` |

### 코드에서 찾을 수 있는 동작

| 구현 위치 | 함수 또는 타입 |
|---|---|
| `generate_pxi.py` | `process_tempita`, `main` |
| `generate_version.py` | `write_version_info`, `main` |
| `doc/make.py` | `DocBuilder`, `main` |
| `pandas/_typing.py` | `SequenceNotStr`, `BaseBuffer`, `ReadBuffer`, `WriteBuffer`, `ReadPickleBuffer` |

### 변경 검증

관련 검사는 `pandas/tests/__init__.py`, `pandas/tests/api/__init__.py`, `pandas/tests/api/test_api.py`, `pandas/tests/api/test_types.py`, `pandas/tests/apply/__init__.py`, `pandas/tests/apply/common.py`, `pandas/tests/apply/conftest.py`에서 확인할 수 있습니다.

### 관련 프로젝트 문서

`AGENTS.md`

### 적용 문서

- `AGENTS.md` (62행)

### 구성요소 간 처리 흐름

- `pandas/core/col.py:280` · `__array_ufunc__` → {`_pretty_print_args_kwargs`, `_parse_args`, `_parse_kwargs`}
- `pandas/core/dtypes/dtypes.py:2237` · `__hash__` → {`str`}
- `pandas/util/_print_versions.py:35` · `_get_sys_info` → {`_get_commit_hash`}
- `pandas/io/json/_normalize.py:193` · `_normalize_json_ordered` → {`_normalize_json`}

### 테스트로 고정한 동작

- test_api (`pandas/tests/api/test_api.py`)
- test_api_all (`pandas/tests/api/test_api.py`)
- test_types (`pandas/tests/api/test_types.py`)
- test_deprecated_from_api_types (`pandas/tests/api/test_types.py`)

검토 기준 커밋은 `f1e5d4b5d53ce7099c39ca962c8adbd5d7755e97`입니다.
