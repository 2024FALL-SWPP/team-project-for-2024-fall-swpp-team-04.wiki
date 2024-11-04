Class diagram이지만 GameObject 위주로 정리하려고 합니다.

private으로 정의된 field와 초기화/할당만을 위해 public으로 설정한 field는 생략합니다.

상속을 지양하기로 했으므로 화살표의 종류는 ‘상호작용’의 ←와 ‘가지고 있음’의 <|-로 통일하겠습니다.

<플레이어 이동 & 적 상호작용>
```mermaid
classDiagram
class Player_Object
class WalkingEnemy_Object
class FlyingEnemy_Object
class TurretEnemy_Object
class PlayerMovement
    PlayerMovement : -HandleInput()
    PlayerMovement : -SpeedControl()
    PlayerMovement : -MovePlayer()
    PlayerMovement : -Jump()
class PlayerController
    PlayerController : +OnHit()
    PlayerController : +PlayerMovement
		
class EnemyController
    EnemyController: +int health
    EnemyController : +OnHit()
		
%%class GameManager
		
class Spawner_Object
		
Player_Object <|-- PlayerController
Player_Object <|-- PlayerMovement
Player_Object<|-- MainCamera
WalkingEnemy_Object<|--EnemyController
FlyingEnemy_Object<|--EnemyController
TurretEnemy_Object<|--EnemyController
Player_Object<|--PlayerCamera_Object


WalkingEnemy_Object<--Spawner_Object: spawn
FlyingEnemy_Object<--Spawner_Object: spawn
TurretEnemy_Object<--Spawner_Object: spawn
WalkingEnemy_Object<-->PlayerController: attack
FlyingEnemy_Object<-->PlayerController: attack
TurretEnemy_Object<-->PlayerController: attack
PlayerMovement<--Input
PlayerMovement-->PlayerCamera_Object: rotate
```