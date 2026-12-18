## v1.16.0-SNAPSHOT

### Features
* Add DeployConfig.json (ADR-0013 Configuration Management) ([MODSENDER-96](https://folio-org.atlassian.net/browse/MODSENDER-96))
* Add text-notify delivery channel ([MODSENDER-86](https://folio-org.atlassian.net/browse/MODSENDER-86))


## v1.15.0 2026-04-16

### Features
* Upgrade module to Vert.x 5.0 ([MODSENDER-78](https://folio-org.atlassian.net/browse/MODSENDER-78))

### Bug fixes
* Fix Incorrect interface version for `batch-print` v1.1 -> 1.0 ([MODSENDER-79](https://folio-org.atlassian.net/browse/MODSENDER-79))

### Tech Debt
* Sensitive data clean up ([MODSENDER-74](https://folio-org.atlassian.net/browse/MODSENDER-74))
* Migrate to GA maven-based workflows ([MODSENDER-83](https://folio-org.atlassian.net/browse/MODSENDER-83)

### Dependencies
* Bump `raml-module-builder` from `35.4.1` to `36.0.0`
* Bump `vertx` from `4.5.22` to `5.0.6`
* Bump `log4j` from `2.24.0` to `2.25.2`
* Bump `rest-assured` from `5.5.0` to `6.0.0`
* Bump `aspectj` from `1.9.22.1` to `1.9.25.1`
* Bump `wiremock` to `3.12.1`

## 2025-03-14 v1.14.0
* Update mod-sender to Java 21([FOLIO-4215](https://folio-org.atlassian.net/browse/FOLIO-4215))

## 2024-10-31 v1.13.0
* Upgrade RMB version to V.35.3.0 ([MODSENDER-70](https://folio-org.atlassian.net/browse/MODSENDER-70))
* Review and cleanup Module Descriptors for mod-sender ([MODSENDER-69](https://folio-org.atlassian.net/browse/MODSENDER-69))

## 2024-03-20 v1.12.0
* Create print channel (MODSENDER-66)
* Upgrade rmb and vertex version (MODSENDER-68)

## 2023-10-11 v1.11.0
* Logging improvement (MODSENDER-48)
* Update copyright year (FOLIO-1021)
* Use GitHub Workflows api-lint and api-schema-lint and api-doc (FOLIO-3678)
* Update to Java 17 (MODSENDER-61)

## 2023-02-23 v1.10.0
* Logging improvement - added log4j configuration (MODSENDER-57)

## 2022-10-19 v1.9.0
* Supports users interface versions 15.0 16.0 (MODSENDER-52)
* Upgrade to RMB 35.0.0 and Vertx 4.3.3 (MODSENDER-53)

## 2022-06-27 v1.8.0
* Upgrade to RMB 34.0.0 (MODSENDER-50)

## 2022-02-23 v1.7.0
 * Upgrade to RMB 33.2.4 (MODSENDER-47)
 * Use new api-lint and api-doc CI facilities (FOLIO-3231)  
 * Upgrade to RMB 33.0.4 (MODSENDER-44)

## 2021-06-11 v1.6.0
 * Upgrade to RMB 33.0.0 and Vertx 4.1.0 (MODSENDER-40)

## 2020-03-09 v1.5.0
* Upgrade to RMB v32.1.0 and Vertx 4.0.0 (MODSENDER-37)

## 2020-10-08 v1.4.0
 * Upgrade to RMB v31.0.2 and JDK11 (MODSENDER-35)
 * Fix notices for patrons with custom fields (MODSENDER-30)
 * Allow additional fields in user schema (MODSENDER-33)

## 2020-06-11 v1.3.0
 * MODSENDER-28 Update RMB version to 30.0.2 and Vertx to 3.9.1

## 2019-04-12 v1.2.0
 * MODSENDER-24 Update RMB version
 * MODSENDER-23 Use JVM features to manage container memory
 * FOLIO-2321 Remove old MD metadata 
 * MODSENDER-21 mod-sender does not purge tenant data
 * MODSENDER-20 mod-sender leaks WebClient objects
 * FOLIO-2256 enable kube-deploy pipeline for platform-core modules
 * FOLIO-2234 Add LaunchDescriptor settings
 * MODSENDER-16 Performance testing - initial setup for performance tests

## 2019-06-11 v1.1.0
 * Add links to README additional info (FOLIO-473)
 * Initial module metadata (FOLIO-2003)
 
## 2018-11-07 v1.0.0
 * Endpoint **POST /message-delivery** was implemented
 * DeliveryVerticle class was implemented to register delivery channels
 * Email delivery channel was registered with name 'email'
 
 | METHOD |  URL                          | DESCRIPTION                                                       |
 |--------|-------------------------------|-------------------------------------------------------------------|
 | POST   | /message-delivery             | Message delivery endpoint                                         |
