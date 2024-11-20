## Design Principle
### single responsibility principle
- 클래스를 기능에 따라 구분한다는 개념을 스크립트에 적용하여, 기능을 기준으로 스크립트를 나누는 대신 하나의 GameObject에 다수의 스크립트를 할당하도록 함
<img width="233" alt="image" src="https://github.com/user-attachments/assets/793088d3-0e90-4ce1-8df3-119c22feaa43">

(Player prefab; 움직임을 구현한 PlayerMovement 스크립트와 공격/스킬 사용 등을 구현한 PlayerController 스크립트가 구분됨)
### dependency inversion principle
<img width="426" alt="image" src="https://github.com/user-attachments/assets/59ef2aa9-438d-4824-baca-86821207a519">
<img width="151" alt="image" src="https://github.com/user-attachments/assets/dafed4b2-b054-4bfc-9036-2ecd9d36802c">

- 적 피격 등과 관련된 (적 전 종류에 적용되는 범용적인) 코드를 IEnemy 인터페이스로 옮겨 플레이어의 행동을 구현한 스크립트에서 IEnemy만을 대상으로 둘 수 있게 함 
- 추후 기존의 코드를 수정하지 않고도 적의 종류를 추가할 수 있을 것으로 기대됨
## Design Pattern
### singleton
- GameManager, UIManager
<img width="350" alt="image" src="https://github.com/user-attachments/assets/ddcbcefb-d71e-4838-ab19-8ffd6e2aec16">
<img width="311" alt="image" src="https://github.com/user-attachments/assets/a079b5c2-2d76-4e18-aa3a-984df97bc84a">

- static field Instance를 read-only property로 두어 구현 (수업에서 다룬 것과 달리 getInstance() 메소드를 사용하지 않음)
- MonoBehaviour 클래스이므로 gameObject 없이는 instance 생성이 불가능함 -> 구현도 constructor 대신 Awake()를 사용하도록 하고, 이미 Instance가 존재한다면 gameObject를 파괴
### factory
<img width="229" alt="image" src="https://github.com/user-attachments/assets/324f5427-61d4-4a72-befa-3032d5abe6f5">
<img width="527" alt="image" src="https://github.com/user-attachments/assets/78f4b239-bc20-4e72-987d-72eff37c6b6c">
<img width="529" alt="image" src="https://github.com/user-attachments/assets/3241275b-c727-4c64-adbb-025821b72183">
<img width="591" alt="image" src="https://github.com/user-attachments/assets/227c442b-d487-4680-9fc3-84477069d75b">

- 적을 생성하는 IEnemyFactory 인터페이스를 구현함 (기존 Spawner 스크립트를 이에 맞추어 수정함)
- IEnemyFactory를 implement하는 구체적인 class의 구현은 적 생성 조건(플레이어의 위치 참조/타이머 설정 등)에 따라 구분함
- interface에서 정의된 메소드 SpawnEnemy()뿐 아니라 FixedUpdate() 등의 함수도 적 생성 과정에 관여함
- new() 대신 Instantiate()를 사용하기에 적 생성 메소드는 반환형이 void로 정의됨 (interface에서 생성물의 종류를 강제하지 못함)
- IEnemyFactory의 기능은 적의 종류에 의존하지 않으므로 생성할 적 프리팹을 [SerializeField]로 두어 설정함 (MonoBehaviour의 instance는 gameObject 없이 생성할 수 없음!)
- Prefab은 class와 달리 interface와 같은 역할을 수행하는 것이 없으므로, Enemy tag를 달아 적을 구분하고 IEnemy interface를 상속하는 스크립트를 가진다 가정 (코드에서 강제하지는 않음)
- 추후 기존의 코드를 수정하지 않고도 적의 종류를 추가할 수 있을 것으로 기대됨

### strategy
- ISurveilStrategy
<img width="311" alt="image" src="https://github.com/user-attachments/assets/59fec071-b3ef-4e67-b15e-2103d864472a">

- turretEnemy의 전방 감시 패턴의 경로를 저장 (_surveilStrategy 필드)
- Route(): 시간 x를 받아, 바라보아야 할 경로 위의 점을 반환 (원기둥 좌표계의 2차원 벡터로)
- SetScale(): 경로의 가로/세로 크기를 설정
- 현재 선형/사각형/원형의 3종류가 존재
- 패턴의 전환이 간단함
- 추후 경로를 추가한다면 기존 코드의 수정 없이 구현이 가능할 것으로 보임