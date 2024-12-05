Class diagram이지만 GameObject 위주로 정리하려고 합니다.

private으로 정의된 field와 초기화/할당만을 위해 public으로 설정한 field는 생략합니다.

상속을 지양하기로 했으므로 화살표의 종류는 ‘상호작용’의 ←와 ‘가지고 있음’의 <|-, '인터페이스 구현'은 ..|>으로 통일하겠습니다.

<플레이어 이동 & 적 상호작용>
```mermaid
classDiagram

%% 플레이어 관련 클래스
class Player_Object
class PlayerMovement {
    - HandleInput()
    - ControlSpeed()
    - MovePlayer()
    - Jump()
    - GroundCheck()
    - HandleDrag()
}
class PlayerController {
    - HandleButtonInput()
    - HandleWheelInput()
    - UpdateEnergy()
    - Fire()
    - Reload()
    - Reshootable()
    - TargetGravity()
    - ReTargetable()
    - GlobalGravity()
    - CheckInteractive()
    + OnHit()    
    + GetHPRatio()
    + GetEnergyRatio()

}
class PlayerCamera_Object
class MainCamera
class GunMovement {
    - StopMovementSway()
    - HideGunOnReload()
    - HideGunOnSkill()
}

Player_Object <|-- PlayerController
Player_Object <|-- PlayerMovement
Player_Object <|-- PlayerCamera_Object
PlayerMovement <-- Input
PlayerMovement --> PlayerCamera_Object : rotate
PlayerCamera_Object <|-- MainCamera
PlayerCamera_Object <|-- Gun_Object
Gun_Object <|-- GunMovement

%% 적 관련 클래스
class IEnemy {
    <<interface>>
    +EnemyState State    
    + OnDeath() void
}

class IAttackReceiver {
    <<interface>>
    + OnHit() void
}

class ISkillReceiver {
    <<interface>>
    + ReceiveSkill()
}

class ISurveilStrategy {
    <<interface>>
    +Class LinearSurveil
    +Class CircularSurveil
    +Class RectangularSurveil
    +Class CylindricalConverter
}

class IInteractable {
    <<interface>>
    + Interactive()
}

class IDoor {
    <<interface>>
    + Open()
    + Close()
}

class WalkingEnemy_Object
class WalkingEnemy {
    - BeforeWander()
    - Wander()
    - SetRandomInterval
    - SetRandomDirection()
    - Chase()
    - Attack()
    + AttackHitCheck()
    - SetAttackSuccess
    - Follow()
}
class FlyingEnemy_Object
class FlyingEnemy {
    - BeforeWander()
    - Wander()
    - SetRandomInterval()
    - SetRandomDirection()
    - RandomDirection()
    - DetectPlayer()
    - ChargeAndFire()
    - FireProjectile()
    - ChasePlayer()
}
class TurretEnemy_Object
class TurretEnemy {
    - BeforeSurveil()
    - Surveil()
    - IsPlayerDetected()
    - DetectPlayer()
    - ChargeAndFire()
    - ReChargable()
    - FireProjectile()
    - Look()
    - LookHorizontal()
    - LookVertical()
    + SetSurveilStrategy()
}
class Projectile_Object
class Projectile

WalkingEnemy_Object <|-- WalkingEnemy
FlyingEnemy_Object <|-- FlyingEnemy
TurretEnemy_Object <|-- TurretEnemy
TurretEnemy_Object <|-- Projectile_Object
FlyingEnemy_Object <|-- Projectile_Object
Projectile_Object <|-- Projectile

WalkingEnemy ..|> IEnemy : implements
FlyingEnemy ..|> IEnemy : implements
TurretEnemy ..|> IEnemy : implements

WalkingEnemy ..|> IAttackReceiver : implements
FlyingEnemy ..|> IAttackReceiver : implements

FlyingEnemy ..|> ISkillReceiver : implements
TurretEnemy ..|> ISkillReceiver : implements

TurretEnemy <--> ISurveilStrategy

WalkingEnemy_Object <--> Player_Object : attack
FlyingEnemy_Object <--> Player_Object : attack
TurretEnemy_Object <--> Player_Object : attack

%% 스포너 관련 클래스
class Spawner_Object
class Spawner
class DelayedSpawner {
    + SetTimer()
}

class DistanceSpawner
class IEnemyFactory {
    <<interface>>
    + SpawnEnemy()
}

Spawner_Object <|-- Spawner
Spawner_Object <|-- DelayedSpawner
Spawner_Object <|-- DistanceSpawner

Spawner ..|> IEnemyFactory : implements
DelayedSpawner ..|> IEnemyFactory : implements
DistanceSpawner ..|> IEnemyFactory : implements

Spawner_Object --|> WalkingEnemy_Object : spawn
Spawner_Object --|> FlyingEnemy_Object : spawn
Spawner_Object --|> TurretEnemy_Object : spawn

%% 상호작용 관련 클래스
class DoorLever
class CoreController {
    + RestoreCore()
}

DoorLever ..|> IInteractable : implements
CoreController ..|> IInteractable : implements
CoreInteraction ..|> IInteractable : implements

%% 문 관련 클래스
class Door_Vert
class Door_2
class Door_Boss

Door_Vert ..|> IDoor : implements
Door_2 ..|> IDoor : implements
Door_Boss ..|> IDoor : implements

```