# -crawling

네이버쇼핑과 쿠팡에서 상품을 검색해 결과(상품명·가격·평점)를 MySQL `products` 테이블에 저장하는 크롤링 스크립트입니다.
스크립트 파일은 `dd (2).PY` 하나입니다.

## 동작 방식

1. DB의 `products` 테이블에서 상품코드(`code`) 목록을 읽습니다.
2. 코드마다 네이버쇼핑(`search.shopping.naver.com`)과 쿠팡(`www.coupang.com/np/search`) 검색 결과를 파싱합니다.
3. 상품명·가격·평점을 `site` 값(`naver` / `coupang`)과 함께 `products` 테이블에 `INSERT` 합니다.

## 필요한 것

- Python 3
- 패키지: `requests`, `beautifulsoup4`, `lxml`, `mysql-connector-python`, `schedule`
- MySQL DB와 아래 컬럼을 가진 `products` 테이블

  | 컬럼 | 설명 |
  | --- | --- |
  | `code` | 검색에 사용할 상품코드 |
  | `name` | 상품명 |
  | `price` | 가격(문자열) |
  | `rating` | 평점 |
  | `site` | `naver` 또는 `coupang` |

## 실행

```bash
pip install requests beautifulsoup4 lxml mysql-connector-python schedule
python "dd (2).PY"
```

## 주의사항

- **2023년 기준 HTML 셀렉터입니다.** 네이버쇼핑의 `basicList_inner__eY_mq` / `basicList_link__1MaTN` / `price_num__2WUXn` / `basicList_star__3ARtR`, 쿠팡의 `li.search-product` / `div.name` / `strong.price-value` / `span.rating-total-count` 클래스는 사이트 개편으로 이미 바뀌었거나 곧 바뀔 수 있습니다. 실행 전에 실제 페이지 구조를 확인하고 셀렉터를 맞춰 주세요. 셀렉터가 맞지 않으면 `None`에 `.text`를 호출하면서 `AttributeError`가 납니다.
- **현재 스크립트는 그냥 실행해도 아무 동작을 하지 않습니다.** `search_products()`를 호출하는 진입점(`if __name__ == "__main__":`)이 없어서, 실행하려면 직접 호출하거나 `schedule`로 주기 실행을 걸어야 합니다.
- **DB 접속 정보가 코드에 그대로 들어 있습니다** (`host='localhost'`, `user='root'`, `password='password'`, `database='mydatabase'`). 실제로 쓸 때는 환경변수나 설정 파일로 빼고, 비밀번호를 저장소에 올리지 마세요.
- 검색 결과를 읽는 테이블과 저장하는 테이블이 같은 `products` 테이블입니다. 반복 실행하면 결과가 계속 쌓이므로 중복 방지(유니크 키 등)나 별도 결과 테이블 사용을 권장합니다.
- 네이버·쿠팡의 이용약관과 `robots.txt`를 확인하고, 요청 간격을 두는 등 과도한 요청이 되지 않게 사용하세요.
