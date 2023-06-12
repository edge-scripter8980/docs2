[SnarkyJS](../README.md) / [Exports](../modules.md) / SelfProof

# Class: SelfProof<PublicInput, PublicOutput\>

## Type parameters

| Name |
| :------ |
| `PublicInput` |
| `PublicOutput` |

## Hierarchy

- [`Proof`](Proof-1.md)<`PublicInput`, `PublicOutput`\>

  ↳ **`SelfProof`**

## Table of contents

### Constructors

- [constructor](SelfProof.md#constructor)

### Properties

- [maxProofsVerified](SelfProof.md#maxproofsverified)
- [proof](SelfProof.md#proof)
- [publicInput](SelfProof.md#publicinput)
- [publicOutput](SelfProof.md#publicoutput)
- [shouldVerify](SelfProof.md#shouldverify)
- [publicInputType](SelfProof.md#publicinputtype)
- [publicOutputType](SelfProof.md#publicoutputtype)
- [tag](SelfProof.md#tag)

### Methods

- [toJSON](SelfProof.md#tojson)
- [verify](SelfProof.md#verify)
- [verifyIf](SelfProof.md#verifyif)
- [fromJSON](SelfProof.md#fromjson)

## Constructors

### constructor

• **new SelfProof**<`PublicInput`, `PublicOutput`\>(`«destructured»`)

#### Type parameters

| Name |
| :------ |
| `PublicInput` |
| `PublicOutput` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `«destructured»` | `Object` |
| › `maxProofsVerified` | ``0`` \| ``2`` \| ``1`` |
| › `proof` | `unknown` |
| › `publicInput` | `PublicInput` |
| › `publicOutput` | `PublicOutput` |

#### Inherited from

[Proof](Proof-1.md).[constructor](Proof-1.md#constructor)

#### Defined in

[lib/proof_system.ts:118](https://github.com/o1-labs/snarkyjs/blob/5a945ad8/src/lib/proof_system.ts#L118)

## Properties

### maxProofsVerified

• **maxProofsVerified**: ``0`` \| ``2`` \| ``1``

#### Inherited from

[Proof](Proof-1.md).[maxProofsVerified](Proof-1.md#maxproofsverified)

#### Defined in

[lib/proof_system.ts:76](https://github.com/o1-labs/snarkyjs/blob/5a945ad8/src/lib/proof_system.ts#L76)

___

### proof

• **proof**: `unknown`

#### Inherited from

[Proof](Proof-1.md).[proof](Proof-1.md#proof)

#### Defined in

[lib/proof_system.ts:75](https://github.com/o1-labs/snarkyjs/blob/5a945ad8/src/lib/proof_system.ts#L75)

___

### publicInput

• **publicInput**: `PublicInput`

#### Inherited from

[Proof](Proof-1.md).[publicInput](Proof-1.md#publicinput)

#### Defined in

[lib/proof_system.ts:73](https://github.com/o1-labs/snarkyjs/blob/5a945ad8/src/lib/proof_system.ts#L73)

___

### publicOutput

• **publicOutput**: `PublicOutput`

#### Inherited from

[Proof](Proof-1.md).[publicOutput](Proof-1.md#publicoutput)

#### Defined in

[lib/proof_system.ts:74](https://github.com/o1-labs/snarkyjs/blob/5a945ad8/src/lib/proof_system.ts#L74)

___

### shouldVerify

• **shouldVerify**: [`Bool`](Bool.md)

#### Inherited from

[Proof](Proof-1.md).[shouldVerify](Proof-1.md#shouldverify)

#### Defined in

[lib/proof_system.ts:77](https://github.com/o1-labs/snarkyjs/blob/5a945ad8/src/lib/proof_system.ts#L77)

___

### publicInputType

▪ `Static` **publicInputType**: [`FlexibleProvablePure`](../modules.md#flexibleprovablepure)<`any`\>

#### Inherited from

[Proof](Proof-1.md).[publicInputType](Proof-1.md#publicinputtype)

#### Defined in

[lib/proof_system.ts:65](https://github.com/o1-labs/snarkyjs/blob/5a945ad8/src/lib/proof_system.ts#L65)

___

### publicOutputType

▪ `Static` **publicOutputType**: [`FlexibleProvablePure`](../modules.md#flexibleprovablepure)<`any`\>

#### Inherited from

[Proof](Proof-1.md).[publicOutputType](Proof-1.md#publicoutputtype)

#### Defined in

[lib/proof_system.ts:66](https://github.com/o1-labs/snarkyjs/blob/5a945ad8/src/lib/proof_system.ts#L66)

___

### tag

▪ `Static` **tag**: () => { `name`: `string`  }

#### Type declaration

▸ (): `Object`

##### Returns

`Object`

| Name | Type |
| :------ | :------ |
| `name` | `string` |

#### Inherited from

[Proof](Proof-1.md).[tag](Proof-1.md#tag)

#### Defined in

[lib/proof_system.ts:67](https://github.com/o1-labs/snarkyjs/blob/5a945ad8/src/lib/proof_system.ts#L67)

## Methods

### toJSON

▸ **toJSON**(): [`JsonProof`](../modules.md#jsonproof)

#### Returns

[`JsonProof`](../modules.md#jsonproof)

#### Inherited from

[Proof](Proof-1.md).[toJSON](Proof-1.md#tojson)

#### Defined in

[lib/proof_system.ts:85](https://github.com/o1-labs/snarkyjs/blob/5a945ad8/src/lib/proof_system.ts#L85)

___

### verify

▸ **verify**(): `void`

#### Returns

`void`

#### Inherited from

[Proof](Proof-1.md).[verify](Proof-1.md#verify)

#### Defined in

[lib/proof_system.ts:79](https://github.com/o1-labs/snarkyjs/blob/5a945ad8/src/lib/proof_system.ts#L79)

___

### verifyIf

▸ **verifyIf**(`condition`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `condition` | [`Bool`](Bool.md) |

#### Returns

`void`

#### Inherited from

[Proof](Proof-1.md).[verifyIf](Proof-1.md#verifyif)

#### Defined in

[lib/proof_system.ts:82](https://github.com/o1-labs/snarkyjs/blob/5a945ad8/src/lib/proof_system.ts#L82)

___

### fromJSON

▸ `Static` **fromJSON**<`S`\>(`this`, `«destructured»`): [`Proof`](Proof-1.md)<`InferProvable`<`S`[``"publicInputType"``]\>, `InferProvable`<`S`[``"publicOutputType"``]\>\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `S` | extends `Subclass`<typeof [`Proof`](Proof-1.md)\> |

#### Parameters

| Name | Type |
| :------ | :------ |
| `this` | `S` |
| `«destructured»` | [`JsonProof`](../modules.md#jsonproof) |

#### Returns

[`Proof`](Proof-1.md)<`InferProvable`<`S`[``"publicInputType"``]\>, `InferProvable`<`S`[``"publicOutputType"``]\>\>

#### Inherited from

[Proof](Proof-1.md).[fromJSON](Proof-1.md#fromjson)

#### Defined in

[lib/proof_system.ts:94](https://github.com/o1-labs/snarkyjs/blob/5a945ad8/src/lib/proof_system.ts#L94)
