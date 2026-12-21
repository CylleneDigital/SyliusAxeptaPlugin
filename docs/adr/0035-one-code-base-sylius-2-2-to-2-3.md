# 0035. One code base for Sylius 2.2 to 2.3: a version Sylius no longer secures is dropped

- Status: accepted
- Date: 2026-12-21

## Context

[0032](0032-one-code-base-sylius-2-1-to-2-3.md) set one code base for Sylius 2.1 to 2.3. Sylius 2.1
has since stopped receiving security fixes: published advisories affect every one of its releases,
and Composer refuses to install it by default. Testing against it meant switching that protection
off, and advertising it meant recommending a payment plugin on a shop known to be vulnerable.

The signatures that led to widening parameter types still differ between Sylius 2.2 and 2.3.

## Decision

The plugin supports Sylius 2.2 and 2.3. A Sylius minor version is dropped once Sylius stops fixing
its security flaws, in a minor version of the plugin: the range of supported Sylius versions is not
part of the public contract.

The rest of 0032 stands. One code base serves every supported version, without a version check.
Where a signature changed, the plugin widens its parameter type so that one implementation satisfies
every variant of the interface: the HTTP response provider takes any object as its request, and
reads none of it. Where a Symfony API is typed differently across versions, the code goes through
the form both accept.

## Consequences

- A shop on a dropped Sylius version keeps the last plugin version compatible with it, which
  Composer selects by itself, and gets no further fix until it upgrades Sylius.
- A shop upgrading Sylius within the supported range keeps the same plugin.
- A widened parameter accepts more than either Sylius version passes; the plugin must not rely on
  its type.

## Related

- [0019. Both Sylius payment paths, on one shared core](0019-both-payment-paths-shared-core.md)
- [0031. An explicit public contract, broken only in a major version](0031-explicit-public-contract.md)
- [0032. One code base for Sylius 2.1 to 2.3: parameter types are widened rather than branched on](0032-one-code-base-sylius-2-1-to-2-3.md)
- [0033. Service definitions are written in PHP](0033-service-definitions-in-php.md)
