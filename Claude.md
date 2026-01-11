# EspoCRM Architecture & Plugin Development Guide

> **Claude Code Project Brief** - A comprehensive guide to extending EspoCRM with custom functionality through its plugin and extension mechanisms.

## Table of Contents

1. [Overview](#overview)
2. [Project Structure](#project-structure)
3. [Module System](#module-system)
4. [Dependency Injection & Binding](#dependency-injection--binding)
5. [Hook System](#hook-system)
6. [Record Hooks (Modern)](#record-hooks-modern)
7. [Controllers & API](#controllers--api)
8. [Entity & Field System](#entity--field-system)
9. [Metadata Extension](#metadata-extension)
10. [ACL & Access Control](#acl--access-control)
11. [Select & Query Builders](#select--query-builders)
12. [Formula Functions](#formula-functions)
13. [Field Validators](#field-validators)
14. [Jobs & Scheduled Tasks](#jobs--scheduled-tasks)
15. [Cleanup Jobs](#cleanup-jobs)
16. [Console Commands](#console-commands)
17. [Entry Points](#entry-points)
18. [Template Helpers](#template-helpers)
19. [Webhooks](#webhooks)
20. [Custom Directory Structure](#custom-directory-structure)
21. [Quick Reference](#quick-reference)

---

## Overview

EspoCRM is an open-source CRM platform with a modern PHP backend (PHP 8.3-8.5) and a single-page JavaScript frontend. The application follows SOLID principles, uses dependency injection, interfaces, and static typing throughout.

**Architecture:**
- **Backend**: REST API written in PHP
- **Frontend**: Single-page application (SPA)
- **Database**: MySQL 8.0+, MariaDB 10.3+, or PostgreSQL 15+
- **ORM**: Custom Entity-Relationship ORM

**Extension Points Hierarchy:**
```
Custom (highest priority)
    └── Modules (extensions)
        └── Core (default implementation)
```

---

## Project Structure

```
application/
├── Espo/
│   ├── Binding.php              # Main DI bindings
│   ├── Classes/                 # Implementation classes
│   │   ├── Acl/                 # ACL implementations
│   │   ├── Cleanup/             # Cleanup jobs
│   │   ├── ConsoleCommands/     # CLI commands
│   │   ├── FieldProcessing/     # Field loaders/savers
│   │   ├── FieldSanitizers/     # Field sanitization
│   │   ├── FieldValidators/     # Validation rules
│   │   ├── Jobs/                # Scheduled jobs
│   │   ├── MassAction/          # Mass action handlers
│   │   ├── RecordHooks/         # Modern record hooks
│   │   ├── Select/              # Query customization
│   │   └── TemplateHelpers/     # Template functions
│   ├── Controllers/             # API controllers
│   ├── Core/                    # Core framework
│   │   ├── Acl/                 # ACL framework
│   │   ├── Api/                 # API framework
│   │   ├── Binding/             # DI container
│   │   ├── Cleanup/             # Cleanup framework
│   │   ├── Console/             # CLI framework
│   │   ├── Formula/             # Formula engine
│   │   ├── Hook/                # Hook interfaces
│   │   ├── Job/                 # Job scheduling
│   │   ├── ORM/                 # Object-relational mapping
│   │   ├── Record/              # Record service layer
│   │   ├── Select/              # Query builder
│   │   └── ...
│   ├── Entities/                # Entity definitions
│   ├── Hooks/                   # Legacy hooks
│   ├── Modules/                 # Built-in modules
│   │   └── Crm/                 # CRM module
│   ├── Resources/               # Configuration
│   │   ├── metadata/            # JSON metadata
│   │   ├── routes.json          # API routes
│   │   ├── i18n/                # Translations
│   │   └── layouts/             # UI layouts
│   ├── Services/                # Business logic services
│   └── Tools/                   # Feature tools
│       └── */Api/               # Modern API actions
│
├── Espo/Custom/                 # Custom extensions (your code)
│   ├── Binding.php
│   ├── Classes/
│   ├── Controllers/
│   ├── Entities/
│   ├── Hooks/
│   ├── Resources/
│   └── Services/
│
└── Espo/Modules/{ModuleName}/   # Extension modules
    ├── Binding.php
    ├── Classes/
    ├── Controllers/
    ├── Entities/
    ├── Hooks/
    ├── Resources/
    └── Services/
```

---

## Module System

Modules are self-contained packages that extend EspoCRM. Each module can contain its own entities, controllers, services, hooks, and metadata.

**Module Location:** `application/Espo/Modules/{ModuleName}/`

**Module Structure:**
```
Modules/{ModuleName}/
├── Binding.php              # DI configuration
├── Classes/                 # Implementations
├── Controllers/             # API endpoints
├── Entities/                # Entity classes
├── EntryPoints/             # Custom entry points
├── Hooks/                   # Entity hooks
├── Jobs/                    # Scheduled jobs
├── Services/                # Business services
├── Tools/                   # Feature tools
└── Resources/
    ├── metadata/            # Module metadata
    │   ├── entityDefs/
    │   ├── scopes/
    │   ├── clientDefs/
    │   └── ...
    ├── routes.json          # Custom routes
    └── i18n/                # Translations
```

**Example Module Binding** (`Modules/Crm/Binding.php`):
```php
namespace Espo\Modules\Crm;

use Espo\Core\Binding\Binder;
use Espo\Core\Binding\BindingProcessor;

class Binding implements BindingProcessor
{
    public function process(Binder $binder): void
    {
        $binder->bindImplementation(
            SomeInterface::class,
            SomeImplementation::class
        );
    }
}
```

---

## Dependency Injection & Binding

EspoCRM uses a robust dependency injection container. Custom bindings can be defined in module or custom `Binding.php` files.

**Main Binding File:** `application/Espo/Binding.php`

**Binding Methods:**

```php
use Espo\Core\Binding\Binder;
use Espo\Core\Binding\BindingProcessor;

class Binding implements BindingProcessor
{
    public function process(Binder $binder): void
    {
        // Bind interface to implementation
        $binder->bindImplementation(
            InterfaceClass::class,
            ImplementationClass::class
        );

        // Bind to container service
        $binder->bindService(
            InterfaceClass::class,
            'serviceName'
        );

        // Bind using factory
        $binder->bindFactory(
            InterfaceClass::class,
            FactoryClass::class
        );

        // Bind with callback
        $binder->bindCallback(
            InterfaceClass::class,
            fn() => new SomeClass()
        );

        // Context-specific binding
        $binder
            ->for(TargetClass::class)
            ->bindImplementation(
                InterfaceClass::class,
                SpecificImplementation::class
            );
    }
}
```

**Custom Binding Locations:**
- `Espo\Custom\Binding` - Application-level customizations
- `Espo\Modules\{ModuleName}\Binding` - Module-specific bindings

---

## Hook System

Hooks intercept entity lifecycle events. Two systems exist: legacy hooks and modern record hooks.

### Legacy Hooks

**Location:** `application/Espo/Hooks/{EntityType}/{HookName}.php`

**Hook Methods:**
- `beforeSave(Entity $entity, array $options)` - Before entity save
- `afterSave(Entity $entity, array $options)` - After entity save
- `beforeRemove(Entity $entity, array $options)` - Before deletion
- `afterRemove(Entity $entity, array $options)` - After deletion
- `afterRelate(Entity $entity, string $link, Entity $foreignEntity, array $options)`
- `afterUnrelate(Entity $entity, string $link, Entity $foreignEntity, array $options)`
- `afterMassRelate(Entity $entity, string $link, array $options)`

**Hook Priority:**
```php
class MyHook
{
    public static int $order = 9; // Lower = earlier execution

    public function beforeSave(Entity $entity, array $options): void
    {
        // Your logic
    }
}
```

**Hook Locations (in order of loading):**
1. `Espo\Custom\Hooks\{EntityType}\{HookName}`
2. `Espo\Modules\{ModuleName}\Hooks\{EntityType}\{HookName}`
3. `Espo\Hooks\{EntityType}\{HookName}`
4. `Espo\Hooks\Common\{HookName}` (all entities)

**Example:**
```php
// application/Espo/Custom/Hooks/Contact/MyHook.php
namespace Espo\Custom\Hooks\Contact;

use Espo\ORM\Entity;

class MyHook
{
    public static int $order = 5;

    public function beforeSave(Entity $entity, array $options): void
    {
        if ($entity->isNew()) {
            $entity->set('description', 'Created via hook');
        }
    }
}
```

---

## Record Hooks (Modern)

Modern record hooks provide typed interfaces for entity operations.

**Location:** `application/Espo/Core/Record/Hook/`

**Available Interfaces:**

| Interface | Method | When Called |
|-----------|--------|-------------|
| `SaveHook` | `save(Entity, SaveHookData)` | Create or update |
| `CreateHook` | `create(Entity, CreateHookData)` | Create only |
| `UpdateHook` | `update(Entity, UpdateHookData)` | Update only |
| `DeleteHook` | `delete(Entity, DeleteHookData)` | Delete |
| `ReadHook` | `read(Entity, ReadHookData)` | Read |
| `LinkHook` | `link(Entity, string $link, Entity $foreign)` | Link creation |
| `UnlinkHook` | `unlink(Entity, string $link, Entity $foreign)` | Link removal |

**Implementation Location:** `application/Espo/Classes/RecordHooks/{EntityType}/`

**Example:**
```php
// application/Espo/Custom/Classes/RecordHooks/Contact/AfterCreate.php
namespace Espo\Custom\Classes\RecordHooks\Contact;

use Espo\Core\Record\Hook\CreateHook;
use Espo\Core\Record\CreateParams;
use Espo\ORM\Entity;

class AfterCreate implements CreateHook
{
    public function __construct(
        private SomeService $service
    ) {}

    public function create(Entity $entity, CreateParams $params): void
    {
        $this->service->doSomething($entity);
    }
}
```

**Registration in Metadata** (`recordDefs/{EntityType}.json`):
```json
{
    "createHooks": [
        "Espo\\Custom\\Classes\\RecordHooks\\Contact\\AfterCreate"
    ],
    "saveHooks": [
        "Espo\\Custom\\Classes\\RecordHooks\\Contact\\OnSave"
    ]
}
```

---

## Controllers & API

### Modern API Actions

**Location:** `application/Espo/Tools/*/Api/{Method}{Endpoint}.php`

**Interface:** `Espo\Core\Api\Action`

```php
namespace Espo\Tools\MyFeature\Api;

use Espo\Core\Api\Action;
use Espo\Core\Api\Request;
use Espo\Core\Api\Response;
use Espo\Core\Api\ResponseComposer;

class GetData implements Action
{
    public function __construct(
        private MyService $service
    ) {}

    public function process(Request $request): Response
    {
        $id = $request->getRouteParam('id');
        $data = $this->service->getData($id);

        return ResponseComposer::json($data);
    }
}
```

**Route Definition** (`Resources/routes.json`):
```json
[
    {
        "route": "/MyFeature/:id",
        "method": "get",
        "actionClassName": "Espo\\Tools\\MyFeature\\Api\\GetData"
    }
]
```

### Controllers (Legacy Pattern)

**Location:** `application/Espo/Controllers/{EntityType}.php`

**Base Classes:**
- `Espo\Core\Controllers\Base` - Basic controller
- `Espo\Core\Controllers\Record` - CRUD operations
- `Espo\Core\Controllers\RecordBase` - Extended record controller

```php
namespace Espo\Custom\Controllers;

use Espo\Core\Controllers\Record;
use Espo\Core\Api\Request;

class MyEntity extends Record
{
    public function getActionCustomMethod(Request $request): array
    {
        $id = $request->getRouteParam('id');
        // Custom logic
        return ['status' => 'success'];
    }
}
```

---

## Entity & Field System

### Custom Entities

**Entity Class:** `application/Espo/Entities/{EntityName}.php`

```php
namespace Espo\Entities;

use Espo\Core\ORM\Entity;

class MyEntity extends Entity
{
    public const ENTITY_TYPE = 'MyEntity';

    public const STATUS_ACTIVE = 'Active';
    public const STATUS_INACTIVE = 'Inactive';

    public function getStatus(): ?string
    {
        return $this->get('status');
    }

    public function isActive(): bool
    {
        return $this->getStatus() === self::STATUS_ACTIVE;
    }
}
```

**Entity Definition** (`Resources/metadata/entityDefs/MyEntity.json`):
```json
{
    "fields": {
        "name": {
            "type": "varchar",
            "required": true,
            "maxLength": 150
        },
        "status": {
            "type": "enum",
            "options": ["Active", "Inactive"],
            "default": "Active"
        },
        "description": {
            "type": "text"
        },
        "account": {
            "type": "link"
        }
    },
    "links": {
        "account": {
            "type": "belongsTo",
            "entity": "Account",
            "foreign": "myEntities"
        }
    },
    "indexes": {
        "status": {
            "columns": ["status", "deleted"]
        }
    }
}
```

**Scope Definition** (`Resources/metadata/scopes/MyEntity.json`):
```json
{
    "entity": true,
    "object": true,
    "stream": true,
    "tab": true,
    "acl": true,
    "aclActionList": ["read", "create", "edit", "delete", "stream"],
    "module": "Custom"
}
```

### Field Types

Built-in field types in `application/Espo/Core/Field/`:
- `Address`, `Currency`, `Date`, `DateTime`, `DateTimeOptional`
- `EmailAddress`, `EmailAddressGroup`
- `Link`, `LinkMultiple`, `LinkMultipleItem`, `LinkParent`
- `PhoneNumber`, `PhoneNumberGroup`

**Custom Field Processing** (`Classes/FieldProcessing/{FieldType}/`):
- `Loader.php` - Load field data from database
- `Saver.php` - Save field data to database

---

## Metadata Extension

Metadata defines application behavior through JSON files.

**Metadata Directories:**

| Directory | Purpose |
|-----------|---------|
| `entityDefs/` | Entity definitions (fields, links, indexes) |
| `scopes/` | Entity scope settings |
| `fields/` | Field type definitions |
| `recordDefs/` | Record service settings |
| `selectDefs/` | Query customization |
| `aclDefs/` | ACL definitions |
| `clientDefs/` | Client-side behavior |
| `app/` | Application settings |
| `dashlets/` | Dashboard widgets |
| `integrations/` | External integrations |
| `notificationDefs/` | Notification settings |
| `logicDefs/` | Dynamic logic rules |

**Metadata Override Hierarchy:**
1. `custom/Espo/Custom/Resources/metadata/` (highest priority)
2. `application/Espo/Modules/{ModuleName}/Resources/metadata/`
3. `application/Espo/Resources/metadata/` (core)

**Example Custom Metadata** (`custom/Espo/Custom/Resources/metadata/entityDefs/Contact.json`):
```json
{
    "fields": {
        "customField": {
            "type": "varchar",
            "maxLength": 100
        }
    }
}
```

---

## ACL & Access Control

### ACL Components

**Location:** `application/Espo/Core/Acl/`

**Key Classes:**
- `AccessChecker` - Check entity access
- `AssignmentChecker` - Check assignment permissions
- `OwnershipChecker` - Check ownership
- `LinkChecker` - Check link access

### Custom ACL Implementation

**Location:** `application/Espo/Classes/Acl/{EntityType}/`

**AccessChecker Example:**
```php
namespace Espo\Custom\Classes\Acl\MyEntity;

use Espo\Core\Acl\AccessChecker\AccessCheckerInterface;
use Espo\Core\Acl\ScopeData;
use Espo\ORM\Entity;
use Espo\Entities\User;

class AccessChecker implements AccessCheckerInterface
{
    public function check(User $user, ScopeData $data, ?Entity $entity = null): bool
    {
        if ($entity && $entity->get('ownerId') === $user->getId()) {
            return true;
        }
        return false;
    }
}
```

**OwnershipChecker Example:**
```php
namespace Espo\Custom\Classes\Acl\MyEntity;

use Espo\Core\Acl\OwnershipOwnChecker;
use Espo\ORM\Entity;
use Espo\Entities\User;

class OwnershipChecker implements OwnershipOwnChecker
{
    public function checkOwn(User $user, Entity $entity): bool
    {
        return $entity->get('assignedUserId') === $user->getId();
    }
}
```

**ACL Metadata** (`Resources/metadata/aclDefs/MyEntity.json`):
```json
{
    "accessCheckerClassName": "Espo\\Custom\\Classes\\Acl\\MyEntity\\AccessChecker",
    "ownershipCheckerClassName": "Espo\\Custom\\Classes\\Acl\\MyEntity\\OwnershipChecker"
}
```

---

## Select & Query Builders

Customize how entities are queried and filtered.

**Location:** `application/Espo/Classes/Select/{EntityType}/`

### Custom Select Manager

```php
namespace Espo\Custom\Classes\Select\MyEntity;

use Espo\Core\Select\SelectManager;
use Espo\ORM\Query\SelectBuilder;

class SelectManager extends SelectManager
{
    protected function applyAdditional(SelectBuilder $query): void
    {
        parent::applyAdditional($query);

        // Add custom conditions
        $query->where([
            'status!=' => 'Deleted'
        ]);
    }
}
```

### Custom Filters

**Primary Filter:**
```php
// Classes/Select/MyEntity/PrimaryFilters/Active.php
namespace Espo\Custom\Classes\Select\MyEntity\PrimaryFilters;

use Espo\Core\Select\Primary\Filter;
use Espo\ORM\Query\SelectBuilder;

class Active implements Filter
{
    public function apply(SelectBuilder $queryBuilder): void
    {
        $queryBuilder->where(['status' => 'Active']);
    }
}
```

**Bool Filter:**
```php
// Classes/Select/MyEntity/BoolFilters/OnlyMine.php
namespace Espo\Custom\Classes\Select\MyEntity\BoolFilters;

use Espo\Core\Select\Bool\Filter;
use Espo\ORM\Query\SelectBuilder;

class OnlyMine implements Filter
{
    public function __construct(private User $user) {}

    public function apply(SelectBuilder $queryBuilder): void
    {
        $queryBuilder->where([
            'assignedUserId' => $this->user->getId()
        ]);
    }
}
```

**Where Item Converter:**
```php
// Classes/Select/MyEntity/Where/ItemConverters/CustomFilter.php
namespace Espo\Custom\Classes\Select\MyEntity\Where\ItemConverters;

use Espo\Core\Select\Where\ItemConverter;
use Espo\Core\Select\Where\Item;
use Espo\ORM\Query\Part\WhereClause;

class CustomFilter implements ItemConverter
{
    public function convert(Item $item): WhereClause
    {
        $value = $item->getValue();
        return WhereClause::create([
            'customField' => $value
        ]);
    }
}
```

---

## Formula Functions

Add custom formula functions for use in workflows, calculated fields, etc.

**Location:** `application/Espo/Core/Formula/Functions/{Group}/{FunctionName}Type.php`

**Function Groups:**
- `ArrayGroup` - Array operations (`array\push`, `array\join`)
- `DatetimeGroup` - Date/time (`datetime\now`, `datetime\addDays`)
- `EntityGroup` - Entity operations (`entity\attribute`, `entity\isNew`)
- `EnvGroup` - Environment (`env\userAttribute`)
- `JsonGroup` - JSON (`json\encode`, `json\retrieve`)
- `LanguageGroup` - Translation (`language\translate`)
- `LogGroup` - Logging (`log\info`, `log\error`)
- `LogicalGroup` - Logic (`logical\and`, `logical\or`)
- `NumberGroup` - Math (`number\round`, `number\abs`)
- `RecordGroup` - Records (`record\create`, `record\findOne`)
- `StringGroup` - Strings (`string\length`, `string\replace`)

**Custom Function Example:**
```php
// application/Espo/Custom/Classes/Formula/Functions/CustomGroup/MyFunctionType.php
namespace Espo\Custom\Classes\Formula\Functions\CustomGroup;

use Espo\Core\Formula\Functions\BaseFunction;
use Espo\Core\Formula\ArgumentList;

class MyFunctionType extends BaseFunction
{
    public function process(ArgumentList $args)
    {
        $value = $this->evaluate($args[0]);

        // Your logic here
        return strtoupper($value);
    }
}
```

**Usage in Formula:**
```
$result = custom\myFunction('hello');
// Returns: HELLO
```

---

## Field Validators

Validate field values before save.

**Location:** `application/Espo/Classes/FieldValidators/{Type}Type.php`

**Validator Interface:**
```php
namespace Espo\Core\FieldValidation;

use Espo\ORM\Entity;

interface Validator
{
    public function validate(Entity $entity, string $field, Data $data): bool;
}
```

**Custom Validator Example:**
```php
// application/Espo/Custom/Classes/FieldValidators/CustomType.php
namespace Espo\Custom\Classes\FieldValidators;

use Espo\Core\FieldValidation\Validator;
use Espo\Core\FieldValidation\Validator\Data;
use Espo\ORM\Entity;

class CustomType implements Validator
{
    public function validate(Entity $entity, string $field, Data $data): bool
    {
        $value = $entity->get($field);

        if (!$value) {
            return true;
        }

        // Custom validation logic
        return strlen($value) >= 5;
    }
}
```

**Entity-Specific Validator** (`Classes/FieldValidators/{EntityType}/{FieldName}/`):
```php
// Classes/FieldValidators/Contact/Email/Valid.php
namespace Espo\Custom\Classes\FieldValidators\Contact\Email;

use Espo\Core\FieldValidation\Validator;

class Valid implements Validator
{
    public function validate(Entity $entity, string $field, Data $data): bool
    {
        $email = $entity->get($field);
        return filter_var($email, FILTER_VALIDATE_EMAIL) !== false;
    }
}
```

---

## Jobs & Scheduled Tasks

Background jobs run on schedule or on-demand.

**Location:** `application/Espo/Classes/Jobs/{JobName}.php`

**Job Interface:**
```php
namespace Espo\Core\Job;

interface Job
{
    public function run(Data $data): void;
}

interface JobDataLess
{
    public function run(): void;
}
```

**Custom Job Example:**
```php
// application/Espo/Custom/Classes/Jobs/SyncData.php
namespace Espo\Custom\Classes\Jobs;

use Espo\Core\Job\JobDataLess;
use Espo\ORM\EntityManager;

class SyncData implements JobDataLess
{
    public function __construct(
        private EntityManager $entityManager,
        private SyncService $syncService
    ) {}

    public function run(): void
    {
        $this->syncService->synchronize();
    }
}
```

**Scheduled Job Registration** (`Resources/metadata/app/scheduledJobs.json`):
```json
{
    "SyncData": {
        "name": "Sync Data",
        "isSystem": true,
        "scheduling": "0 * * * *"
    }
}
```

---

## Cleanup Jobs

Cleanup jobs maintain database hygiene.

**Location:** `application/Espo/Classes/Cleanup/{Name}.php`

**Cleanup Interface:**
```php
namespace Espo\Core\Cleanup;

interface Cleanup
{
    public function process(): void;
}
```

**Custom Cleanup Example:**
```php
// application/Espo/Custom/Classes/Cleanup/OldRecords.php
namespace Espo\Custom\Classes\Cleanup;

use Espo\Core\Cleanup\Cleanup;
use Espo\ORM\EntityManager;

class OldRecords implements Cleanup
{
    public function __construct(
        private EntityManager $entityManager
    ) {}

    public function process(): void
    {
        $cutoffDate = date('Y-m-d', strtotime('-1 year'));

        $this->entityManager
            ->getQueryBuilder()
            ->delete()
            ->from('TempRecord')
            ->where(['createdAt<' => $cutoffDate])
            ->build();
    }
}
```

**Registration** (`Resources/metadata/app/cleanup.json`):
```json
{
    "OldRecords": {
        "className": "Espo\\Custom\\Classes\\Cleanup\\OldRecords"
    }
}
```

---

## Console Commands

CLI commands for maintenance and automation.

**Location:** `application/Espo/Classes/ConsoleCommands/{CommandName}.php`

**Command Interface:**
```php
namespace Espo\Core\Console;

interface Command
{
    public function run(Params $params, IO $io): void;
}
```

**Custom Command Example:**
```php
// application/Espo/Custom/Classes/ConsoleCommands/ImportData.php
namespace Espo\Custom\Classes\ConsoleCommands;

use Espo\Core\Console\Command;
use Espo\Core\Console\Params;
use Espo\Core\Console\IO;

class ImportData implements Command
{
    public function __construct(
        private ImportService $importService
    ) {}

    public function run(Params $params, IO $io): void
    {
        $file = $params->getOption('file');

        if (!$file) {
            $io->writeLine('Error: --file option required');
            return;
        }

        $count = $this->importService->import($file);
        $io->writeLine("Imported $count records");
    }
}
```

**Usage:**
```bash
bin/command import-data --file=data.csv
```

---

## Entry Points

Custom URL entry points for external integrations.

**Location:** `application/Espo/EntryPoints/{Name}.php`

**Entry Point Interface:**
```php
namespace Espo\Core\EntryPoint;

use Espo\Core\Api\Request;
use Espo\Core\Api\Response;

interface EntryPoint
{
    public function run(Request $request, Response $response): void;
}
```

**Custom Entry Point:**
```php
// application/Espo/Custom/EntryPoints/Webhook.php
namespace Espo\Custom\EntryPoints;

use Espo\Core\EntryPoint\EntryPoint;
use Espo\Core\Api\Request;
use Espo\Core\Api\Response;

class Webhook implements EntryPoint
{
    public function run(Request $request, Response $response): void
    {
        $data = $request->getParsedBody();

        // Process webhook

        $response->writeBody(json_encode(['success' => true]));
    }
}
```

**Access URL:** `?entryPoint=webhook`

---

## Template Helpers

Add custom functions to Smarty templates (PDF, email).

**Location:** `application/Espo/Classes/TemplateHelpers/{Name}.php`

**Template Helper Example:**
```php
// application/Espo/Custom/Classes/TemplateHelpers/FormatPrice.php
namespace Espo\Custom\Classes\TemplateHelpers;

use Espo\Core\Htmlizer\Helper;
use Espo\Core\Htmlizer\Helper\Data;
use Espo\Core\Htmlizer\Helper\Result;

class FormatPrice implements Helper
{
    public function render(Data $data): Result
    {
        $value = $data->getArgumentList()[0] ?? 0;
        $formatted = number_format((float)$value, 2, '.', ',');

        return Result::createSafeString('$' . $formatted);
    }
}
```

**Registration** (`Resources/metadata/app/templateHelpers.json`):
```json
{
    "formatPrice": "Espo\\Custom\\Classes\\TemplateHelpers\\FormatPrice"
}
```

**Usage in Template:**
```smarty
{{formatPrice amount}}
```

---

## Webhooks

Outgoing webhooks for event notifications.

**Location:** `application/Espo/Core/Webhook/`

**Webhook Events:**
- Entity create/update/delete
- Field changes
- Custom events

**Custom Webhook Processor:**
```php
// application/Espo/Custom/Classes/WebhookProcessors/CustomProcessor.php
namespace Espo\Custom\Classes\WebhookProcessors;

use Espo\Core\Webhook\Processor;
use Espo\ORM\Entity;

class CustomProcessor implements Processor
{
    public function process(Entity $entity, string $event): array
    {
        return [
            'entityType' => $entity->getEntityType(),
            'entityId' => $entity->getId(),
            'event' => $event,
            'data' => $entity->getValueMap()
        ];
    }
}
```

---

## Custom Directory Structure

Recommended structure for custom extensions:

```
custom/Espo/Custom/
├── Binding.php                    # DI bindings
├── Classes/
│   ├── Acl/
│   │   └── {EntityName}/
│   │       ├── AccessChecker.php
│   │       └── OwnershipChecker.php
│   ├── Cleanup/
│   │   └── {Name}.php
│   ├── ConsoleCommands/
│   │   └── {Name}.php
│   ├── FieldProcessing/
│   │   └── {FieldType}/
│   │       ├── Loader.php
│   │       └── Saver.php
│   ├── FieldValidators/
│   │   └── {Type}Type.php
│   ├── Formula/
│   │   └── Functions/
│   │       └── {Group}/
│   │           └── {Name}Type.php
│   ├── Jobs/
│   │   └── {Name}.php
│   ├── RecordHooks/
│   │   └── {EntityName}/
│   │       ├── BeforeCreate.php
│   │       ├── AfterSave.php
│   │       └── ...
│   ├── Select/
│   │   └── {EntityName}/
│   │       ├── PrimaryFilters/
│   │       ├── BoolFilters/
│   │       └── Where/ItemConverters/
│   └── TemplateHelpers/
│       └── {Name}.php
├── Controllers/
│   └── {EntityName}.php
├── Entities/
│   └── {EntityName}.php
├── EntryPoints/
│   └── {Name}.php
├── Hooks/
│   └── {EntityName}/
│       └── {HookName}.php
├── Resources/
│   ├── metadata/
│   │   ├── entityDefs/
│   │   ├── scopes/
│   │   ├── clientDefs/
│   │   ├── recordDefs/
│   │   ├── aclDefs/
│   │   └── app/
│   ├── routes.json
│   └── i18n/
│       └── en_US/
├── Services/
│   └── {EntityName}.php
└── Tools/
    └── {FeatureName}/
        ├── Api/
        │   └── {Method}{Endpoint}.php
        └── Service.php
```

---

## Quick Reference

### Extension Points Summary

| Extension Type | Location | Interface/Base |
|---------------|----------|----------------|
| Legacy Hooks | `Hooks/{EntityType}/` | Auto-detect methods |
| Record Hooks | `Classes/RecordHooks/{EntityType}/` | `SaveHook`, `CreateHook`, etc. |
| Field Validators | `Classes/FieldValidators/` | `Validator` |
| Formula Functions | `Classes/Formula/Functions/{Group}/` | `BaseFunction` |
| Console Commands | `Classes/ConsoleCommands/` | `Command` |
| Jobs | `Classes/Jobs/` | `Job`, `JobDataLess` |
| Cleanup | `Classes/Cleanup/` | `Cleanup` |
| API Actions | `Tools/*/Api/` | `Action` |
| Entry Points | `EntryPoints/` | `EntryPoint` |
| Select Filters | `Classes/Select/{EntityType}/` | `Filter` |
| ACL Checkers | `Classes/Acl/{EntityType}/` | `AccessChecker`, etc. |
| Template Helpers | `Classes/TemplateHelpers/` | `Helper` |

### Key Configuration Files

| File | Purpose |
|------|---------|
| `Binding.php` | Dependency injection |
| `Resources/routes.json` | API routes |
| `Resources/metadata/entityDefs/*.json` | Entity definitions |
| `Resources/metadata/scopes/*.json` | Entity scopes |
| `Resources/metadata/recordDefs/*.json` | Record settings |
| `Resources/metadata/selectDefs/*.json` | Query settings |
| `Resources/metadata/aclDefs/*.json` | ACL definitions |
| `Resources/metadata/clientDefs/*.json` | Client behavior |
| `Resources/i18n/{lang}/*.json` | Translations |

### Useful CLI Commands

```bash
# Clear cache
bin/command clear-cache

# Rebuild database
bin/command rebuild

# Run scheduled jobs
bin/command run-job {JobName}

# Extension management
bin/command extension --file=extension.zip
bin/command extension-uninstall --name=ExtensionName
```

---

## Further Resources

- [Official Documentation](https://docs.espocrm.com/development/)
- [Developer Guide](https://docs.espocrm.com/development/)
- [API Reference](https://docs.espocrm.com/development/api/)
- [Community Forum](https://forum.espocrm.com/)
- [GitHub Repository](https://github.com/espocrm/espocrm)
