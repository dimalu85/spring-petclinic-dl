# Spring PetClinic Modernization Plan

## Executive Summary

This document outlines the comprehensive plan to upgrade the Spring PetClinic application from legacy versions to modern, secure, and supported technology stack.

### Current State Assessment

**Current Technology Stack:**
- **Java Version:** 1.8 (Java 8)
- **Spring Boot Version:** 2.3.5.RELEASE
- **Build Tool:** Maven
- **Database:** H2 (in-memory), MySQL support
- **Web Dependencies:** Bootstrap 3.3.6, jQuery 2.2.4, jQuery UI 1.11.4
- **Template Engine:** Thymeleaf
- **Testing Framework:** JUnit 5 (vintage engine excluded)

**Key Dependencies:**
- Spring Data JPA
- Spring Actuator
- Spring Cache (EhCache)
- Javax Cache API
- MySQL Connector
- Webjars (Bootstrap, jQuery, jQuery UI)
- Spring DevTools

**Critical Issues Identified:**
1. Java 8 is end-of-life and no longer receives public security updates
2. Spring Boot 2.3.x reached EOL on May 21, 2021
3. Old versions of frontend libraries (Bootstrap 3, jQuery 2)
4. `javax.*` namespace needs migration to `jakarta.*` for Jakarta EE 9+
5. MySQL connector may have known vulnerabilities
6. Outdated webjars and frontend dependencies

## Target State

**Target Technology Stack:**
- **Java Version:** 21 (LTS - Long Term Support until September 2028)
- **Spring Boot Version:** 3.2.x (latest stable 3.x release)
- **Jakarta EE:** 9+ (namespace migration from javax to jakarta)
- **Database:** H2 2.x, MySQL 8.x compatible
- **Web Dependencies:** Bootstrap 5.x, modern jQuery
- **Template Engine:** Thymeleaf 3.1.x
- **Testing Framework:** JUnit 5 (Jupiter)

## Migration Strategy

### Phase 1: Environment Preparation and Analysis

#### 1.1 Backup and Version Control
- ✅ Current code is in git repository (branch: appmod/java-upgrade-20251124105825)
- Create backup tags before major changes
- Ensure clean working directory before starting

#### 1.2 Dependency Vulnerability Analysis
- Run OWASP Dependency-Check to identify CVEs
- Run Maven dependency:tree to analyze dependency graph
- Document all identified vulnerabilities
- Prioritize critical and high-severity CVEs

**Tools to Use:**
```bash
# OWASP Dependency Check
mvn org.owasp:dependency-check-maven:check

# Dependency tree analysis
mvn dependency:tree

# Check for outdated dependencies
mvn versions:display-dependency-updates
```

#### 1.3 Test Baseline Establishment
- Run all existing tests to establish baseline
- Document test coverage metrics
- Identify any failing tests in current state

### Phase 2: Java Platform Upgrade

#### 2.1 Upgrade Java 8 → Java 17 (Intermediate Step)
**Rationale:** Java 17 is LTS and provides a safer intermediate step before Java 21

**Breaking Changes to Address:**
- Remove Java EE modules (JAXB, Activation, etc.) - now separate dependencies
- Update deprecated API usage
- Address module system considerations
- Review reflection and serialization changes

**Changes Required:**
```xml
<java.version>17</java.version>
```

**Testing:**
- Compile with Java 17
- Run all unit tests
- Run integration tests
- Verify application startup

