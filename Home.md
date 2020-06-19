## Changelog

 Version | Date | Description
 ------- | ---- | -----------
 0.0.1  | 06.07.2013 | First alpha Version
 0.0.2  | 21.09.2013 | beta Version (full basic feature implementation)
 0.0.3  | 01.01.2014 | beta Version (basic features + authorization + workflows + rules)
 0.0.4  | 20.03.2014 | full featured version (replication, attribute- and beandef-extensions QueryResult, RuleAttribute, many refactorings)
 0.0.4b | 11.05.2014 | lots of corrections, partially working on android
 0.0.4c | 25.05.2014 | classloader transformation changed to enable loading persistence.xml through EclipseLink and OpenJPA
 0.0.5  | 01.06.2014 | supporting non-jpa-persistence-providers like ebean, ormlite through NanoEntityManagerFactory
 0.1.0  | 29.06.2014 | supporting non-jpa-persistence-providers like ebean, ormlite through NanoEntityManagerFactory
 0.6.0  | 13.07.2014 | using websockets to support rich client gui interactions
 0.7.0a | 01.11.2014 | new plugin interface on beandefintions (path changed to 'presentation'). specified rules and actions are 						pluggable into beandef or attributedef now.
 0.7.0b | 09.11.2014 | gui fading, offline message, web-cache through manifest, testing batoo-jpa
 0.7.0c | 15.11.2014 | reverse-engineering with openjpa support, jar resolving enhanced
 0.7.0d | 11.01.2015 | auto creating new databases through an equal named sql file
 0.7.0e | 27.03.2015 | attachments extended
 0.7.0f | 10.05.2015 | new: RESTful service access, mouseclick access on dependency listeners
 0.7.0g | 17.05.2015 | new: Secure Attributes: hashes or encrypts attribute values on runtime
 0.7.0h | 17.10.2015 | webstart/jnlp, war, automatic translation
 0.8.0a | 15.11.2015 | refactorings, replication enhanced, dependency listeners now persistable/configurable, changes on beandef xml and xsd
 0.8.0b | 07.01.2016 | rule-listener, rule-cover enhanced, new app package: timesheet, bean-actions parametrized with annotations
 0.8.0c | 01.02.2016 | many fixes, bean-configuration provides creation of actions (e.g. for REST service calls showing the JSON result)
 0.8.0d | 08.02.2016 | statistics now showing bar charts with xgraph
 0.8.0e | 24.02.2016 | bugfixes, environment-action --> administration-action
 1.0.0a | 13.03.2016 | websocketserver fixes, bugfixes, ENV properties renamed
 1.0.0b | 10.04.2016 | beancontainer now using ThreadLocal, NEW: Compositor
 1.0.0c | 08.05.2016 | H2-Database included as default instead of HSQLDB, because the compatibility mode is working better there.
 1.0.0d | 02.07.2016 | layout and styles (responsive for three resolutions) for all panels enhanced.
 1.0.0e | 21.07.2016 | RESTful attributes enhanced. NEW: runtime attribute definition NEW: broadcast messages to all sessions.
 1.0.0f | 07.08.2016 | rules/actions/covers now able to use scripts groovy, scala, jruby, python, clojure, beanshell, ceylon, golo. NEW: ValueExpression import/export
 1.0.0g | 05.03.2017 | NEW: authentication mapping between 'auth' and 'persist' user, many bugfixes 
 1.1.0  | 16.04.2017 | NEW: attribute/actions annotations, Bean-/Attribute-Configurator with decorated parameters, REFACT: action+parameter
 1.1.0b | 21.05.2017 | NEW: sidebar menu (using utf-8 icon)
 1.1.0c | 05.06.2017 | NEW: update mechanism
 1.1.0d | 05.06.2017 | NEW: CSheet(LogicTable) -> like an Excel-Sheet
 2.0.0  | 05.01.2018 | REF: java8 enabled, maven-build (RELEASED on maven-central through OSSRH), UTF-8, multiple submodules with lots of package refactorings
 2.0.1  | 28.01.2018 | env.xml and prop-file enc. corr., sub-module MF-files filled, tests enhanced,  REF: Cryp, PKI -> secure, HttpClient -> http, Xml, YAML -> serialize
 2.0.2  | 04.02.2018 | AppLoader with MANIFEST.MF loading corrected, tsl2.nano.terminal now standalone, tests/reports enhanced
 2.0.3  | 04.03.2018 | integration-tests with failsafe+antrun, admin-commands starting with nano.hash
 2.1.0  | 01.04.2018 | INanoPlugin for java+maven developers, all maven modules use parent version number
 2.1.1  | 01.05.2018 | supporting extensions through new maven pom module thymeleaf-pack
 2.1.2  | 13.05.2018 | Hotfixes for use on linux jdk, Updater catching LinkageError
 2.1.3  | --.--.2018 | Hotfixes
 2.1.4  | 12.08.2018 | NEW: tsl2.nano.cursus as delta-processing-engine, NEW: @Attributes, @ValueExpression, minor extensions
 2.1.5  | 26.08.2018 | NEW: annotation extensions: @With -> (DependencyListener, Query, Compositor, Specification, VirtualAttribute)
 2.2.0  | 14.10.2018 | REF: h5.Collectors -> h.collector.*, NEW: ChatMessage
 2.2.1  | 21.10.2018 | H2 Database Keywords in copyddl eliminated. anyway.sql: +mission, +chargestatus, charge->location
 2.2.2  | 22.04.2019 | bugfixing on cursus, linux-start-scripts, messages constraint on app.secure.login=true in cause of security aspects
 2.3.0  | 31.08.2019 | NEW: tsl2.nano.archetype, tsl2.nano.mavengenerator, REF: tsl2.nano.generator, tsl2.nano.datastructure
 2.3.1  | 26.01.2020 | NEW: tsl2.nano.gp, generator velocity-templates enhanced, logfactory and terminal enhanced with colors
 2.4.0  | 07.06.2020 | NEW: tsl2.nano.aspects, tsl2.nano.instrumentation, websocket-dialogs, REST service, generator enhanced with additional filters
 2.4.1  | 21.06.2020 | css styling enhanced (collapsable menu), service-url as start-parameter, snake-yaml: 1.18->1.26, bugfixes

