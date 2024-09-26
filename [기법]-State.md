객체들의 부모로 State를 선언.

해당 State에서 GameStart, Pause, OnEnable, Disable, Stop 등 공통된 상태를 통제한다.

자식이 고유함수를 사용하는 경우 부모의 함수를 실행하는 base.OnEnable 등을 이용.