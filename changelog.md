
# Change Log for krail-config-api


# [0.12.0.0](https://github.com/davidsowerby/krail-config-api/tree/) (2018-05-10)

## Summary

- Removed old test - no longer relevant.  Disable unit tests as there none for this API
- A complete rewrite using v2 of Apache Commons Configuration


## Issues closed

### Fixes
- [3](https://github.com/KrailOrg/krail-config-api/issues/3) InheritingConfiguration incorrect response to getSection
- [5](https://github.com/KrailOrg/krail-config-api/issues/5) Is not Serializable
 

### Tasks
- [2](https://github.com/KrailOrg/krail-config-api/issues/2) compile 'org.apache.commons:commons-configuration2:2.1.1'
- [4](https://github.com/KrailOrg/krail-config-api/issues/4) Redesign this solution
 


## Detail

Removed old test - no longer relevant.  Disable unit tests as there none for this API


---

A complete rewrite using v2 of Apache Commons Configuration

Fix [2](https://github.com/KrailOrg/krail-config-api/issues/2) Implementation uses v2+, specifically CombinedConfiguration
Fix [3](https://github.com/KrailOrg/krail-config-api/issues/3) InheritingConfiguration has been replaced by use of CombinedConfiguration
Fix [4](https://github.com/KrailOrg/krail-config-api/issues/4) Redesigned using CombinedConfiguration and "load on demand"
Fix [5](https://github.com/KrailOrg/krail-config-api/issues/5) DefaultApplicationConfiguration is made Serializable by loading from source on demand


---
---

# [0.11.1.0](https://github.com/davidsowerby/krail-config-api/tree/0.11.1.0) (2018-05-01)

## Summary

- InheritingConfiguration addConfiguration signature changed to match inherited


## Issues closed
   None

## Detail

InheritingConfiguration addConfiguration signature changed to match inherited


---
---

# [0.11.0.0](https://github.com/davidsowerby/krail-config-api/tree/0.11.0.0) (2018-05-01)

## Summary

- InheritingConfiguration made Serializable


## Issues closed
   None

## Detail

InheritingConfiguration made Serializable

Changing required inheriting from CombinedConfiguration instead of CompositeConfiguration
Tests moved to Spek
See [3](https://github.com/KrailOrg/krail-config-api/issues/3) for issue raised on getSection()


---
---

# [0.10.7.0](https://github.com/davidsowerby/krail-config-api/tree/0.10.7.0) (2018-04-17)

## Summary

- Dependency update service-api:0.15.3.0


## Issues closed
   None

## Detail

Dependency update service-api:0.15.3.0


---
---

# [0.10.6.0](https://github.com/davidsowerby/krail-config-api/tree/0.10.6.0) (2018-04-13)

## Summary

- Updated to simpler Service API


## Issues closed
   None

## Detail

Updated to simpler Service API


---
---

# [0.10.5.0](https://github.com/davidsowerby/krail-config-api/tree/0.10.5.0) (2018-04-03)

## Summary

- Corrected version
- Merge branch 'master' into develop
- ApplicationConfiguration and PathLocator made Serializable.  Kotlin, KayTee and Gradle updated
- ApplicationConfiguration made Serializable


## Issues closed
   None

## Detail

Corrected version


---

Merge branch 'master' into develop

# Conflicts:
#	build.gradle
#	gradle/wrapper/gradle-wrapper.properties


---

ApplicationConfiguration and PathLocator made Serializable.  Kotlin, KayTee and Gradle updated


---

ApplicationConfiguration made Serializable


---
---

# [0.10.4.0](https://github.com/davidsowerby/krail-config-api/tree/0.10.4.0) (2018-01-10)

## Summary

- Update to krail-service-api:0.13.0.0.  Gradle wrapper to 4.4.1


## Issues closed
   None

## Detail

Update to krail-service-api:0.13.0.0.  Gradle wrapper to 4.4.1


---
---

# [0.10.3.0](https://github.com/davidsowerby/krail-config-api/tree/0.10.3.0) (2018-01-08)

## Summary

- Update service-api


## Issues closed
   None

## Detail

Update service-api


---
---

# [0.10.2.0](https://github.com/davidsowerby/krail-config-api/tree/0.10.2.0) (2017-10-18)

## Summary

- Updated dependencies


## Issues closed
   None

## Detail

Updated dependencies


---
---

# [0.10.1.0.429dffe](https://github.com/davidsowerby/krail-config-api/tree/0.10.1.0.429dffe) (2017-08-22)

## Summary

- Updated service-api


## Issues closed
   None

## Detail

Updated service-api


---
---
