# Yii Network Utilities Change Log

## 1.2.4 under development

- no changes in this release.

## 1.2.3 December 04, 2026

- New #82: Add `PCRE_IPV4_REGEXP`, `PCRE_IPV6_REGEXP` and `PCRE_IP_REGEXP` constants for PHP and `ECMA_IPV4_REGEXP`,
  `ECMA_IPV6_REGEXP` and `ECMA_IP_REGEXP` constants for JavaScript to `IpHelper` (@iefken)
- Chg #82: Deprecate `IpHelper::IPV4_REGEXP`, `IPV6_REGEXP` and `IP_REGEXP` constants (@iefken)
- Bug #82: Fix `IpHelper::isIpv4()`, `isIpv6()`, `isIp()`, `getIpVersion()` and `getCidrBits()` accepting an address
  followed by a trailing newline (@iefken)

## 1.2.2 November 22, 2026

- Chg #79: Replace Psalm with PHPStan (@vjik)
- Enh #75: Explicitly import functions and constants in "use" section (@vjik)
- Enh #81: Add PHP 8.6 support (@vjik)

## 1.2.1 November 28, 2025

- Chg #68, #69: Change PHP constraint in `composer.json` to `7.4.* || 8.0 - 8.5` (@vjik)

## 1.2.0 September 02, 2024

- New #65: Add `IP_PATTERN` and `IP_REGEXP` constants  to `IpHelper` for checking IP of both IPv4 and IPv6 versions             
  (@arogachev)
- New #65: Add `NEGATION_CHARACTER` constant to `IpRanges` used to negate ranges (@arogachev)
- New #65: Add `isIpv4()`, `isIpv6()`, `isIp()` methods to `IpHelper` (@arogachev)

## 1.1.0 August 06, 2024

- New #63: Add `IpRanges` that represents a set of IP ranges that are either allowed or forbidden (@vjik)
- Bug #59: Fix error while converting IP address to bits representation in PHP 8.0+ (@vjik)

## 1.0.1 January 27, 2022

- Bug #40: Fix return type for callback of `set_error_handler()` function (@devanych)

## 1.0.0 March 04, 2021

- Initial release.
