### 관리자 페이지 전체 기능
````
- 로그인/로그아웃
- 사용자 연령대별 비율 그래프
- 사용자 가입경로 비율 리스트
- 게시글 상단 고정 / 고정 해제
- 게시글 영구삭제
````

## Pre. 인프라 
end-point (/admin/**) 를 nginx 포워딩 설정에 추가하였습니다.

## Part1. 로그인
> 세션 방식 사용 : 오직 관리자만 로그인할 수 있기 때문에 서버의 세션메모리 용량에 크게 신경쓰지 않아도 되고, 구현하기 편리함.  
> 구현 방식 : jsessionid를 쿠키에 담아서 요청 -> 세션 검증 -> 인가 완료
### spring interceptor를 활용한 리다이렉트 처리
관리자가 로그인 없이 로그인이 필요한 페이지로 접속 시, 로그인 화면으로 리다이렉트 시키고, 로그인 성공 후, 기존에 접속하려 했던 페이지로 리다이렉트 시켜줍니다.
```
override fun preHandle(request: HttpServletRequest, response: HttpServletResponse, handler: Any): Boolean {
        val requestURI = request.requestURI
        val session = request.getSession(false)
        if (session?.getAttribute(SessionConst.LOGINUSER) == null) {
            response.sendRedirect("/admin?redirectURI=$requestURI")
            return false
        }
        return true
}
```
1. controller가 호출되기 전에 preHandle 함수에서 세션이 존재하지 않는 경우, **요청 uri**를 쿼리스트링에 담아서 로그인 페이지로 리다이렉트 시킵니다.  
2. 로그인이 성공하면 세션을 생성하고, **요청 uri** 로 리다이렉트 시킵니다. (PRG패턴)  
++ 세션 만료시간은 default 값인 30분으로 설정되있습니다.  

## Part2. 사용자 통계
> 구현 기능 : 사용자 연령대 그래프, 사용자 가입경로 비율 리스트  
### 사용자 연령대 그래프
20대 미만, 20대, ... , 60대 연령대에 대해서 각각의 사용자 비율을 구합니다.  

👉 연령대를 20대 미만, 20대 ,... 순으로 정렬해야 했기 때문에, user테이블의 컬럼만으로 정렬할 수 없었습니다. 따라서, 조회결과 리스트를 가공하는 메소드를 작성하였습니다.

````
        val rateList = queryResult.map { r -> getRate(total, r.count) }
        val ageList = queryResult.map { r -> r.age }

        val result = mutableListOf<Double>()
        for (i in Age.values()){   // 연령대가 정렬되어 있는 enum class
            if (i in ageList){
                for (j in queryResult.indices){
                    if (queryResult[j].age == i){
                        result.add(rateList[j])
                    }
                }
            } else {
                result.add(0.00)
            }
        }
````  
위의 코드에서 queryResult는 쿼리 조회 결과입니다. queryResult에서 연령과 비율을 각각 리스트로 분리한 다음, 정렬되어 있는 Age enum class를 기준으로 반복문을 돌면서 정렬을 합니다. 만약, 조회한 리스트에 해당 age가 없다면 비율을 0으로 설정합니다. 존재한다면, rateList 안에 있는 해당 age의 비율을 결과값에 추가합니다.   
<img width="792" alt="스크린샷 2023-04-27 오전 12 29 54" src="https://user-images.githubusercontent.com/80155336/234625625-2b8fa164-6ea4-4790-80ee-ab8266c772aa.png">

 
## Part3. 게시글 고정 / 영구삭제
> 구현 기능 : 게시글 조건별 검색, 게시글 고정/고정해제, 게시글 영구삭제
### 게시글 검색 
게시글 제목, 게시글 내용, 게시글 작성자 중 하나를 선택하여 키워드와 함께 검색하는 기능을 구현하였습니다. 동적 쿼리 작성을 위해서 querydsl을 사용하였습니다.

### 게시글 목록 페이징 처리
Thymeleaf에 서 페이지 번호 버튼을 동적으로 생성하였습니다.
페이지 번호버튼은 5개 단위로 구성되며, 이전 과 다음 버튼이 존재합니다.
이전 과 다음 버튼은 다음페이지가 존재하거나 이전페이지가 존재하는 경우에만 생성됩니다.
예시)  
<img width="851" alt="스크린샷 2023-04-27 오전 12 52 14" src="https://user-images.githubusercontent.com/80155336/234631706-6f201386-6bb8-4bb4-940f-0064a2d2e68d.png">
