## @e22m4u/js-repository-json-schema

Модуль генерации
[*JSON Schema Draft 2020-12*](https://json-schema.org/draft/2020-12/json-schema-core) для
[@e22m4u/js-repository](http://www.npmjs.com/package/@e22m4u/js-repository)

## Содержание

- [Установка](#установка)
- [Использование](#использование)
  - [Наследование моделей](#наследование-моделей)
  - [Связи (relations)](#связи-relations)
  - [Типы первичных и внешних ключей](#типы-первичных-и-внешних-ключей)
  - [Настройки схемы](#настройки-схемы)
  - [Ключи-расширения (x-js-*)](#ключи-расширения-x-js-)
- [Тесты](#тесты)
- [Лицензия](#лицензия)

## Установка

```bash
npm install @e22m4u/js-repository-json-schema
```

Модуль поддерживает ESM и CommonJS стандарты.

*ESM*

```js
import {JsonSchemaGenerator} from '@e22m4u/js-repository-json-schema';
```

*CommonJS*

```js
const {JsonSchemaGenerator} = require('@e22m4u/js-repository-json-schema');
```

## Использование

Определение простой модели и генерация *JSON-схемы*.

```js
import {DataType, DatabaseSchema} from '@e22m4u/js-repository';
import {JsonSchemaGenerator} from '@e22m4u/js-repository-json-schema';

// создание схемы баз данных, определение источника данных и модели
const dbs = new DatabaseSchema();

dbs.defineModel({
  name: 'user',
  properties: {
    firstName: {
      type: DataType.STRING,
      required: true,      // поле будет добавлено в массив "required"
    },
    age: {
      type: DataType.NUMBER,
      default: 18,         // будет добавлено поле "default"
    },
    isActive: {
      type: DataType.BOOLEAN,
      'x-js-examples': [true, false], // специфичное для Json Schema поле
    },
  },
});

// получение генератора из сервис-контейнера
const generator = dbs.getService(JsonSchemaGenerator);

// генерация JSON-схемы по названию модели
// (на данном этапе модель должна быть определена)
const schema = generator.genSchema('user');

console.log(schema);
// {
//   "type": "object",
//   "properties": {
//     "firstName": {
//       "type": "string"
//     },
//     "age": {
//       "type": "number",
//       "default": 18
//     },
//     "isActive": {
//       "type": "boolean",
//       "examples": [true, false]
//     }
//   },
//   "required": [
//     "firstName"
//   ]
// }
```

*i. Если для модели определен источник данных, то генератор автоматически
добавит первичный ключ (*id*), если он не был описан вручную.*

### Наследование моделей

При использовании свойства `base` для наследования одной модели от другой,
генератор создает «плоскую» структуру схемы. Связи и обязательные поля
базовой модели копируются непосредственно в схему дочерней модели.

```js
// базовая модель
dbs.defineModel({
  name: 'baseEntity',
  properties: {
    createdAt: {
      type: DataType.STRING,
      required: true,
    },
    status: {
      type: DataType.STRING,
      default: 'active',
    },
  },
});

// дочерняя модель
dbs.defineModel({
  name: 'user',
  base: 'baseEntity',
  properties: {
    name: DataType.STRING,
    // переопределение родительского свойства
    status: {
      type: DataType.NUMBER,
      default: 1,
    },
  },
});

const schema = generator.genSchema('user');
console.log(schema);
// {
//   "type": "object",
//   "properties": {
//     "createdAt": {
//       "type": "string"
//     },
//     "name": {
//       "type": "string"
//     },
//     "status": {
//       "type": "number",
//       "default": 1
//     }
//   },
//   "required": [
//     "createdAt"
//   ]
// }
```

### Связи (relations)

Блок `relations` в определении модели используется генератором для внедрения
внешних ключей в итоговую схему. Сами объекты связанных данных в схему
не добавляются, генерируются только поля для хранения идентификаторов.
Обработка связей зависит от их типа.

- **Belongs To**  
  В схему добавляется свойство внешнего ключа (например, `categoryId`). Если
  связь полиморфная, дополнительно внедряется строковое свойство
  дискриминатора (например, `categoryType`).

- **References Many**  
  В схему добавляется свойство с типом массив (например, `cityIds`), содержащее
  список внешних ключей.

- **Has One / Has Many**  
  Игнорируются при генерации схемы текущей модели, так как внешние ключи
  для этих типов связей хранятся на стороне целевых моделей.

Тип свойства внешнего ключа вычисляется автоматически на основе первичного
ключа целевой модели (см. раздел
[Типы первичных и внешних ключей](#типы-первичных-и-внешних-ключей)). Если тип
не удалось определить (или связь полиморфная), для свойства формируется пустая
схема `{}` без ключевого слова `type`. Если свойство для ключа явно описано
в блоке `properties`, то оно не будет перезаписано.

```js
dbs.defineModel({
  name: 'category',
  properties: {
    id: {
      type: DataType.STRING,
      primaryKey: true,
    },
  },
});

dbs.defineModel({
  name: 'article',
  relations: {
    // внедрит строковое свойство "categoryId",
    // так как id в модели category имеет тип "string"
    category: {
      type: RelationType.BELONGS_TO,
      model: 'category',
    },
    // внедрит "ownerId" (любой тип, так как связь полиморфная)
    // и "ownerType" (строка)
    owner: {
      type: RelationType.BELONGS_TO,
      polymorphic: true,
    },
  },
});

const schema = generator.genSchema('article');
console.log(schema);
// {
//   "type": "object",
//   "properties": {
//     "categoryId": {
//       "type": "string"
//     },
//     "ownerId": {},
//     "ownerType": {
//       "type": "string"
//     }
//   }
// }
```

### Типы первичных и внешних ключей

Генератор определяет тип первичного ключа (и ссылающихся на него внешних
ключей) по единым правилам:

- **Явно объявленный первичный ключ**  

   Если первичный ключ описан в `properties` (текущей или базовой модели),
   используется указанный тип как есть. Для `DataType.ANY` ключевое слово
   `type` не добавляется — в схему попадает `{}` (как для самого PK, так и для
   FK на эту модель).

- **Неявный первичный ключ**  

   Если первичный ключ не описан вручную, но у модели указан `datasource`,
   генератор добавляет поле `id` и пытается уточнить его тип у адаптера через
   `ModelDefinitionUtils.getDataTypeByPropertyName`. Поскольку `genSchema`
   работает синхронно, для этого конструкторы адаптеров должны быть заранее
   загружены через `AdapterLoader`:

   ```js
   import {JsonSchemaGenerator} from '@e22m4u/js-repository-json-schema';
   import {DataType, AdapterLoader, DatabaseSchema} from '@e22m4u/js-repository';

   const dbs = new DatabaseSchema();
   dbs.defineDatasource({name: 'memory', adapter: 'memory'});
   dbs.defineModel({
     name: 'user',
     datasource: 'memory',
     properties: {
       name: DataType.STRING,
     },
   });

   // предзагрузка конструкторов адаптеров без подключения к БД
   await dbs.getService(AdapterLoader).preloadCtorsByRegisteredDatasources();

   const generator = dbs.getService(JsonSchemaGenerator);
   const schema = generator.genSchema('user');
   // {
   //   "type": "object",
   //   "properties": {
   //     "id": {
   //       "type": "number"
   //     },
   //     "name": {
   //       "type": "string"
   //     }
   //   }
   // }
   ```

   Пользовательские адаптеры можно зарегистрировать синхронно через
   `dbs.getService(AdapterLoader).registerCtor(name, AdapterClass)`.

- **Если тип определить невозможно**  

   Если адаптер ещё не предзагружен, у адаптера `defaultPrimaryKeyType` равен
   `DataType.ANY`, либо у целевой модели нет `datasource` и явного первичного
   ключа, генератор не подставляет фиктивный тип — формируется пустая схема
   `{}`. Это же правило действует для внешних ключей полиморфных связей
   (`polymorphic: true`).

### Настройки схемы

Настройки можно задать глобально для всего экземпляра `JsonSchemaGenerator`
при его получении из сервис-контейнера, передав их вторым аргументом
(экземпляр создается автоматически).

```js
// получение генератора с глобальными опциями
const generator = dbs.getService(JsonSchemaGenerator, {
  // исключить определенные свойства
  // (например, пароли или внутренние ключи)
  excludeProperties: ['password', 'internalToken'],

  // пользовательская фабрика для генерации $ref ссылок
  // по умолчанию: modelName => ({$ref: modelName})
  refFactory: modelName => ({$ref: `#/components/schemas/${modelName}`}),
});

// схема сгенерируется с учетом глобальных настроек
const userSchema = generator.genSchema('user');
```

Глобальные опции также можно задать один раз на этапе инициализации приложения
(например, при настройке `DatabaseSchema`). Метод `useService` позволяет
закэшировать экземпляр генератора с нужными настройками.

```js
import {DatabaseSchema} from '@e22m4u/js-repository';
import {JsonSchemaGenerator} from '@e22m4u/js-repository-json-schema';

const dbs = new DatabaseSchema();

// создание и кэширование экземпляра с глобальными опциями
dbs.useService(JsonSchemaGenerator, {
  excludeProperties: ['password', 'internalToken'],
});

// получение существующего экземпляра генератора
// и создание схемы в любом месте приложения
const generator = dbs.getService(JsonSchemaGenerator);
const userSchema = generator.genSchema('user');
```

Те же опции можно передать непосредственно в метод `genSchema` вторым
аргументом. Опции, переданные в метод, имеют приоритет над глобальными
настройками конструктора и переопределяют их для конкретного вызова.

```js
// здесь глобальная опция "excludeProperties"
// переопределяется локально
const userSchema = generator.genSchema('user', {
  excludeProperties: ['internalToken'],
});
```

*i. При переопределении опции `excludeProperties` массивы не объединяются,
локальный массив полностью заменяет глобальный.*

### Ключи-расширения (x-js-*)

Для добавления специфичных ключевых слов в определении модели используется
префикс `x-js-*` (сокращение от _**J**SON **S**chema_). При генерации схемы
данный префикс будет автоматически удален, а сами ключи добавлены в итоговый
объект.

```js
dbs.defineModel({
  name: 'user',
  // расширения на уровне модели
  'x-js-title': 'User Model',
  'x-js-description': 'Схема данных пользователя',
  properties: {
    email: {
      type: DataType.STRING,
      required: true,
      // расширения на уровне свойства
      'x-js-format': 'email',
      'x-js-maxLength': 255,
    },
  },
});

const schema = generator.genSchema('user');
console.log(schema);
// {
//   "type": "object",
//   "title": "User Model",
//   "description": "Схема данных пользователя",
//   "properties": {
//     "email": {
//       "type": "string",
//       "format": "email",
//       "maxLength": 255
//     }
//   },
//   "required": [
//     "email"
//   ]
// }
```

Ключи-расширения применяются к схеме в самом конце генерации. Это означает,
что с помощью `x-js-*` можно не только добавлять новые ключевые слова,
но и принудительно переопределять сгенерированные (например, при использовании
`x-js-type` будет переопределен тип свойства).

## Тесты

```bash
npm run test
```

## Лицензия

MIT