# Команды Oxygen: Interaction

Команды модулей регистрируются как аргументы команд Core: "/oxygenc", "/oxygens" и "/oxygenop".

### Сервер - Операторы

**Перезагрузка профилей взаимодействия:** "/oxygenop store -reload-profiles"

_Доступно: консоль, игрок_

**Перезагрузка интерактивных объектов:** "/oxygenop store -reload-objects"

_Доступно: консоль, игрок_

**Сохранение изменений объектов:** "/oxygenop store -save-objects"

_Доступно: консоль, игрок_

**Создание интерактивного объекта - сущности:** "/oxygenop store -create-entity {entity id} {profile persistent id} {utility name}"

Где:

{entity id} - идентификатор сущности, можно получить с помощью команды "/oxygenc core -entity -get-id" при наведении на сущность

{profile persistent id} - уникальный идентификатор профиля взаимодействия

{utility name} - строковый идентификатор интерактивного объекта (пока не используется)

Пример: "/oxygenop interaction -create-entity 256 10 interactive_entity_1"

_Доступно: консоль, игрок_

**Удаление интерактивного объекта - сущность:** "/oxygenop store -remove-entity {entity id}"

Пример: "/oxygenop interaction -remove-entity 256"

**Создание интерактивного объекта - блок:** "/oxygenop store -create-block {block x} {block y} {block z} {dimension id} {profile persistent id} {utility name}"

Где:

{block x}, {block y}, {block z} - координаты блока

{dimension id} - идентификатор измерения (-1 - "Нижний Мир", 0 - "Верхний Мир", 1 - "Край")

{profile persistent id} - уникальный идентификатор профиля взаимодействия

{utility name} - строковый идентификатор интерактивного объекта (пока не используется)

Пример: "/oxygenop interaction -create-block 1000 64 1000 0 10 interactive_entity_1"

_Доступно: консоль, игрок_

**Удаление интерактивного объекта - блок:** "/oxygenop store -remove-block {block x} {block y} {block z} {dimension id}"

Пример: "/oxygenop interaction -remove-block 1000 64 1000 0"

Где:

{entity id} - идентификатор сущности, можно получить с помощью команды "/oxygenc core -entity -get-id" при наведении на сущность

_Доступно: консоль, игрок_

### Клиент
 

**Удалить кэшированные данные:** "/oxygenc interaction -reset-data"

Данные будут перезагружены во время повторного входа в игру.