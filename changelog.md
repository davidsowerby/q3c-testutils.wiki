
# Change Log for q3c-testutils


# [0.11.0.3](https://github.com/davidsowerby/q3c-testutils/tree/0.11.0.3) (2017-09-08)

## Summary

- Fix #46 updated to kaytee-plugin 0.18.4.1


## Issues closed

### Fixes
- [46](https://github.com/davidsowerby/q3c-testutils/issues/46) KayTee build: Generate Change Log failed
 


## Detail

Fix #46 updated to kaytee-plugin 0.18.4.1


---
---

# [0.11.0.1](https://github.com/davidsowerby/q3c-testutils/tree/0.11.0.1) (2017-08-30)

## Summary

- Switched off changelog generation, see #46
- Renamed from q3c-testUtil


## Issues closed
   None

## Detail

Switched off changelog generation, see #46


---

Renamed from q3c-testUtil


---
---

# [0.10.0.0.68d40b5](https://github.com/davidsowerby/q3c-testutils/tree/0.10.0.0.68d40b5) (2017-07-26)

## Summary

- Fix #41 Fix #43 version number re-aligned, group changed to uk.q3c.util


## Issues closed

### Quality
- [43](https://github.com/davidsowerby/q3c-testutils/issues/43) Bring version number back in to line
 

### Tasks
- [41](https://github.com/davidsowerby/q3c-testutils/issues/41) Change group to 'uk.q3c.util'
 


## Detail

Fix #41 Fix #43 version number re-aligned, group changed to uk.q3c.util

Previously deprecated TestResource methods removed. Various dependencies updated


---
---

# [0.5.1.3.25b4a86](https://github.com/davidsowerby/q3c-testutils/tree/0.5.1.3.25b4a86) (2017-07-24)

## Summary

- Fix #38 kaytee-plugin to 0.15.3.0
- kaytee-plugin to 0.15.2.0
- kaytee-plugin to 0.15.0.0
- Fix #37 Applied KayTee plugin, removed resulting redundant build steps
- Corrected gitignore
- Corrected gitignore
- Fix #34 Compare with blank lines removed
- Fix #31 create build info file
- Fix #30 Jacoco quality gate
- Fix #29 Quality improvements
- Fix #28 sonar added to build
- Fix #24 Extract integration test
- Fix #25 check dependsOn integrationTest
- Fix #23 Integration tests added
- Fix #22 Versioning plugin
- Merge remote-tracking branch 'origin/develop' into develop
- Fix #20 TestResource corrected
- gradle wrapper was being git ignored
- Added to test build trigger for CI


## Issues closed

### Fixes
- [20](https://github.com/davidsowerby/q3c-testutils/issues/20) TestResourceTest failures on Jenkins
- [38](https://github.com/davidsowerby/q3c-testutils/issues/38) KayTee build: Generate Change Log failed
 

### Quality
- [29](https://github.com/davidsowerby/q3c-testutils/issues/29) Tech debt - first sonar build
 

### Enhancements
- [34](https://github.com/davidsowerby/q3c-testutils/issues/34) File compare ignoring blank lines
 

### Tasks
- [22](https://github.com/davidsowerby/q3c-testutils/issues/22) Build to use Jenkins build number
- [23](https://github.com/davidsowerby/q3c-testutils/issues/23) Add integration tests to build
- [24](https://github.com/davidsowerby/q3c-testutils/issues/24) Extract integration test set up to separate script
- [25](https://github.com/davidsowerby/q3c-testutils/issues/25) gradle check should depend on IntegrationTest
- [28](https://github.com/davidsowerby/q3c-testutils/issues/28) Add sonar into build
- [30](https://github.com/davidsowerby/q3c-testutils/issues/30) Fail on jacoco thresholds
- [31](https://github.com/davidsowerby/q3c-testutils/issues/31) Add step to create build info file 
- [37](https://github.com/davidsowerby/q3c-testutils/issues/37) Clean up build and apply KayTee
 


## Detail

Fix #38 kaytee-plugin to 0.15.3.0


---

kaytee-plugin to 0.15.2.0


---

kaytee-plugin to 0.15.0.0

removed redundantly tracked files (classes folder)


---

Fix #37 Applied KayTee plugin, removed resulting redundant build steps


---

Corrected gitignore


---

Corrected gitignore


---

Fix #34 Compare with blank lines removed

Added FileTestUtil.compareIgnoreBlankLines


---

Fix #31 create build info file


---

Fix #30 Jacoco quality gate

breaks build when thresholds not met.  Currently just outputs failures to shell


---

Fix #29 Quality improvements


---

Fix #28 sonar added to build


---

Fix #24 Extract integration test

Replaced home grown with 3rd party plugin.
 Still some common config, required, but that should be covered by #26


---

Fix #25 check dependsOn integrationTest


---

Fix #23 Integration tests added

Build file modified and dummy tests included


---

Fix #22 Versioning plugin

Script plugin for versioning strategy of major.minor,<jenkins build number>
Requires setting of ext.majorMinorVersion in build.gradle


---

Merge remote-tracking branch 'origin/develop' into develop


---

Fix #20 TestResource corrected

Uses Class.getResource() correctly, all previous methods deprecated and will be removed by v0.9
Tests and test resources refactored to mirror source correctly
Gradle wrapper was being git ignored


---

gradle wrapper was being git ignored


---

Added to test build trigger for CI


---
---

# [0.8.1](https://github.com/davidsowerby/q3c-testutils/tree/0.8.1) (2016-02-13)

## Summary

- Released at version 0.8.1
- Release notes and version.properties generated
- Updated version information
- Fix #18 Removed Guice
- See #17 Tests failed on Travis
- Merge remote-tracking branch 'origin/master'
- Fix #16 Spock tests moved
- Update Readme - badge style only
- Switched from gradlew to gradle
- Update README.md
- Update README.md
- Corrected badge reference again
- Corrected badge reference
- Add gradle wrapper, include jacoco coveralls report in travis.yml
- Added Licence badge
- Added jacoco / coveralls report
- Corrected Bintray key  handling
- Corrected Bintray key  handling
- Re-instated badges fro Travis and Coveralls
- Removed gradle wrapper (confirmed that Travis build still fails when included)
- Re-instated gradle wrapper
- Fix #14 Reverted to 'master' build
- Removed README without extension - did not help with coveralls
- Added README without extension to test coveralls
- Reverted to good build, modified README
- Fix #11 optionally retrieve bintray key
- Fix #11 catch exception on Bintray key not found
- See #9 Gradle wrapper removed
- Released at version 0.8.0
- Release notes and version.properties generated
- Fix #10 bintray upload added
- Fix #8 q3c-gradle added to build file
- Fix #7 Additional methods
- Preparation for Travis
- davidsowerby/krail-master#36 rename build file
- davidsowerby/krail#340 FindBugs analysis complete
- Released at version 0.7.10
- Release notes and version.properties generated
- Manual correction of versions - updated version not picked up correctly
- Released at version 0.7.9
- Release notes and version.properties generated
- Released at version 0.7.9
- Release notes and version.properties generated


## Issues closed

### Fixes
- [11](https://github.com/davidsowerby/q3c-testutils/issues/11) Bintray key not found on Travis
- [16](https://github.com/davidsowerby/q3c-testutils/issues/16) Code coverage incomplete from Jacoco
 

### Tasks
- [10](https://github.com/davidsowerby/q3c-testutils/issues/10) add bintray upload to build.gradle
- [14](https://github.com/davidsowerby/q3c-testutils/issues/14) Revert out of Travis (use master build)
- [18](https://github.com/davidsowerby/q3c-testutils/issues/18) Remove Guice from build
- [5](https://github.com/davidsowerby/q3c-testutils/issues/5) Remove TestUtils
- [7](https://github.com/davidsowerby/q3c-testutils/issues/7) Additional methods
- [8](https://github.com/davidsowerby/q3c-testutils/issues/8) q3c gradle needed in build file
 


## Detail

Released at version 0.8.1

---

Release notes and version.properties generated


---

Updated version information


---

Fix #18 Removed Guice

Added cglib-nodeps as required by Spock


---

See #17 Tests failed on Travis

Caused by absolute file comparison.  Modified tests to take account of running on different platform


---

Merge remote-tracking branch 'origin/master'


---

Fix #16 Spock tests moved

In order to include Spock tests in coverage report, they need to be in the test/groovy folder


---

Update Readme - badge style only

---

Switched from gradlew to gradle


---

Update README.md

---

Update README.md

---

Corrected badge reference again

---

Corrected badge reference

---

Add gradle wrapper, include jacoco coveralls report in travis.yml


---

Added Licence badge


---

Added jacoco / coveralls report


---

Corrected Bintray key  handling


---

Corrected Bintray key  handling


---

Re-instated badges fro Travis and Coveralls


---

Removed gradle wrapper (confirmed that Travis build still fails when included)


---

Re-instated gradle wrapper


---

Fix #14 Reverted to 'master' build

Removed Travis reference from README


---

Removed README without extension - did not help with coveralls


---

Added README without extension to test coveralls


---

Reverted to good build, modified README


---

Fix #11 optionally retrieve bintray key


---

Fix #11 catch exception on Bintray key not found


---

See #9 Gradle wrapper removed


---

Released at version 0.8.0

---

Release notes and version.properties generated


---

Fix #10 bintray upload added


---

Fix #8 q3c-gradle added to build file


---

Fix #7 Additional methods

Also Fix #5 removed TestUtil
Improved testing
Prepared for Travis / Coverall
Version info added for next release


---

Preparation for Travis


---

davidsowerby/krail-master#36 rename build file

reverted to 'build.gradle' to enable Travis


---

davidsowerby/krail#340 FindBugs analysis complete


---

Released at version 0.7.10

---

Release notes and version.properties generated

---

Manual correction of versions - updated version not picked up correctly


---

Released at version 0.7.9

---

Release notes and version.properties generated

---

Released at version 0.7.9

---

Release notes and version.properties generated

---
---

# [0.7.9](https://github.com/davidsowerby/q3c-testutils/tree/0.7.9) (2015-05-19)

## Summary

- Released at version 0.7.9
- Release notes and version.properties generated
- Updated version info
- Bintray upload changes
- Added method to FileTestUtil to enable parital comparison
- Update README.md


## Issues closed
   None

## Detail

Released at version 0.7.9

---

Release notes and version.properties generated

---

Updated version info


---

Bintray upload changes

dryRun=true by default (set by krail-master), unless overridden by individual projects


---

Added method to FileTestUtil to enable parital comparison


---

Update README.md

---
---

# [0.7.8](https://github.com/davidsowerby/q3c-testutils/tree/0.7.8) (2015-04-20)

## Summary

- Released, see tag for version
- Generated Release Notes
- Updated version information
- Corrected version (bug davidsowerby/q3c-gradle#28)
- Released, see tag for version
- Release Notes updates
- Release notes and version.properties generated


## Issues closed
   None

## Detail

Released, see tag for version

---

Generated Release Notes


---

Updated version information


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

# [0.7.6](https://github.com/davidsowerby/q3c-testutils/tree/0.7.6) (2015-03-14)

## Summary

- Released, see tag for version
- Release notes and version.properties generated
- Updated version information
- Added an appender.clear() to the close() method of LogMonitor
- See davidsowerby/krail#304 Change to logback


## Issues closed
   None

## Detail

Released, see tag for version

---

Release notes and version.properties generated

---

Updated version information


---

Added an appender.clear() to the close() method of LogMonitor


---

See davidsowerby/krail#304 Change to logback

LogMonitor reworked to use Logback


---
---

# [0.7.5](https://github.com/davidsowerby/q3c-testutils/tree/0.7.5) (2015-03-01)

## Summary

- Released, see tag for version
- Release notes and version.properties generated
- Updated version information
- Fix #6 Added ClassAcceptFilter to LogMonitor


## Issues closed
   None

## Detail

Released, see tag for version

---

Release notes and version.properties generated

---

Updated version information


---

Fix #6 Added ClassAcceptFilter to LogMonitor

By default the LogMonitor will now only log events from specified classes


---
---

# [0.7.4](https://github.com/davidsowerby/q3c-testutils/tree/0.7.4) (2015-02-16)

## Summary

- Released, see tag for version
- Fix #4 TestResource reworked
- Fix #1 TestResource reworked
- Update version information
- gitattributes added


## Issues closed

### Fixes
- [4](https://github.com/davidsowerby/q3c-testutils/issues/4) Inconsistent test paths
 


## Detail

Released, see tag for version

---

Fix #4 TestResource reworked

The method for identifying the project root is changed to try and accommodate IDEA, Eclipse and Gradle, though unable to test for Eclipse.

Release notes and version.properties generated


---

Fix #1 TestResource reworked

The method for identifying the project root is changed to try and accommodate IDEA, Eclipse and Gradle, though unable to test for Eclipse.


---

Update version information


---

gitattributes added

To overcome Linux/Windows line ending issues


---
---

# [0.7.3](https://github.com/davidsowerby/q3c-testutils/tree/0.7.3) (2015-01-31)

## Summary

- Released, see tag for version
- Refined README files
- Release notes and version.properties generated
- Release notes and version.properties generated
- Merge branch 'master' into develop
- Set version information
- Updated README files to conform to q3c-gradle format.  See davidsowerby/krail-master#315.
- Javadoc
- Fix #3. group now set by this project's build file
- Fix #2. Test utilities moved in from krail
- See davidsowerby/krail#313.  ExampleUtil moved into this project
- Fix #1 Removed IDEA project files from Git


## Issues closed

### Fixes
- [3](https://github.com/davidsowerby/q3c-testutils/issues/3) Group incorrect
 

### Tasks
- [2](https://github.com/davidsowerby/q3c-testutils/issues/2) Bring in test utilities from krail core
 


## Detail

Released, see tag for version

---

Refined README files


---

Release notes and version.properties generated

---

Release notes and version.properties generated

---

Merge branch 'master' into develop

Conflicts:
	.idea/.name


---

Set version information


---

Updated README files to conform to q3c-gradle format.  See davidsowerby/krail-master#315.


---

Javadoc


---

Fix #3. group now set by this project's build file

Overrides the default 'uk.q3c.krail' set by the master build, with 'uk.q3c'


---

Fix #2. Test utilities moved in from krail

FileTestUtil and TesUtils copied in.  Will still need to be deleted from krail, see davidsowerby/krail#314


---

See davidsowerby/krail#313.  ExampleUtil moved into this project


---

Fix #1 Removed IDEA project files from Git


---
---

# [0.7.2](https://github.com/davidsowerby/q3c-testutils/tree/0.7.2) (2015-01-27)

## Summary

- Recovering failed fast-forward during release
- Updated version control file version.properties
- Reset after failed release task
- Restored multi-project build, regression tests green
- Restored multi-project build, regression tests green
- added gradle wrapper
- standardised build
- Merge branch 'master' of https://github.com/davidsowerby/q3c-testUtil
- Changed package to uk.q3c.util instead of uk.q3c.krail - these are general utilities, not related to Krail
- Create README.md
- Tidies up the build
- cleaning up git
- IDEA control files
- pointed version test to demo (was testapp even in demo)
- Completed renaming apart from project names themselves.  All tests green
- Pages renamed to uk.q3c.krail from uk.co.v7
- Upgrade to Vaadin 7.3.4
- LocaleContainer (and therefore DefaultLocaleSelector) list languages in their own locale.  Germany is therefore always Deutsch (Deutschland) regardless of the display locale of the rest of the page
- V7ViewChangeEvent contains fromState and toState.  See #270
- removed eclipse files. Fixes #285
- I18NKey2 developed
- Translate is an interface, default implementation is MapTranslate. see #274
- Correctly eliminates duplicate jars in war
- Testbench changes: navtree allows selection by caption "path"
- Vaadin 7.3.2
- Backed out TestBench 4 changes
- Standardising common Entity interface
- Preparing to swicth to gradle wrapper
- moved TestUtils to src/main instead of src/test
- Merged back from master
- fixes #259
- Cleaning up git for IDEA
- Locale switching tests added, for NavTree and NavMenu.  Difference is sort order noted, see #257
- All existing functional tests pass, but a couple more needed.  All unit tests green.
- Beofre extracting Sitemap interfaces
- Corrected test - log monitor was not being closed
- removed fest.assert from tests, closes #210
- Tests working except for those logging in via Testbench.
- extracted common TestBench code to separate testbench sub-project


## Issues closed
   None

## Detail

Recovering failed fast-forward during release


---

Updated version control file version.properties

---

Reset after failed release task


---

Restored multi-project build, regression tests green


---

Restored multi-project build, regression tests green


---

added gradle wrapper


---

standardised build


---

Merge branch 'master' of https://github.com/davidsowerby/q3c-testUtil


---

Changed package to uk.q3c.util instead of uk.q3c.krail - these are general utilities, not related to Krail


---

Create README.md

---

Tidies up the build


---

cleaning up git


---

IDEA control files


---

pointed version test to demo (was testapp even in demo)


---

Completed renaming apart from project names themselves.  All tests green


---

Pages renamed to uk.q3c.krail from uk.co.v7


---

Upgrade to Vaadin 7.3.4


---

LocaleContainer (and therefore DefaultLocaleSelector) list languages in their own locale.  Germany is therefore always Deutsch (Deutschland) regardless of the display locale of the rest of the page


---

V7ViewChangeEvent contains fromState and toState.  See #270


---

removed eclipse files. Fixes #285


---

I18NKey2 developed


---

Translate is an interface, default implementation is MapTranslate. see #274


---

Correctly eliminates duplicate jars in war
PageObjects used in tests.  Problem with MenuBarElement see #275


---

Testbench changes: navtree allows selection by caption "path"
Added element for IntStepper.
All green


---

Vaadin 7.3.2


---

Backed out TestBench 4 changes
Fixed problem with inconsistent test results, 'cleantest' added to Gradle script


---

Standardising common Entity interface


---

Preparing to swicth to gradle wrapper


---

moved TestUtils to src/main instead of src/test
improved a log message


---

Merged back from master


---

fixes #259


---

Cleaning up git for IDEA


---

Locale switching tests added, for NavTree and NavMenu.  Difference is sort order noted, see #257


---

All existing functional tests pass, but a couple more needed.  All unit tests green.
Closes #245, #253


---

Beofre extracting Sitemap interfaces

---

Corrected test - log monitor was not being closed

---

removed fest.assert from tests, closes #210

---

Tests working except for those logging in via Testbench.
Removed @UIscoped from views, and scoped in them in the module (Direct
only currently, File and Annotation still to do).  see #175

---

extracted common TestBench code to separate testbench sub-project
closes #181
created a separate testUtils sub-project but not used for anything yet
updated README.md

---
---

# [0.11.0.3](https://github.com/davidsowerby/q3c-testutils/tree/0.11.0.3) (2017-09-08)

## Summary

- Fix #46 updated to kaytee-plugin 0.18.4.1


## Issues closed
   None

## Detail

Fix #46 updated to kaytee-plugin 0.18.4.1


---
---

# [0.11.0.1](https://github.com/davidsowerby/q3c-testutils/tree/0.11.0.1) (2017-08-30)

## Summary

- Switched off changelog generation, see #46
- Renamed from q3c-testUtil


## Issues closed
   None

## Detail

Switched off changelog generation, see #46


---

Renamed from q3c-testUtil


---
---

# [0.10.0.0.68d40b5](https://github.com/davidsowerby/q3c-testutils/tree/0.10.0.0.68d40b5) (2017-07-26)

## Summary

- Fix #41 Fix #43 version number re-aligned, group changed to uk.q3c.util


## Issues closed
   None

## Detail

Fix #41 Fix #43 version number re-aligned, group changed to uk.q3c.util

Previously deprecated TestResource methods removed. Various dependencies updated


---
---

# [0.5.1.3.25b4a86](https://github.com/davidsowerby/q3c-testutils/tree/0.5.1.3.25b4a86) (2017-07-24)

## Summary

- Fix #38 kaytee-plugin to 0.15.3.0
- kaytee-plugin to 0.15.2.0
- kaytee-plugin to 0.15.0.0
- Fix #37 Applied KayTee plugin, removed resulting redundant build steps
- Corrected gitignore
- Corrected gitignore
- Fix #34 Compare with blank lines removed
- Fix #31 create build info file
- Fix #30 Jacoco quality gate
- Fix #29 Quality improvements
- Fix #28 sonar added to build
- Fix #24 Extract integration test
- Fix #25 check dependsOn integrationTest
- Fix #23 Integration tests added
- Fix #22 Versioning plugin
- Merge remote-tracking branch 'origin/develop' into develop
- Fix #20 TestResource corrected
- gradle wrapper was being git ignored
- Added to test build trigger for CI


## Issues closed
   None

## Detail

Fix #38 kaytee-plugin to 0.15.3.0


---

kaytee-plugin to 0.15.2.0


---

kaytee-plugin to 0.15.0.0

removed redundantly tracked files (classes folder)


---

Fix #37 Applied KayTee plugin, removed resulting redundant build steps


---

Corrected gitignore


---

Corrected gitignore


---

Fix #34 Compare with blank lines removed

Added FileTestUtil.compareIgnoreBlankLines


---

Fix #31 create build info file


---

Fix #30 Jacoco quality gate

breaks build when thresholds not met.  Currently just outputs failures to shell


---

Fix #29 Quality improvements


---

Fix #28 sonar added to build


---

Fix #24 Extract integration test

Replaced home grown with 3rd party plugin.
 Still some common config, required, but that should be covered by #26


---

Fix #25 check dependsOn integrationTest


---

Fix #23 Integration tests added

Build file modified and dummy tests included


---

Fix #22 Versioning plugin

Script plugin for versioning strategy of major.minor,<jenkins build number>
Requires setting of ext.majorMinorVersion in build.gradle


---

Merge remote-tracking branch 'origin/develop' into develop


---

Fix #20 TestResource corrected

Uses Class.getResource() correctly, all previous methods deprecated and will be removed by v0.9
Tests and test resources refactored to mirror source correctly
Gradle wrapper was being git ignored


---

gradle wrapper was being git ignored


---

Added to test build trigger for CI


---
---

# [0.8.1](https://github.com/davidsowerby/q3c-testutils/tree/0.8.1) (2016-02-13)

## Summary

- Released at version 0.8.1
- Release notes and version.properties generated
- Updated version information
- Fix #18 Removed Guice
- See #17 Tests failed on Travis
- Merge remote-tracking branch 'origin/master'
- Fix #16 Spock tests moved
- Update Readme - badge style only
- Switched from gradlew to gradle
- Update README.md
- Update README.md
- Corrected badge reference again
- Corrected badge reference
- Add gradle wrapper, include jacoco coveralls report in travis.yml
- Added Licence badge
- Added jacoco / coveralls report
- Corrected Bintray key  handling
- Corrected Bintray key  handling
- Re-instated badges fro Travis and Coveralls
- Removed gradle wrapper (confirmed that Travis build still fails when included)
- Re-instated gradle wrapper
- Fix #14 Reverted to 'master' build
- Removed README without extension - did not help with coveralls
- Added README without extension to test coveralls
- Reverted to good build, modified README
- Fix #11 optionally retrieve bintray key
- Fix #11 catch exception on Bintray key not found
- See #9 Gradle wrapper removed
- Released at version 0.8.0
- Release notes and version.properties generated
- Fix #10 bintray upload added
- Fix #8 q3c-gradle added to build file
- Fix #7 Additional methods
- Preparation for Travis
- davidsowerby/krail-master#36 rename build file
- davidsowerby/krail#340 FindBugs analysis complete
- Released at version 0.7.10
- Release notes and version.properties generated
- Manual correction of versions - updated version not picked up correctly
- Released at version 0.7.9
- Release notes and version.properties generated
- Released at version 0.7.9
- Release notes and version.properties generated


## Issues closed
   None

## Detail

Released at version 0.8.1

---

Release notes and version.properties generated


---

Updated version information


---

Fix #18 Removed Guice

Added cglib-nodeps as required by Spock


---

See #17 Tests failed on Travis

Caused by absolute file comparison.  Modified tests to take account of running on different platform


---

Merge remote-tracking branch 'origin/master'


---

Fix #16 Spock tests moved

In order to include Spock tests in coverage report, they need to be in the test/groovy folder


---

Update Readme - badge style only

---

Switched from gradlew to gradle


---

Update README.md

---

Update README.md

---

Corrected badge reference again

---

Corrected badge reference

---

Add gradle wrapper, include jacoco coveralls report in travis.yml


---

Added Licence badge


---

Added jacoco / coveralls report


---

Corrected Bintray key  handling


---

Corrected Bintray key  handling


---

Re-instated badges fro Travis and Coveralls


---

Removed gradle wrapper (confirmed that Travis build still fails when included)


---

Re-instated gradle wrapper


---

Fix #14 Reverted to 'master' build

Removed Travis reference from README


---

Removed README without extension - did not help with coveralls


---

Added README without extension to test coveralls


---

Reverted to good build, modified README


---

Fix #11 optionally retrieve bintray key


---

Fix #11 catch exception on Bintray key not found


---

See #9 Gradle wrapper removed


---

Released at version 0.8.0

---

Release notes and version.properties generated


---

Fix #10 bintray upload added


---

Fix #8 q3c-gradle added to build file


---

Fix #7 Additional methods

Also Fix #5 removed TestUtil
Improved testing
Prepared for Travis / Coverall
Version info added for next release


---

Preparation for Travis


---

davidsowerby/krail-master#36 rename build file

reverted to 'build.gradle' to enable Travis


---

davidsowerby/krail#340 FindBugs analysis complete


---

Released at version 0.7.10

---

Release notes and version.properties generated

---

Manual correction of versions - updated version not picked up correctly


---

Released at version 0.7.9

---

Release notes and version.properties generated

---

Released at version 0.7.9

---

Release notes and version.properties generated

---
---

# [0.7.9](https://github.com/davidsowerby/q3c-testutils/tree/0.7.9) (2015-05-19)

## Summary

- Released at version 0.7.9
- Release notes and version.properties generated
- Updated version info
- Bintray upload changes
- Added method to FileTestUtil to enable parital comparison
- Update README.md


## Issues closed
   None

## Detail

Released at version 0.7.9

---

Release notes and version.properties generated

---

Updated version info


---

Bintray upload changes

dryRun=true by default (set by krail-master), unless overridden by individual projects


---

Added method to FileTestUtil to enable parital comparison


---

Update README.md

---
---

# [0.7.8](https://github.com/davidsowerby/q3c-testutils/tree/0.7.8) (2015-04-20)

## Summary

- Released, see tag for version
- Generated Release Notes
- Updated version information
- Corrected version (bug davidsowerby/q3c-gradle#28)
- Released, see tag for version
- Release Notes updates
- Release notes and version.properties generated


## Issues closed
   None

## Detail

Released, see tag for version

---

Generated Release Notes


---

Updated version information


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

# [0.7.6](https://github.com/davidsowerby/q3c-testutils/tree/0.7.6) (2015-03-14)

## Summary

- Released, see tag for version
- Release notes and version.properties generated
- Updated version information
- Added an appender.clear() to the close() method of LogMonitor
- See davidsowerby/krail#304 Change to logback


## Issues closed
   None

## Detail

Released, see tag for version

---

Release notes and version.properties generated

---

Updated version information


---

Added an appender.clear() to the close() method of LogMonitor


---

See davidsowerby/krail#304 Change to logback

LogMonitor reworked to use Logback


---
---

# [0.7.5](https://github.com/davidsowerby/q3c-testutils/tree/0.7.5) (2015-03-01)

## Summary

- Released, see tag for version
- Release notes and version.properties generated
- Updated version information
- Fix #6 Added ClassAcceptFilter to LogMonitor


## Issues closed
   None

## Detail

Released, see tag for version

---

Release notes and version.properties generated

---

Updated version information


---

Fix #6 Added ClassAcceptFilter to LogMonitor

By default the LogMonitor will now only log events from specified classes


---
---

# [0.7.4](https://github.com/davidsowerby/q3c-testutils/tree/0.7.4) (2015-02-16)

## Summary

- Released, see tag for version
- Fix #4 TestResource reworked
- Fix #1 TestResource reworked
- Update version information
- gitattributes added


## Issues closed
   None

## Detail

Released, see tag for version

---

Fix #4 TestResource reworked

The method for identifying the project root is changed to try and accommodate IDEA, Eclipse and Gradle, though unable to test for Eclipse.

Release notes and version.properties generated


---

Fix #1 TestResource reworked

The method for identifying the project root is changed to try and accommodate IDEA, Eclipse and Gradle, though unable to test for Eclipse.


---

Update version information


---

gitattributes added

To overcome Linux/Windows line ending issues


---
---

# [0.7.3](https://github.com/davidsowerby/q3c-testutils/tree/0.7.3) (2015-01-31)

## Summary

- Released, see tag for version
- Refined README files
- Release notes and version.properties generated
- Release notes and version.properties generated
- Merge branch 'master' into develop
- Set version information
- Updated README files to conform to q3c-gradle format.  See davidsowerby/krail-master#315.
- Javadoc
- Fix #3. group now set by this project's build file
- Fix #2. Test utilities moved in from krail
- See davidsowerby/krail#313.  ExampleUtil moved into this project
- Fix #1 Removed IDEA project files from Git


## Issues closed
   None

## Detail

Released, see tag for version

---

Refined README files


---

Release notes and version.properties generated

---

Release notes and version.properties generated

---

Merge branch 'master' into develop

Conflicts:
	.idea/.name


---

Set version information


---

Updated README files to conform to q3c-gradle format.  See davidsowerby/krail-master#315.


---

Javadoc


---

Fix #3. group now set by this project's build file

Overrides the default 'uk.q3c.krail' set by the master build, with 'uk.q3c'


---

Fix #2. Test utilities moved in from krail

FileTestUtil and TesUtils copied in.  Will still need to be deleted from krail, see davidsowerby/krail#314


---

See davidsowerby/krail#313.  ExampleUtil moved into this project


---

Fix #1 Removed IDEA project files from Git


---
---

# [0.7.2](https://github.com/davidsowerby/q3c-testutils/tree/0.7.2) (2015-01-27)

## Summary

- Recovering failed fast-forward during release
- Updated version control file version.properties
- Reset after failed release task
- Restored multi-project build, regression tests green
- Restored multi-project build, regression tests green
- added gradle wrapper
- standardised build
- Merge branch 'master' of https://github.com/davidsowerby/q3c-testUtil
- Changed package to uk.q3c.util instead of uk.q3c.krail - these are general utilities, not related to Krail
- Create README.md
- Tidies up the build
- cleaning up git
- IDEA control files
- pointed version test to demo (was testapp even in demo)
- Completed renaming apart from project names themselves.  All tests green
- Pages renamed to uk.q3c.krail from uk.co.v7
- Upgrade to Vaadin 7.3.4
- LocaleContainer (and therefore DefaultLocaleSelector) list languages in their own locale.  Germany is therefore always Deutsch (Deutschland) regardless of the display locale of the rest of the page
- V7ViewChangeEvent contains fromState and toState.  See #270
- removed eclipse files. Fixes #285
- I18NKey2 developed
- Translate is an interface, default implementation is MapTranslate. see #274
- Correctly eliminates duplicate jars in war
- Testbench changes: navtree allows selection by caption "path"
- Vaadin 7.3.2
- Backed out TestBench 4 changes
- Standardising common Entity interface
- Preparing to swicth to gradle wrapper
- moved TestUtils to src/main instead of src/test
- Merged back from master
- fixes #259
- Cleaning up git for IDEA
- Locale switching tests added, for NavTree and NavMenu.  Difference is sort order noted, see #257
- All existing functional tests pass, but a couple more needed.  All unit tests green.
- Beofre extracting Sitemap interfaces
- Corrected test - log monitor was not being closed
- removed fest.assert from tests, closes #210
- Tests working except for those logging in via Testbench.
- extracted common TestBench code to separate testbench sub-project


## Issues closed
   None

## Detail

Recovering failed fast-forward during release


---

Updated version control file version.properties

---

Reset after failed release task


---

Restored multi-project build, regression tests green


---

Restored multi-project build, regression tests green


---

added gradle wrapper


---

standardised build


---

Merge branch 'master' of https://github.com/davidsowerby/q3c-testUtil


---

Changed package to uk.q3c.util instead of uk.q3c.krail - these are general utilities, not related to Krail


---

Create README.md

---

Tidies up the build


---

cleaning up git


---

IDEA control files


---

pointed version test to demo (was testapp even in demo)


---

Completed renaming apart from project names themselves.  All tests green


---

Pages renamed to uk.q3c.krail from uk.co.v7


---

Upgrade to Vaadin 7.3.4


---

LocaleContainer (and therefore DefaultLocaleSelector) list languages in their own locale.  Germany is therefore always Deutsch (Deutschland) regardless of the display locale of the rest of the page


---

V7ViewChangeEvent contains fromState and toState.  See #270


---

removed eclipse files. Fixes #285


---

I18NKey2 developed


---

Translate is an interface, default implementation is MapTranslate. see #274


---

Correctly eliminates duplicate jars in war
PageObjects used in tests.  Problem with MenuBarElement see #275


---

Testbench changes: navtree allows selection by caption "path"
Added element for IntStepper.
All green


---

Vaadin 7.3.2


---

Backed out TestBench 4 changes
Fixed problem with inconsistent test results, 'cleantest' added to Gradle script


---

Standardising common Entity interface


---

Preparing to swicth to gradle wrapper


---

moved TestUtils to src/main instead of src/test
improved a log message


---

Merged back from master


---

fixes #259


---

Cleaning up git for IDEA


---

Locale switching tests added, for NavTree and NavMenu.  Difference is sort order noted, see #257


---

All existing functional tests pass, but a couple more needed.  All unit tests green.
Closes #245, #253


---

Beofre extracting Sitemap interfaces

---

Corrected test - log monitor was not being closed

---

removed fest.assert from tests, closes #210

---

Tests working except for those logging in via Testbench.
Removed @UIscoped from views, and scoped in them in the module (Direct
only currently, File and Annotation still to do).  see #175

---

extracted common TestBench code to separate testbench sub-project
closes #181
created a separate testUtils sub-project but not used for anything yet
updated README.md

---
---
