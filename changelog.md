
# Change Log for krail-jpa


# [0.9.3](https://github.com/davidsowerby/krail-jpa/tree/0.9.3) (2016-02-18)

## Summary

- Release notes
- Released at version 0.9.3
- update version info
- Merge remote-tracking branch 'origin/develop' into develop
- Fix [24](https://github.com/davidsowerby/krail-jpa/issues/24) Separated from master and prepared  for Travis and Coveralls
- Fix [24](https://github.com/davidsowerby/krail-jpa/issues/24) Separated from master and prepared  for Travis and Coveralls
- See [513](https://github.com/davidsowerby/krail/issues/513) core.guice done
- See [513](https://github.com/davidsowerby/krail/issues/513) core.config done
- Fix [23](https://github.com/davidsowerby/krail-jpa/issues/23) Hardcoded version


## Issues closed

### Fixes
- [23](https://github.com/davidsowerby/krail-jpa/issues/23) build.gradle has hardcoded version
 

### Tasks
- [24](https://github.com/davidsowerby/krail-jpa/issues/24) Travis & Coveralls
 


## Detail

Release notes


---

Released at version 0.9.3

---

update version info


---

Merge remote-tracking branch 'origin/develop' into develop

Conflicts:
	README.md


---

Fix [24](https://github.com/davidsowerby/krail-jpa/issues/24) Separated from master and prepared  for Travis and Coveralls

All steps completed


---

Fix [24](https://github.com/davidsowerby/krail-jpa/issues/24) Separated from master and prepared  for Travis and Coveralls

All steps completed


---

See [513](https://github.com/davidsowerby/krail/issues/513) core.guice done
Corrected package path in groovy folder - had missed out uk.q3c.krail from front of 'core'


---

See [513](https://github.com/davidsowerby/krail/issues/513) core.config done


---

Fix [23](https://github.com/davidsowerby/krail-jpa/issues/23) Hardcoded version

Replaced by read from file


---
---

# [0.9.2](https://github.com/davidsowerby/krail-jpa/tree/0.9.2) (2016-02-13)

## Summary

- Released at version 0.9.2
- Release notes and version.properties generated
- Version files updated
- #Fix 22 Cast solves compile error
- [36](https://github.com/davidsowerby/krail-master/issues/36) rename build file
- [499](https://github.com/davidsowerby/krail/issues/499) krail-testUtil merged back into core
- [509](https://github.com/davidsowerby/krail/issues/509) Reduced duplication of Option handling
- See [503](https://github.com/davidsowerby/krail/issues/503) OptionDao updated to encompass OptionList conversion
- Fix [20](https://github.com/davidsowerby/krail-jpa/issues/20) Missing @Transactionals
- Fix [19](https://github.com/davidsowerby/krail-jpa/issues/19) OptionDaoTest sub-class of core
- Fix #508 restructured packages
- [507](https://github.com/davidsowerby/krail/issues/507) OptionCacheKey is generic
- Fix [18](https://github.com/davidsowerby/krail-jpa/issues/18) SQLInjection vulnerability cleared
- [340](https://github.com/davidsowerby/krail/issues/340) FindBugs analysis complete
- Changes to Service related to [244](https://github.com/davidsowerby/krail/issues/244)
- using MockService based on AbstractService, Executor tests green


## Issues closed

### Fixes
- [18](https://github.com/davidsowerby/krail-jpa/issues/18)  query is potentially vulnerable SQL/JPQL injection
- [20](https://github.com/davidsowerby/krail-jpa/issues/20) UnitOfWork not started errors
 

### Quality
- [19](https://github.com/davidsowerby/krail-jpa/issues/19) Use the same OptionDao test as Krail core
 

### Tasks
- [19](https://github.com/davidsowerby/krail-jpa/issues/19) Use the same OptionDao test as Krail core
 


## Detail

Released at version 0.9.2

---

Release notes and version.properties generated


---

Version files updated


---

#Fix 22 Cast solves compile error


---

[36](https://github.com/davidsowerby/krail-master/issues/36) rename build file

reverted to 'build.gradle' to enable Travis


---

[499](https://github.com/davidsowerby/krail/issues/499) krail-testUtil merged back into core


---

[509](https://github.com/davidsowerby/krail/issues/509) Reduced duplication of Option handling

JpaOptionDao is now JpaOptionDao delegate.  This removes duplicated logic, and also enables OptionDao tests to be inherited.


---

See [503](https://github.com/davidsowerby/krail/issues/503) OptionDao updated to encompass OptionList conversion

OptionDaoTest inherits from core to ensure consistent tests


---

Fix [20](https://github.com/davidsowerby/krail-jpa/issues/20) Missing @Transactionals

Causing UnitOfWork to report that it wasn't started


---

Fix [19](https://github.com/davidsowerby/krail-jpa/issues/19) OptionDaoTest sub-class of core

Tests for InMemoryOptionDao and JpaOptionDao now identical.
Refactoring changes in the core, see [460](https://github.com/davidsowerby/krail/issues/460)


---

Fix #508 restructured packages


---

[507](https://github.com/davidsowerby/krail/issues/507) OptionCacheKey is generic


---

Fix [18](https://github.com/davidsowerby/krail-jpa/issues/18) SQLInjection vulnerability cleared

Pattern and Option DAOs re-written to a common key-value base class.  Using composite primary key in place of surrogate key.


---

[340](https://github.com/davidsowerby/krail/issues/340) FindBugs analysis complete

SQL injection still to fix under [18](https://github.com/davidsowerby/krail-jpa/issues/18)


---

Changes to Service related to [244](https://github.com/davidsowerby/krail/issues/244)


---

using MockService based on AbstractService, Executor tests green


---
---

# [0.9.1](https://github.com/davidsowerby/krail-jpa/tree/0.9.1) (2015-12-30)

## Summary

- Released at version 0.9.1
- Release notes and version.properties generated
- Updated version and version description
- EventBus tutorial complete.
- [480](https://github.com/davidsowerby/krail/issues/480) Change to Services
- see [240](https://github.com/davidsowerby/krail/issues/240) Services redesigned
- See [468](https://github.com/davidsowerby/krail/issues/468) Merged AbstractServiceI18N and AbstractService


## Issues closed
   None

## Detail

Released at version 0.9.1

---

Release notes and version.properties generated

---

Updated version and version description


---

EventBus tutorial complete.

Plus minor Tutorial amends


---

[480](https://github.com/davidsowerby/krail/issues/480) Change to Services

Services and tests updated


---

see [240](https://github.com/davidsowerby/krail/issues/240) Services redesigned


---

See [468](https://github.com/davidsowerby/krail/issues/468) Merged AbstractServiceI18N and AbstractService


---
---

# [0.9.0](https://github.com/davidsowerby/krail-jpa/tree/0.9.0) (2015-08-09)

## Summary

- Released at version 0.9.0
- Release notes and version.properties generated
- Pre-release - update version descriptions and version properties
- Option persistence
- Pre-merge of PatternDao and BundleWriter/Reader
- See [432](https://github.com/davidsowerby/krail/issues/432) Support for Export Keys
- Corrected ```BaseJpaDao.tableName()``` to use name from @Entity and not @Table
- Fix [16](https://github.com/davidsowerby/krail-jpa/issues/16) refactor
- Fix [7](https://github.com/davidsowerby/krail-jpa/issues/7) Casting to EntityManagerImpl
- Fix [14](https://github.com/davidsowerby/krail-jpa/issues/14) Pattern persistence separated from Option
- Fix [12](https://github.com/davidsowerby/krail-jpa/issues/12) OptionJpaDao updating correctly
- Separated OptionContainer from Pattern
- OptionView shows active and selected options sources
- UnitOfWork restarted (when necessary) by EntityManagerProviderOnamiWrapper.
- JpaView test fails intermittently with UnitOfWork not started
- InMemoryContainer added.  ContainerType move to krail core from krail-jpa
- VaadinContainerProvider returns DefaultJpaContainerProvider with correct EntityManagerProvider injected
- Flexible DAO selection (davidsowerby/krail#434 and davidsowerby/krail#435)
- All DAOs now are annotated (for krail core the annotation is @CoreDao).  This makes it possible to configure any future persistence module to provide persistence for Krail core.    All persistence modules should now implement KrailPersistenceModule
- Refactoring
- Persistence and JPA  improvements
- JpaService / DefaultJpaService wrap the PersistenceService - but not yet in use.
- Manual correction of versions - updated version not picked up correctly
- Released at version 0.8.9
- Release notes and version.properties generated


## Issues closed

### Fixes
- [12](https://github.com/davidsowerby/krail-jpa/issues/12) OptionDao_LongInt not updating correctly
 

### Tasks
- [14](https://github.com/davidsowerby/krail-jpa/issues/14) Separate persistence for Pattern
- [16](https://github.com/davidsowerby/krail-jpa/issues/16) refactor uk.q3c.krail.core.user.opt.jpa
 


## Detail

Released at version 0.9.0

---

Release notes and version.properties generated

---

Pre-release - update version descriptions and version properties


---

Option persistence

Adapted for changes made under [454](https://github.com/davidsowerby/krail/issues/454)
Improved persistence tests for Option


---

Pre-merge of PatternDao and BundleWriter/Reader


---

See [432](https://github.com/davidsowerby/krail/issues/432) Support for Export Keys

 BaseJpaDao tableName() renamed entityName(), and corrected, as JPQL uses the entity name


---

Corrected ```BaseJpaDao.tableName()``` to use name from @Entity and not @Table


---

Fix [16](https://github.com/davidsowerby/krail-jpa/issues/16) refactor

Refactored all the packages to make them more consistent


---

Fix [7](https://github.com/davidsowerby/krail-jpa/issues/7) Casting to EntityManagerImpl

Not sure of original cause, but this is no longer a problem.  Workaround removed wherever it had been used


---

Fix [14](https://github.com/davidsowerby/krail-jpa/issues/14) Pattern persistence separated from Option

 Changed to principle of sub-classing ```DatabaseBundleReaderBase``` and ```DatabaseBundleWriterBase```, so that the sub-classes can be added to the bundle sources in ```18NModule```


---

Fix [12](https://github.com/davidsowerby/krail-jpa/issues/12) OptionJpaDao updating correctly

write method was not checking whether OptionCacheKey already exists.  Tests extended


---

Separated OptionContainer from Pattern

Data now loads correctly but issue with Jpa method of storing entity (davidsowerby/krail-jpa#12)


---

OptionView shows active and selected options sources

Renaming to DefaultOptionSource
OptionKey is no longer immutable, but there is a setter only for the default value.  This is useful for setting a common default for groups of options (see ```SourcePanel``` for an example)


---

UnitOfWork restarted (when necessary) by EntityManagerProviderOnamiWrapper.


---

JpaView test fails intermittently with UnitOfWork not started


---

InMemoryContainer added.  ContainerType move to krail core from krail-jpa


---

VaadinContainerProvider returns DefaultJpaContainerProvider with correct EntityManagerProvider injected


---

Flexible DAO selection (davidsowerby/krail#434 and davidsowerby/krail#435)

Supporting the change to selection method.
Standardised use of Optional for the Option framework
Fixed the conversion of Option values to String (so only one column is used for the OptionEntity value)


---

All DAOs now are annotated (for krail core the annotation is @CoreDao).  This makes it possible to configure any future persistence module to provide persistence for Krail core.    All persistence modules should now implement KrailPersistenceModule

  The persistence elements of Option and I18N have been taken out of their respective Guice modules, and placed in a separate InMemoryModule - the latter now represents the equivalent of a persistence module and is therefore readily interchangeable.

  A lot of tests were changed to incorporate TestPersistenceModule (which is just InMemoryModule with some pre-configuration)


---

Refactoring

JpaInstanceConfiguration ```addPrivateBinding()``` changed to ```bind()```
```StandardEntity``` changed to ```EntityBase_LongInt```


---

Persistence and JPA  improvements

Some small changes in Krail core to make Dao structure simpler
Major changes in krail-jpa to provide a single, simplified, transaction-managed generic Dao (```BaseJpaDao```).  krail-jpa also has a simplified API for instance configuration.  This includes removing BlockDao and StatementDao which were not very useful in practice.
Generic Dao can be instantiated for any persistence unit, using annotation identification.
The test-app  adds tests for Dao providers to ensure that bindings are operating correctly


---

JpaService / DefaultJpaService wrap the PersistenceService - but not yet in use.

The PersistenceFilter also needs to be amended for this change


---

Manual correction of versions - updated version not picked up correctly


---

Released at version 0.8.9

---

Release notes and version.properties generated

---
---

# [0.8.9](https://github.com/davidsowerby/krail-jpa/tree/0.8.9) (2015-06-02)

## Summary

- Released at version 0.8.9
- Release notes and version.properties generated
- Version info updated
- OptionKey includes default value, OptionPopup introduced


## Issues closed
   None

## Detail

Released at version 0.8.9

---

Release notes and version.properties generated

---

Version info updated


---

OptionKey includes default value, OptionPopup introduced


---
---

# [0.8.8](https://github.com/davidsowerby/krail-jpa/tree/0.8.8) (2015-05-19)

## Summary

- Released at version 0.8.8
- Release notes and version.properties generated
- Updated version info
- Bintray upload changes
- Update README.md


## Issues closed
   None

## Detail

Released at version 0.8.8

---

Release notes and version.properties generated

---

Updated version info


---

Bintray upload changes

dryRun=true by default (set by krail-master), unless overridden by individual projects


---

Update README.md

---
---

# [0.8.7](https://github.com/davidsowerby/krail-jpa/tree/0.8.7) (2015-04-20)

## Summary

- Released, see tag for version
- Generated Release Notes
- Updated version information
- Refactoring
- Merge branch 'fix-jpa#2' into develop
- Fix [5](https://github.com/davidsowerby/krail-jpa/issues/5) Fix#1 Implementation of DAOs and persistence for Option
- Fix [2](https://github.com/davidsowerby/krail-jpa/issues/2) DAO implementation for I18N patterns
- Fix [5](https://github.com/davidsowerby/krail-jpa/issues/5) Fix#1 Implementation of DAOs and persistence for Option
- Dao constracuted, starting tests
- Fix [5](https://github.com/davidsowerby/krail-jpa/issues/5) Support for multiple persistence units and DAOs
- Corrected version (bug davidsowerby/q3c-gradle#28)
- Released, see tag for version
- Release Notes updates
- Release notes and version.properties generated


## Issues closed

### Tasks
- [2](https://github.com/davidsowerby/krail-jpa/issues/2) Persistence for I18N
- [5](https://github.com/davidsowerby/krail-jpa/issues/5) DAO implementations for multiple persistent units
 


## Detail

Released, see tag for version

---

Generated Release Notes


---

Updated version information


---

Refactoring

BaseJpaPatternDao renamed DefaultJpaPatternDao to be consistent with the rest of Krail.  PersistenceUnitModule made public.


---

Merge branch 'fix-jpa#2' into develop

Conflicts:
	src/test/java/uk/q3c/krail/persist/jpa/TestJpaModule.java
	src/test/resources/META-INF/persistence.xml


---

Fix [5](https://github.com/davidsowerby/krail-jpa/issues/5) Fix#1 Implementation of DAOs and persistence for Option

onami-persist uses Guice Private Modules to enable the use of multiple persistence units.  However, many of its classes are inaccessible for modification, and this prevented binding DAOs through the same mechanism (which would be required of course to ensure that DAOs were pointing at the correct source).  This would not be an issue for Entity-specific DAOs, but precluded the use of generic DOAs.  Onami-persist has therefore been imported as source and modified slightly.  (see Onami notes.md for some detail).

Option is now persistable


---

Fix [2](https://github.com/davidsowerby/krail-jpa/issues/2) DAO implementation for I18N patterns
Also amended the handling of additional bindings in PersistenceUnitModule, via configuration, so that they are correctly bound, annotated and exposed.  This removed the need to sub-class the Option and Pattern DAOs with annotated constructor parameters.


---

Fix [5](https://github.com/davidsowerby/krail-jpa/issues/5) Fix#1 Implementation of DAOs and persistence for Option

onami-persist uses Guice Private Modules to enable the use of multiple persistence units.  However, many of its classes are inaccessible for modification, and this prevented binding DAOs through the same mechanism (which would be required of course to ensure that DAOs were pointing at the correct source).  This would not be an issue for Entity-specific DAOs, but precluded the use of generic DOAs.  Onami-persist has therefore been imported as source and modified slightly.  (see Onami notes.md for some detail).

Option is now persistable


---

Dao constracuted, starting tests


---

Fix [5](https://github.com/davidsowerby/krail-jpa/issues/5) Support for multiple persistence units and DAOs

Apache Onami persist already provides support for multiple persistence units, but makes it difficult to provide generic DAOs linked to the annotations which identify the different PUs.  This is because the binding to annotations is done in a PrivateModule.  The Onami notes.md file provides a brief description of the changes made to the original code.

  The implementations provided by this change enable the use of multiple PUs, and provide generic DAOs to support them.  The base of an entity specific DAO is also provided


---

Corrected version (bug davidsowerby/q3c-gradle#28)


---

Released, see tag for version

---

Release Notes updates


---

Release notes and version.properties generated

---
---

# [0.8.5](https://github.com/davidsowerby/krail-jpa/tree/0.8.5) (2015-03-14)

## Summary

- Released, see tag for version
- Release notes and version.properties generated
- Updated version information
- See [304](https://github.com/davidsowerby/krail/issues/304) Change to logback


## Issues closed
   None

## Detail

Released, see tag for version

---

Release notes and version.properties generated

---

Updated version information


---

See [304](https://github.com/davidsowerby/krail/issues/304) Change to logback

Logging configuration files changed


---
---

# [0.8.4](https://github.com/davidsowerby/krail-jpa/tree/0.8.4) (2015-03-01)

## Summary

- Corrected version
- Released, see tag for version
- Release notes and version.properties generated


## Issues closed
   None

## Detail

Corrected version


---

Released, see tag for version

---

Release notes and version.properties generated

---
---

# [0.8.3](https://github.com/davidsowerby/krail-jpa/tree/0.8.3) (2015-02-16)

## Summary

- Released, see tag for version
- Release notes and version.properties generated
- Update version information
- gitattributes added


## Issues closed
   None

## Detail

Released, see tag for version

---

Release notes and version.properties generated

---

Update version information


---

gitattributes added

To overcome Linux/Windows line ending issues


---
---

# [0.8.2](https://github.com/davidsowerby/krail-jpa/tree/0.8.2) (2015-01-31)

## Summary

- Correct gitignore
- Released, see tag for version
- Refined README files
- Release notes and version.properties generated
- Release notes and version.properties generated
- Set version information
- Updated README files to conform to q3c-gradle format.  See davidsowerby/krail-master#315.
- Fix [3](https://github.com/davidsowerby/krail-jpa/issues/3) Removed IDEA project files from Git


## Issues closed
   None

## Detail

Correct gitignore


---

Released, see tag for version

---

Refined README files


---

Release notes and version.properties generated

---

Release notes and version.properties generated

---

Set version information


---

Updated README files to conform to q3c-gradle format.  See davidsowerby/krail-master#315.


---

Fix [3](https://github.com/davidsowerby/krail-jpa/issues/3) Removed IDEA project files from Git


---
---

# [0.8.1](https://github.com/davidsowerby/krail-jpa/tree/0.8.1) (2015-01-27)

## Summary

- Updated version control file version.properties
- Reset after failed release task
- Moved most of the build to [krail-master](https://github.com/davidsowerby/krail-master)
- Restored multi-project build, regression tests green
- Download logo on README
- Corrected Maven dependency in README
- First release
- first commit


## Issues closed
   None

## Detail

Updated version control file version.properties

---

Reset after failed release task


---

Moved most of the build to [krail-master](https://github.com/davidsowerby/krail-master)


---

Restored multi-project build, regression tests green


---

Download logo on README


---

Corrected Maven dependency in README

---

First release


---

first commit


---
---
