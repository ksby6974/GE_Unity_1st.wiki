# 초기화

### Awake()
보통 컴포넌트 호출

### OnEnable()

### Start()
보통 초기화
하지만 인스턴스화할 때는 인스턴스 후에 start가 호출되니 start가 덮어쓸 가능성이 있다.
고로 이때 초기화는 awake에 한다.


# 물리
### Fixed Update()

# 게임 로직
### Update()

### Late Update()

# 삭제
### OnDisable()

### OnDestroy()