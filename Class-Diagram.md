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

class PlayerMovement {
    -HandleInput()
    -SpeedControl()
    -MovePlayer()
    -Jump()
}

class PlayerController {
    +OnHit()
}

class WalkingEnemy
class TurretEnemy
class FlyingEnemy

class IEnemy {
    <<interface>>
    + EnemyState State
    + OnHit() void
    + OnDeath() void
}

class Spawner_Object

class Spawner
class DelayedSpawner
class DistanceSpawner
class IEnemyFactory {
    <<interface>>
    + SpawnEnemy()
}

class MainCamera
class PlayerCamera_Object



%% 플레이어
Player_Object <|-- PlayerController
Player_Object <|-- PlayerMovement
Player_Object <|-- PlayerCamera_Object

%% 적
WalkingEnemy_Object <|-- WalkingEnemy
FlyingEnemy_Object <|-- FlyingEnemy
TurretEnemy_Object <|-- TurretEnemy

WalkingEnemy ..|> IEnemy : implements
FlyingEnemy ..|> IEnemy : implements
TurretEnemy ..|> IEnemy : implements


%% 스포너와 적 생성
Spawner_Object --|> WalkingEnemy_Object : spawn
Spawner_Object --|> FlyingEnemy_Object : spawn
Spawner_Object --|> TurretEnemy_Object : spawn

%% 공격 관계
WalkingEnemy_Object --> PlayerController : attack
FlyingEnemy_Object --> PlayerController : attack
TurretEnemy_Object --> PlayerController : attack

%% 기타
PlayerMovement <-- Input
PlayerMovement --> PlayerCamera_Object : rotate
PlayerCamera_Object <|-- MainCamera

Spawner_Object <|-- Spawner
Spawner_Object <|-- DelayedSpawner
Spawner_Object <|-- DistanceSpawner

Spawner ..|> IEnemyFactory : implements
DelayedSpawner ..|> IEnemyFactory : implements
DistanceSpawner ..|> IEnemyFactory : implements




```