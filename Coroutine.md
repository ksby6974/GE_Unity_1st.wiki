# 코루틴
함수 중간에 끼어들어 동작할 수 있는 함수.

### StartCoroutine(function())
코루틴 시작. 각각 별개로 작동.

### StartCoroutine("function name")
코루틴 시작. 함수명으로 검색하는 시간이 있어 성능 저하 발생.

## 코루틴 함수 필수
이하의 yield return 항목이 필수

### yield return new WaitForSeconds(value);
value의 시간 대기 후 대기 후 이하의 문단 실행.

### yield return new WaitForSecondsRealtime(value);
value의 현실시간 대기 후 이하의 문단 실행.

### yield return null;
다음 프레임까지 대기 후 이하의 문단 실행.

