# RequireComponent
RequireComponent속성은 요구되는 컴포넌트를 종속성으로 자동으로 추가해줍니다.

RequireComponent를 사용하는 스크립트를 GameObject에 추가하면 필요한 component가 GameObject에 자동으로 추가됩니다. 

그래서 RequireComponent는 설정 오류를 방지하는데 유용합니다. 예를 들어 RequireComponent가 있는 스크립트는 Rigidbody가 항상 같은 GameObject에 추가되도록 요구할 수 있습니다. 그래서 이를 통해 자동으로 수행되므로 설정이 잘못 될 수 없습니다. 

참고로 RequireComponent는 컴포넌트가 GameObject에 추가되는 순간에만 누락된 종속성을 확인합니다.

게임 오브젝트에 새 종속성이없는 기존 구성 요소 인스턴스에는 이러한 종속성이 자동으로 추가되지 않습니다.

어떤 게임 오브젝트에 RequireComponennt(typeof(Rigidbody))가 있는 스크립트를 추가하면 자동으로 Rigidbody 컴포넌트를 추가해줍니다. Rigidbody가 필요한 GameObject에 리지드바디를 추가해놓지 않았으면 자동으로 추가해주고 에러가 생길 일을 없애줍니다.