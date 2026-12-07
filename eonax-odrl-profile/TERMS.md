# Eona-X ODRL Profile

Subset of W3C ODRL 2.2 the Eona-X connector (`dataspace-ecosystem`) binds, evaluates or stores. Namespace `https://eona-x.eu/vocabulary/odrl-profile#` (stable; release IRI `https://eona-x.eu/vocabulary/odrl-profile/v0.0.9#`). Prefix `eox-policy:`.

## Connector support

Two levels, both in the graph.

- Per collection, `eox-policy:connectorSupport`: `eox-policy:Enforced`, `eox-policy:Declared` (stored and carried, never evaluated) or `eox-policy:AwaitingConnectorSupport`.
- Per term and rule type, `eox-policy:enforcedOn` (0.0.9).

| Term | Kind | Value | On |
| --- | --- | --- | --- |
| `eox-policy:enforcedOn` | `owl:ObjectProperty` | `odrl:Permission`, `odrl:Prohibition` or `odrl:Duty` (range `odrl:Rule`), repeatable | `odrl:LeftOperand` or `odrl:Action` |
| `eox-policy:minConnectorVersion` | `owl:DatatypeProperty` | `xsd:string`, `MAJOR.MINOR.PATCH` | the profile (`owl:Ontology`) |

`enforcedOn` lists the rule types on which the connector evaluates the term. A term with no `enforcedOn` for a rule type is not enforced on it. Declared and AwaitingConnectorSupport terms carry none.

```turtle
eox-policy:Membership eox-policy:enforcedOn odrl:Permission .
```

`eox-policy:Membership` is not enforced on `odrl:Prohibition` until eona-x/backlog#1088 is delivered; the profile then adds `odrl:Prohibition` to its `enforcedOn`.

`eox-policy:minConnectorVersion` is the oldest connector version at which the `enforcedOn` statements hold. A consumer (the portal) compares it with the connector version it talks to.

### Status in 0.0.9

| Term | `enforcedOn` |
| --- | --- |
| `eox-policy:Membership`, `eox-policy:GenericClaim`, `eox-policy:RestrictedDiscoveryClaim` | `odrl:Permission` |
| `edc:inForceDate` | `odrl:Permission` (transfer scopes only) |
| `odrl:use`, `odrl:transfer`, `odrl:share`, `odrl:distribute` | `odrl:Permission` |
| `odrl:reviewPolicy`, `eox-policy:acceptedTerms`, `odrl:delete`, `odrl:elapsedTime` | none (Declared) |

## Shapes

`eonax-odrl-profile-shapes` v0.0.9 validates the profile graph: `enforcedOn` values, its placement on an `odrl:LeftOperand` or `odrl:Action`, no `enforcedOn` on a Declared or AwaitingConnectorSupport term, `enforcedOn` on every Enforced left operand and action, exactly one `minConnectorVersion`. Fixtures: `eonax-odrl-profile-shapes/tests/profile/`. Run `tools/odrl-shapes-test.sh`.

## Consistency with the connector

The profile and the connector can drift. The `eona-odrl-enforcement` check fails when an `enforcedOn` entry has no function registered for that rule type in an evaluated scope, or when a registered, evaluated function has no matching `enforcedOn`. It does not cover non-EONA-X providers (eona-x/backlog#1451).
