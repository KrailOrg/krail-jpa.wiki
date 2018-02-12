
# Change Log for krail-jpa


# [0.14.0.0](https://github.com/davidsowerby/krail-jpa/tree/) (2018-02-12)

## Summary

- Finalised build.gradle
- Some tests @ignored to allow release at 0.14.0.0.  Readme declares this library out of support
- Removed JPAContainer from build.gradle
- See [35](https://github.com/davidsowerby/krail-jpa/issues/35) Workaround for missing property - provide a Bintray API key (dummy will suffice), in gradle.properties
- Removed all references to ContainerProvider, no longer required since Krail upgrade to Vaadin 8
- Updated to latest option-api and config-api
- version to 0.14.0.0


## Issues closed

### Tasks
- [9](https://github.com/davidsowerby/krail-jpa/issues/9) JpaContainerProvider should support other EntityProviders
 


## Detail

Finalised build.gradle


---

Some tests @ignored to allow release at 0.14.0.0.  Readme declares this library out of support


---

Removed JPAContainer from build.gradle


---

See [35](https://github.com/davidsowerby/krail-jpa/issues/35) Workaround for missing property - provide a Bintray API key (dummy will suffice), in gradle.properties

Note added to Readme under **Build**


---

Removed all references to ContainerProvider, no longer required since Krail upgrade to Vaadin 8

Fix [9](https://github.com/davidsowerby/krail-jpa/issues/9) No longer relevant


---

Updated to latest option-api and config-api


---

version to 0.14.0.0


---
---

# [0.13.0.0-v7compat+1](https://github.com/davidsowerby/krail-jpa/tree/0.13.0.0-v7compat+1) (2017-10-03)

## Summary

- Updatedrelease notes, diabld merge to master (not required)
- version to 0.13.0.0 in line with krail.  Kotlin plugin removed. Kaytee plugin updated
- Updated version
- All tests green using vaadin 7 compatibility imports


## Issues closed
   None

## Detail

Updatedrelease notes, diabld merge to master (not required)


---

version to 0.13.0.0 in line with krail.  Kotlin plugin removed. Kaytee plugin updated


---

Updated version


---

All tests green using vaadin 7 compatibility imports

- JPAContainer 4.0.0
- krail 0.11.0.0.x.x


---
---

# [0.10.1.0](https://github.com/davidsowerby/krail-jpa/tree/0.10.1.0) (2017-08-31)

## Summary

- Updated krail, and kaytee-plugin dependencies
- krail testCompile dependency to 0.9.10.22
- krail testCompile dependency to 0.9.10.21
- Updated option-api
- Switched to option-api from option-persist-api (these have been combined)
- Krail to 0.9.10.18  Krail core required only for tests.
- Krail to 0.9.10.17
- Krail to 0.9.10.16
- Krail to 0.9.10.10  Moved JPAContainer interfaces back to this project, VaadinContainerPrvider is parameterised
- Krail to 0.9.10.9  Moved JPAContainer interfaces to the core Krail project, this project should no longer need to depend on Krail directly
- Krail to 0.9.10.8
- Krail to 0.9.10.7
- Krail to 0.9.10.6
- Krail to 0.9.10.5
- Krail to 0.9.10.4
- Krail to 0.9.10.3
- Krail to 0.9.10.2
- Krail to 0.910.1


## Issues closed
   None

## Detail

Updated krail, and kaytee-plugin dependencies


---

krail testCompile dependency to 0.9.10.22


---

krail testCompile dependency to 0.9.10.21


---

Updated option-api


---

Switched to option-api from option-persist-api (these have been combined)


---

Krail to 0.9.10.18  Krail core required only for tests.


---

Krail to 0.9.10.17


---

Krail to 0.9.10.16


---

Krail to 0.9.10.10  Moved JPAContainer interfaces back to this project, VaadinContainerPrvider is parameterised


---

Krail to 0.9.10.9  Moved JPAContainer interfaces to the core Krail project, this project should no longer need to depend on Krail directly


---

Krail to 0.9.10.8


---

Krail to 0.9.10.7


---

Krail to 0.9.10.6


---

Krail to 0.9.10.5


---

Krail to 0.9.10.4


---

Krail to 0.9.10.3


---

Krail to 0.9.10.2


---

Krail to 0.910.1


---
---

# [0.10.0.0.e9951da](https://github.com/davidsowerby/krail-jpa/tree/0.10.0.0.e9951da) (2017-07-27)

## Summary

- Fix [27](https://github.com/davidsowerby/krail-jpa/issues/27) MycilaTestRunner replaced.  Also Fix [26](https://github.com/davidsowerby/krail-jpa/issues/26) update EclipseLink
- removve iml
- remove iml file from Git
- gitignore corrected


## Issues closed

### Quality
- [27](https://github.com/davidsowerby/krail-jpa/issues/27) replace MycilaTestRunner with MockitoTestrunner
 

### Tasks
- [21](https://github.com/davidsowerby/krail-jpa/issues/21) Eclipselink 2.6.2
- [26](https://github.com/davidsowerby/krail-jpa/issues/26) org.eclipse.persistence:eclipselink 2.6.3
 


## Detail

Fix [27](https://github.com/davidsowerby/krail-jpa/issues/27) MycilaTestRunner replaced.  Also Fix [26](https://github.com/davidsowerby/krail-jpa/issues/26) update EclipseLink

Also Fix [21](https://github.com/davidsowerby/krail-jpa/issues/21) is older version than [26](https://github.com/davidsowerby/krail-jpa/issues/26)


---

removve iml


---

remove iml file from Git


---

gitignore corrected


---
---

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