**Reference:** [Java 17 Migration Guide](https://docs.oracle.com/en/java/javase/17/migrate/)

#### 2.2 Upgrade Java 17 → Java 21
**Rationale:** Java 21 is the latest LTS with support until 2028

**New Features to Consider:**
- Virtual Threads (Project Loom) - for improved concurrency
- Pattern Matching enhancements
- Record Patterns
- Sequenced Collections

**Changes Required:**
```xml
<java.version>21</java.version>
```

**Testing:**
- Compile with Java 21
- Run all tests
- Performance benchmarking
- Verify no runtime issues

**Reference:** [Java 21 Release Notes](https://docs.oracle.com/en/java/javase/21/migrate/)

### Phase 3: Spring Boot and Framework Upgrade

#### 3.1 Spring Boot 2.3.x → 2.7.x (Intermediate Step)
**Rationale:** Spring Boot 2.7 is the last 2.x version and prepares for 3.x migration

**Key Changes:**
- Update parent version to 2.7.x
- Fix deprecated API usage warnings
- Update configuration properties
- Test thoroughly before 3.x migration

**Changes Required:**
```xml
<parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>2.7.18</version> <!-- Latest 2.7.x -->
</parent>
```

**Testing:**
- Run all tests
- Verify actuator endpoints
- Check data JPA operations
- Test cache functionality

#### 3.2 Spring Boot 2.7.x → 3.2.x (Major Migration)
**Rationale:** Spring Boot 3.x provides modern features, security updates, and Jakarta EE 9+ support

**Breaking Changes:**
1. **Namespace Migration:** javax.* → jakarta.*
   - javax.persistence → jakarta.persistence
   - javax.validation → jakarta.validation
   - javax.servlet → jakarta.servlet

2. **Minimum Java Version:** Java 17+ required

3. **Configuration Property Changes:**
   - Some properties renamed or removed
   - Review application.properties

4. **Dependency Updates:**
   - Update all Spring dependencies
   - Update third-party libraries for compatibility

5. **Database Driver Updates:**
   - mysql-connector-java → mysql-connector-j (new artifact)

**Changes Required:**
```xml
<parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>3.2.0</version>
</parent>
```

**Code Changes:**
- Find and replace: import javax.persistence → import jakarta.persistence
- Find and replace: import javax.validation → import jakarta.validation
- Update @Entity, @Table, @Column annotations
- Update validation annotations
- Update servlet filters and listeners

**Testing:**
- Comprehensive test suite execution
- Integration testing
- Actuator endpoint verification
- Database operations testing

**Reference:** [Spring Boot 3.0 Migration Guide](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-3.0-Migration-Guide)

### Phase 4: Dependency Modernization

#### 4.1 Database Dependencies
**Current:**
- H2 (version managed by Spring Boot)
- mysql-connector-java

**Target:**
- H2 2.x (latest)
- mysql-connector-j (new MySQL connector)

**Changes Required:**
```xml
<dependency>
    <groupId>com.mysql</groupId>
    <artifactId>mysql-connector-j</artifactId>
    <scope>runtime</scope>
</dependency>
```

#### 4.2 Cache Dependencies
**Current:**
- javax.cache:cache-api
- org.ehcache:ehcache

**Target:**
- jakarta.cache:jakarta.cache-api (if needed)
- org.ehcache:ehcache (updated version compatible with Jakarta)

#### 4.3 Frontend Dependencies (Webjars)
**Current:**
- Bootstrap 3.3.6 (EOL)
- jQuery 2.2.4 (old)
- jQuery UI 1.11.4 (old)

**Target:**
- Bootstrap 5.x (latest stable)
- jQuery 3.x (latest)
- Consider modern alternatives

**Note:** This may require template updates if Bootstrap 3 → 5 introduces breaking changes

#### 4.4 Build and Quality Tools
**Updates Required:**
- Maven Checkstyle Plugin → latest
- Checkstyle → latest version
- JaCoCo → latest version
- Spring Java Format → latest
- wro4j → may need replacement with more modern tool

### Phase 5: Database Schema Compatibility

#### 5.1 H2 Database Schema Updates
**Issue Identified:** H2 syntax compatibility
- Previous fix applied: IDENTITY → AUTO_INCREMENT

**Additional Checks:**
- Review schema.sql for H2 2.x compatibility
- Test data loading
- Verify foreign key constraints
- Check index definitions

#### 5.2 MySQL Schema Updates
**Checks Required:**
- Verify MySQL 8.x compatibility
- Check character set and collation settings
- Validate stored procedures (if any)

### Phase 6: Code Quality and Security

#### 6.1 CVE Remediation
**Process:**
1. Run OWASP Dependency-Check
2. Document all CVEs with severity ratings
3. Update dependencies to fix vulnerabilities
4. Re-scan to verify fixes
5. Document any remaining CVEs with mitigation strategies

**Priority Order:**
1. Critical severity CVEs
2. High severity CVEs
3. Medium severity CVEs
4. Low severity CVEs

#### 6.2 Code Quality Improvements
**Static Analysis:**
- Run SpotBugs for bug detection
- Run PMD for code quality issues
- Run SonarQube (if available) for comprehensive analysis

**Best Practices Review:**
- Ensure proper exception handling
- Review security configurations
- Check for proper resource cleanup
- Validate input validation coverage

#### 6.3 Architecture Review
**Current Architecture:**
- Layered architecture (Controller → Service → Repository)
- Domain model in separate package
- Clear separation of concerns

**Improvements to Consider:**
- Add OpenAPI/Swagger documentation
- Improve observability (metrics, tracing)
- Add health checks for dependencies
- Consider adding validation layers

### Phase 7: Testing Strategy

#### 7.1 Unit Testing
**Existing Tests:**
- Owner controller tests
- Pet controller tests
- Visit controller tests
- Vet controller tests
- Model validation tests
- Service layer tests

**Test Execution:**
```bash
mvn test
```

**Coverage Goals:**
- Maintain or improve current coverage
- Target: >80% line coverage
- Target: >70% branch coverage

#### 7.2 Integration Testing
**Existing:**
- PetclinicIntegrationTests

**Enhancements:**
- Add database integration tests
- Add cache integration tests
- Add REST API integration tests

#### 7.3 Performance Testing
**Tools:**
- JMeter test plan exists (petclinic_test_plan.jmx)

**Tests:**
- Load testing after migration
- Compare performance metrics (before vs after)
- Memory usage monitoring
- Startup time comparison

### Phase 8: Documentation

#### 8.1 Migration Documentation
**Files to Maintain:**
- `plan.md` (this file) - Migration strategy
- `progress.md` - Detailed change log with commits

**Required Documentation:**
- Each major change with rationale
- Breaking changes and fixes
- CVE findings and remediation
- Test results
- Performance impact analysis

#### 8.2 Code Documentation
**Updates Required:**
- Update README.md with new Java/Spring Boot versions
- Update build instructions
- Update deployment instructions
- Document any new features or changes

### Phase 9: Commit Strategy

#### 9.1 Granular Commits
**Commit Structure:**
Each commit should be:
- Atomic (single logical change)
- Reversible (can be reverted safely)
- Verifiable (includes test validation)

**Commit Message Format:**
```
<type>: <short description>

<detailed description>
<rationale>
<testing performed>

References: <links to documentation>
```

**Commit Types:**
- `chore`: Dependency updates, build configuration
- `feat`: New features
- `fix`: Bug fixes, CVE remediation
- `refactor`: Code improvements without behavior changes
- `docs`: Documentation updates
- `test`: Test additions or modifications

#### 9.2 Example Commits

**Example 1:**
```
chore: upgrade Java from 8 to 17

Update java.version property in pom.xml to Java 17.
Java 17 is LTS with support until September 2026.

Changes:
- Set java.version to 17
- Verified compilation
- All tests pass

References:
- https://docs.oracle.com/en/java/javase/17/migrate/
```

**Example 2:**
```
chore: upgrade Spring Boot from 2.3.5 to 2.7.18

Update to latest Spring Boot 2.x version as intermediate step
before migrating to Spring Boot 3.x. This version includes
security fixes and prepares for 3.x migration.

Changes:
- Updated spring-boot-starter-parent version
- Verified all tests pass
- Validated actuator endpoints

References:
- https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-2.7-Release-Notes
```

**Example 3:**
```
fix: remediate critical CVE-XXXX-XXXX in mysql-connector

Update mysql-connector-java to version X.X.X to address
critical SQL injection vulnerability (CVE-XXXX-XXXX).

CVSS Score: 9.8 (Critical)
Impact: SQL injection attack possible

Changes:
- Updated mysql-connector-java dependency version
- Re-ran OWASP dependency check
- Verified database connectivity
- All integration tests pass

References:
- https://nvd.nist.gov/vuln/detail/CVE-XXXX-XXXX
- https://dev.mysql.com/doc/relnotes/connector-j/en/
```

## Risk Assessment

### High Risk Areas

1. **Namespace Migration (javax → jakarta)**
   - **Risk:** Breaking changes in all JPA entities, validation
   - **Mitigation:** Systematic find-replace, comprehensive testing
   - **Rollback:** Revert commits, return to 2.7.x

2. **Database Compatibility**
   - **Risk:** Schema incompatibilities with H2 2.x
   - **Mitigation:** Test with embedded H2, backup data
   - **Rollback:** Restore H2 version, restore schema

3. **Frontend Library Updates**
   - **Risk:** Bootstrap 3 → 5 may break templates
   - **Mitigation:** Test all UI pages, visual regression testing
   - **Rollback:** Keep old webjars versions initially

### Medium Risk Areas

1. **Configuration Changes**
   - **Risk:** Properties may be renamed in Spring Boot 3
   - **Mitigation:** Review migration guide, test actuator
   - **Rollback:** Restore old application.properties

2. **Maven Plugin Compatibility**
   - **Risk:** Some plugins may not support Java 21
   - **Mitigation:** Update all plugins, check compatibility
   - **Rollback:** Use older plugin versions if needed

### Low Risk Areas

1. **Business Logic**
   - **Risk:** Minimal, no business logic changes planned
   - **Mitigation:** Comprehensive test coverage
   - **Rollback:** N/A

2. **Build Process**
   - **Risk:** Maven build may need adjustments
   - **Mitigation:** Test build frequently
   - **Rollback:** Restore pom.xml

## Success Criteria

### Functional Requirements
- ✅ All existing features work correctly
- ✅ All existing tests pass
- ✅ Application starts successfully
- ✅ Database operations function properly
- ✅ Web UI renders correctly
- ✅ Actuator endpoints respond correctly

### Non-Functional Requirements
- ✅ No critical or high CVEs in dependencies
- ✅ Performance comparable or better than before
- ✅ Memory usage within acceptable limits
- ✅ Build time reasonable
- ✅ Test coverage maintained or improved

### Documentation Requirements
- ✅ All changes documented in progress.md
- ✅ Commit messages follow convention
- ✅ README updated with new versions
- ✅ CVE findings and remediation documented

## Timeline Estimate

| Phase | Estimated Time | Dependencies |
|-------|---------------|--------------|
| Phase 1: Analysis | 1-2 hours | None |
| Phase 2: Java Upgrade | 2-3 hours | Phase 1 |
| Phase 3: Spring Boot Upgrade | 3-4 hours | Phase 2 |
| Phase 4: Dependency Updates | 2-3 hours | Phase 3 |
| Phase 5: Database Schema | 1-2 hours | Phase 3 |
| Phase 6: Security & Quality | 2-3 hours | Phase 4 |
| Phase 7: Testing | 2-3 hours | All previous |
| Phase 8: Documentation | 1-2 hours | All previous |
| **Total** | **14-22 hours** | - |

## Rollback Strategy

### Immediate Rollback
If critical issues are discovered:
1. Use `git revert` for recent commits
2. Use `git reset --hard` to specific commit if needed
3. Restore from backup tag

### Partial Rollback
If specific changes cause issues:
1. Revert specific commits
2. Fix issues
3. Re-apply changes

### Full Rollback
If migration must be abandoned:
1. Return to main/master branch
2. Create new branch for alternative approach
3. Document lessons learned

## Next Steps

1. ✅ Review and approve this migration plan
2. Run dependency vulnerability scan
3. Create backup git tag
4. Begin Phase 2: Java upgrade
5. Proceed systematically through remaining phases

## References

- [Java 17 Migration Guide](https://docs.oracle.com/en/java/javase/17/migrate/)
- [Java 21 Migration Guide](https://docs.oracle.com/en/java/javase/21/migrate/)
- [Spring Boot 3.0 Migration Guide](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-3.0-Migration-Guide)
- [Spring Boot 2.7 Release Notes](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-2.7-Release-Notes)
- [Jakarta EE 9 Specification](https://jakarta.ee/specifications/platform/9/)
- [OWASP Dependency-Check](https://jeremylong.github.io/DependencyCheck/)
- [MySQL Connector/J Migration](https://dev.mysql.com/doc/connector-j/8.0/en/connector-j-versions.html)

---

**Document Version:** 1.0  
**Date Created:** November 24, 2025  
**Last Updated:** November 24, 2025  
**Author:** Java Legacy Application Upgrade Agent
