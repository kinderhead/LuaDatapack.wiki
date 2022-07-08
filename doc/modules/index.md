[luadatapacktypes](../README.md) / [Exports](../modules.md) / index

# Module: index

## Table of contents

### Variables

- [src](index.md#src)

### Functions

- [say](index.md#say)
- [teleport](index.md#teleport)
- [tp](index.md#tp)

## Variables

### src

• **src**: [`Source`](../interfaces/source.Source.md)

Data about the executor. Basically equivalent as `@s`

#### Defined in

index.d.ts:31

## Functions

### say

▸ **say**(`msg`): `void`

Runs the `say` command

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `msg` | `string` | Message |

#### Returns

`void`

___

### teleport

▸ **teleport**(`location`): `void`

Teleports the current entity

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `location` | [`Vec3d`](../interfaces/vec3d.Vec3d.md) | Location |

#### Returns

`void`

▸ **teleport**(`entity`, `location`): `void`

Teleports an entity

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `entity` | [`Entity`](../interfaces/entity.Entity.md) | Entity |
| `location` | [`Vec3d`](../interfaces/vec3d.Vec3d.md) | Location |

#### Returns

`void`

___

### tp

▸ **tp**(`location`): `void`

Teleports the current entity

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `location` | [`Vec3d`](../interfaces/vec3d.Vec3d.md) | Location |

#### Returns

`void`

▸ **tp**(`entity`, `location`): `void`

Teleports an entity

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `entity` | [`Entity`](../interfaces/entity.Entity.md) | Entity |
| `location` | [`Vec3d`](../interfaces/vec3d.Vec3d.md) | Location |

#### Returns

`void`
