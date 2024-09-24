# 코루틴
함수 중간에 끼어들어 동작할 수 있는 함수.

### StartCoroutine(function())
코루틴 시작. 각각 별개로 작동.

### StartCoroutine("function name")
코루틴 시작. 함수명으로 검색하는 시간이 있어 성능 저하 발생.

### StopCoroutine(function())
코루틴 정지

### StopAllCoroutine
모든 코루틴 정지

(※ 해당 스크립트를 보유한 컴포넌트가 비활성화되면 함수 내 동작하던 코루틴들도 모두 정지됨.)

## 코루틴 함수 필수
이하의 yield return 항목이 필수

### yield return new WaitForSeconds(value);
value의 시간 대기 후 대기 후 이하의 문단 실행.

### yield return new WaitForSecondsRealtime(value);
value의 현실시간 대기 후 이하의 문단 실행.

### yield return null;
다음 프레임까지 대기 후 이하의 문단 실행.

