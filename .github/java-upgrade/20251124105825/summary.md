
# Upgrade Java Project

## 🖥️ Project Information
- **Project path**: /Users/Dzmitry_Luhavy/Documents/EPMAIMM/git.epam/spring-petclinic-dl
- **Java version**: 21
- **Build tool type**: Maven Wrapper
- **Build tool path**: /Users/Dzmitry_Luhavy/Documents/EPMAIMM/git.epam/spring-petclinic-dl

## 🎯 Goals

- Upgrade Java to 21
- Upgrade Spring Boot to 3.2.x

## 🔀 Changes

### Test Changes
|     | Total | Passed | Failed | Skipped | Errors |
|-----|-------|--------|--------|---------|--------|
| Before | 40 | 39 | 0 | 1 | 0 |
| After | 40 | 39 | 0 | 1 | 0 |
### Dependency Changes


#### Upgraded Dependencies
| Dependency | Original Version | Current Version | Module |
|------------|------------------|-----------------|--------|
| org.springframework.boot:spring-boot-starter-actuator | 2.3.5.RELEASE | 3.2.12 | spring-petclinic |
| org.springframework.boot:spring-boot-starter-cache | 2.3.5.RELEASE | 3.2.12 | spring-petclinic |
| org.springframework.boot:spring-boot-starter-data-jpa | 2.3.5.RELEASE | 3.2.12 | spring-petclinic |
| org.springframework.boot:spring-boot-starter-web | 2.3.5.RELEASE | 3.2.12 | spring-petclinic |
| org.springframework.boot:spring-boot-starter-validation | 2.3.5.RELEASE | 3.2.12 | spring-petclinic |
| org.springframework.boot:spring-boot-starter-thymeleaf | 2.3.5.RELEASE | 3.2.12 | spring-petclinic |
| org.springframework.boot:spring-boot-starter-test | 2.3.5.RELEASE | 3.2.12 | spring-petclinic |
| com.h2database:h2 | 1.4.200 | 2.2.224 | spring-petclinic |
| org.ehcache:ehcache | 3.8.1 | 3.10.8 | spring-petclinic |
| org.webjars:webjars-locator-core | 0.45 | 0.55 | spring-petclinic |
| org.springframework.boot:spring-boot-devtools | 2.3.5.RELEASE | 3.2.12 | spring-petclinic |
| Java | 8 | 21 | Root Module |

#### Added Dependencies
|   Dependency   | Version | Module |
|----------------|---------|--------|
| com.mysql:mysql-connector-j | 8.3.0 | spring-petclinic |
| jakarta.validation:jakarta.validation-api | 3.0.2 | spring-petclinic |
| jakarta.xml.bind:jakarta.xml.bind-api | 4.0.2 | spring-petclinic |

#### Removed Dependencies
|   Dependency   | Version | Module |
|----------------|---------|--------|
| mysql:mysql-connector-java | 8.0.22 | spring-petclinic |

### Code commits

All code changes have been committed to branch `appmod/java-upgrade-20251124105825`, here are the details:
57 files changed, 91296 insertions(+), 125 deletions(-)

- c19ee21 -- Upgrade project to use `Spring Boot 3.2.x`, `Java 21` using openrewrite.

- 794a880 -- Applied OpenRewrite transformations for Spring Boot 3.2.x and Java 21 upgrade

- af64c54 -- Fixed formatting violations using spring-javaformat:apply

- 1d1c884 -- Fixed H2 schema syntax and updated wro4j plugin for Spring Boot 3.2 compatibility

- e80a0d0 -- Updated wro4j plugin version to 1.10.0 to resolve dependency conflicts

- 6a01951 -- Temporarily disabled wro4j plugin to resolve dependency conflicts

- b482b45 -- Fixed H2 data.sql to use AUTO_INCREMENT properly without explicit IDs
### Potential Issues

#### CVEs
- org.webjars:bootstrap:
  - [**MEDIUM**][CVE-2018-14042](https://github.com/advisories/GHSA-7mvr-5x2g-wfc8): Bootstrap Cross-site Scripting vulnerability
  - [**MEDIUM**][CVE-2016-10735](https://github.com/advisories/GHSA-4p24-vmcr-4gqj): Bootstrap Cross-site Scripting vulnerability
  - [**MEDIUM**][CVE-2018-20676](https://github.com/advisories/GHSA-3mgp-fx93-9xv5): XSS vulnerability that affects bootstrap
  - [**MEDIUM**][CVE-2018-20677](https://github.com/advisories/GHSA-ph58-4vrj-w6hr): bootstrap Cross-site Scripting vulnerability
  - [**MEDIUM**][CVE-2019-8331](https://github.com/advisories/GHSA-9v3m-8fp8-mj99): Bootstrap Vulnerable to Cross-Site Scripting
  - [**MEDIUM**][CVE-2018-14040](https://github.com/advisories/GHSA-3wqf-4x89-9g79): Bootstrap vulnerable to Cross-Site Scripting (XSS)
