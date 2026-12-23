---
title: "Jakarta Faces 5.0 (Under development)"
date: 2026-12-21
summary: "Release for Jakarta EE 12, Milestone 16"
---

Jakarta Faces defines an MVC framework for building user interfaces for web applications,
including UI components, state management, event handling, input validation, page navigation, and
support for internationalization and accessibility.

The [Faces 5.0 milestone](https://github.com/jakartaee/faces/milestone/22) lists 100 issues. [M16](https://github.com/jakartaee/faces/tree/5.0-M16) includes changes for 96 of them. Two proposals were closed without the requested API, and two issues remain open.

You can follow the work and join the discussion in three ways.

* Star the repository at https://github.com/jakartaee/faces
* Join the Faces development list at https://accounts.eclipse.org/mailing-list/faces-dev
* Comment on the Faces issue tracker at https://github.com/jakartaee/faces/issues

The checklist compares [M1 (10 March) with M16 (21 December 2026)](https://github.com/jakartaee/faces/compare/5.0.0-M1-RELEASE...5.0-M16). Checked items are in M16. Strikethrough marks proposals closed without implementation. Each section keeps the M1 order, then lists additions with their first milestone or *Open* in parentheses.

### Big ticket features

- [x] [#1590 CSP support](https://github.com/jakartaee/faces/issues/1590) — M1 supported nonces through `jakarta.faces.ENABLE_CSP_NONCE`. M2 added the `jakarta.faces.CSP_POLICY` header template with a `#{nonce}` placeholder.
- [x] [#1507 Enhance `UIInput` with HTML events such as `oninput`](https://github.com/jakartaee/faces/issues/1507) — M2 documented `HtmlEvents` and `ADDITIONAL_HTML_EVENT_NAMES`. M6 distinguished element, body and window events. M7 clarified when a listener can preserve the timing of `load` and `error`.
- [x] [#2167 Allow renderers to attach DOM listeners for `on*` attributes while preserving handler behavior](https://github.com/jakartaee/faces/issues/2167) *(M3)*

### API modernization, generics, and enum support

- ~~[#206 Make `SelectItem#value` generic](https://github.com/jakartaee/faces/issues/206)~~ — [Declined](https://github.com/jakartaee/faces/issues/206#issuecomment-2713669640). `getValue()` still returns `Object`.
- [x] [#912 Make `FacesMessage.Severity` serializable](https://github.com/jakartaee/faces/issues/912) — Enums are serializable, so #1934 also resolved this issue.
- [x] [#1592 Add `FacesMessage.Severity.SUCCESS`](https://github.com/jakartaee/faces/issues/1592)
- [x] [#1822 Add generics to the standard Faces converters](https://github.com/jakartaee/faces/issues/1822)
- [x] [#1824 Add `TypeLiteral` constants for generic map types](https://github.com/jakartaee/faces/issues/1824)
- [x] [#1831 Introduce enums for the `STATE_SAVING_METHOD` and `VALIDATE_EMPTY_FIELDS` context parameters](https://github.com/jakartaee/faces/issues/1831)
- [x] [#1934 Migrate `FacesMessage.Severity` to an enum](https://github.com/jakartaee/faces/issues/1934)
- [x] [#1938 Let `EnumConverter` infer the enum type from the value expression](https://github.com/jakartaee/faces/issues/1938)
- [x] [#1948 Migrate `PhaseId` to an enum](https://github.com/jakartaee/faces/issues/1948)
- [x] [#1950 Add generics to the standard Faces validators](https://github.com/jakartaee/faces/issues/1950)
- [x] [#2012 Use `Class<? extends FacesListener>` in `UIComponent#getFacesListeners`](https://github.com/jakartaee/faces/issues/2012)
- [x] [#2026 Add generics to `Application#createConverter` and `createValidator`](https://github.com/jakartaee/faces/issues/2026)
- [x] [#2027 Add generics to `UIData#getDataModel`](https://github.com/jakartaee/faces/issues/2027)
- [x] [#2028 Add generics to `StateHelper` methods](https://github.com/jakartaee/faces/issues/2028)
- [x] [#2033 Add generics to `ValueChangeEvent` for `oldValue` and `newValue`](https://github.com/jakartaee/faces/issues/2033)
- [x] [#2034 Allow `UIComponent#getFacet` to accept an enum](https://github.com/jakartaee/faces/issues/2034)
- [x] [#2170 Add generics to `UIComponent#getRenderer` and `RenderKit#getRenderer`](https://github.com/jakartaee/faces/issues/2170) *(M3)*

### API cleanup, removals, and refactoring

- [x] [#1462 Add `PartialResponseWriterWrapper`](https://github.com/jakartaee/faces/issues/1462)
- [x] [#1725 Remove `UIComponent.bindings` and rename `PropertyKeys.bindings` to `PropertyKeys.valueExpressions`](https://github.com/jakartaee/faces/issues/1725)
- [x] [#1830 Remove constants and attributes deprecated for removal since Faces 4.0](https://github.com/jakartaee/faces/issues/1830)
- [x] [#1833 Move the methods of `ConfigurableNavigationHandler` to `NavigationHandler` and deprecate `ConfigurableNavigationHandler`](https://github.com/jakartaee/faces/issues/1833)
- [x] [#1839 Separate the Faces API from the implementation](https://github.com/jakartaee/faces/issues/1839) — The first step moved the API into the Faces project.
- [x] [#1861 Introduce `FacesServletFactory`](https://github.com/jakartaee/faces/issues/1861)
- [x] [#1871 Remove `composite:extension`, `PreDestroyCustomScopeEvent` and `PostConstructCustomScopeEvent`](https://github.com/jakartaee/faces/issues/1871)
- [x] [#1937 Remove the unused `jakarta.faces.event.ScopeContext`](https://github.com/jakartaee/faces/issues/1937)
- [x] [#1972 Deprecate `prependId` on `h:form`](https://github.com/jakartaee/faces/issues/1972) — The attribute remains available in 5.0.
- [x] [#2008 Make `TextHandler` extend `FaceletHandler`](https://github.com/jakartaee/faces/issues/2008)
- [x] [#2015 Add `FaceletContext.getCurrentInstance()` and `getCurrentInstance(FacesContext)`](https://github.com/jakartaee/faces/issues/2015)
- [x] [#2024 Add `StateHelper#computeIfAbsent`](https://github.com/jakartaee/faces/issues/2024)
- ~~[#2031 Introduce `UIComponent#getFacetNames()`](https://github.com/jakartaee/faces/issues/2031)~~ — [Superseded](https://github.com/jakartaee/faces/issues/2031#issuecomment-2850789780) by the enum overload in [#2034](https://github.com/jakartaee/faces/issues/2034).
- [x] [#2133 Clean up `com.sun.faces` references in the specification, API and TCK](https://github.com/jakartaee/faces/issues/2133) *(M2–M3)*
- [x] [#2226 Remove APIs and options deprecated for removal since Faces 4.1](https://github.com/jakartaee/faces/issues/2226) *(M6)* — Removed `ActionSource2` and its attached-object interfaces, full state saving, `PARTIAL_STATE_SAVING` and `FULL_STATE_SAVING_VIEW_IDS`. Deprecated `UIComponent.processSaveState()` and `processRestoreState()`.
- [x] [#2276 Make `MethodExpressionActionListener`, `MethodExpressionValueChangeListener` and `MethodExpressionValidator` implement `PartialStateHolder`](https://github.com/jakartaee/faces/issues/2276) *(M14)*

M3 [cached `java.time` formatters across requests](https://github.com/jakartaee/faces/pull/2201), [reduced repeated EL lookups during validation](https://github.com/jakartaee/faces/pull/2208) and [reduced allocations when restoring views](https://github.com/jakartaee/faces/pull/2194).

### CDI, EL, Facelets, and event integration

- [x] [#1202 Use the composite component attributes EL resolver to infer the type when `cc:attribute` omits both `type` and `method-signature`](https://github.com/jakartaee/faces/issues/1202)
- [x] [#1244 Clarify how Facelets evaluates EL expressions in template text outside components](https://github.com/jakartaee/faces/issues/1244)
- [x] [#1368 Include the EL import handler in the resolver chain](https://github.com/jakartaee/faces/issues/1368)
- [x] [#1443 Allow CDI observers to receive phase events via `@Observes`](https://github.com/jakartaee/faces/issues/1443)
- [x] [#1466 Allow `f:importConstants` outside `f:metadata`](https://github.com/jakartaee/faces/issues/1466) — Since M2, declarations outside the metadata facet are allowed and omitted from `ViewMetadata.getImportConstants(UIViewRoot)`.
- [x] [#1501 Allow CDI observers to receive Faces system events](https://github.com/jakartaee/faces/issues/1501)
- [x] [#1564 Clarify EL and CDI resolution of `request`, `session`, `application`, `component` and `cc`](https://github.com/jakartaee/faces/issues/1564)
- [x] [#1954 Include `OptionalELResolver` and `RecordELResolver` from Jakarta EL 6.0 in the resolver chain](https://github.com/jakartaee/faces/issues/1954)
- [x] [#1584 Use CDI bean discovery for Faces configuration annotations](https://github.com/jakartaee/faces/issues/1584) *(M2–M3)* — Library JARs with these annotations need `META-INF/beans.xml`. Faces deprecates `metadata-complete` and the `managed` member of `@FacesConverter`, `@FacesValidator` and `@FacesBehavior`.
- [x] [#1904 Require a `TagException` for a missing required attribute declared by `cc:attribute` or a Facelets tag library](https://github.com/jakartaee/faces/issues/1904) *(M9)* — This applies in every project stage.
- [x] [#2134 Specify propagation of long-running CDI conversations across form submissions and Faces redirects](https://github.com/jakartaee/faces/issues/2134) *(M2)*
- [x] [#2137 Clarify which Faces objects, maps and EL values are available through `@Inject`](https://github.com/jakartaee/faces/issues/2137) *(M3)*
- [ ] [#2184 Specify how the runtime obtains the `@FacesDataModel` registry](https://github.com/jakartaee/faces/issues/2184) *(Open)* — The [CDI bean](https://github.com/jakartaee/faces/pull/2259) and [`Application` method](https://github.com/jakartaee/faces/pull/2261) proposals remain under review.
- [x] [#2238 Document variable names as literal strings in the VDL and clarify that `c:if` ignores `scope`](https://github.com/jakartaee/faces/issues/2238) *(M6)*
- [x] [#2245 Specify and test whitespace at the boundary between template text and a child component](https://github.com/jakartaee/faces/issues/2245) *(M8)* — Preserve a separating space and omit text runs consisting entirely of whitespace.
- [x] [#2247 Define the scope of tag file parameters and local variables, and document `source` and `ui:param`](https://github.com/jakartaee/faces/issues/2247) *(M9)*
- [x] [#2274 Prefer the listener method that accepts the event, with a no-argument fallback](https://github.com/jakartaee/faces/issues/2274) *(M14)* — This also allows no-argument `f:ajax` listeners and clarifies composite component method signatures.

### Lifecycle, view handling, metadata, and state/reset behavior

- [x] [#816 Call `ViewHandler.initView()` before the Restore View phase listeners](https://github.com/jakartaee/faces/issues/816)
- [x] [#1160 Clarify how `includeViewParams` obtains parameter values from the source view](https://github.com/jakartaee/faces/issues/1160)
- [x] [#1709 Document the `jakarta.faces.AUTOMATIC_EXTENSIONLESS_MAPPING` context parameter](https://github.com/jakartaee/faces/issues/1709)
- [x] [#1713 Clarify `offset`, `size`, `begin` and `end` on `ui:repeat` and require a `FacesException` for invalid combinations](https://github.com/jakartaee/faces/issues/1713)
- [x] [#1835 Clarify when to fire `PostAddToViewEvent` for `UIViewRoot` during Restore View](https://github.com/jakartaee/faces/issues/1835)
- [x] [#1849 Specify where `f:metadata` may appear and require a `TagException` for invalid placement](https://github.com/jakartaee/faces/issues/1849)
- [x] [#1883 Allow `UIViewRoot#resetValues` to accept visit hints](https://github.com/jakartaee/faces/issues/1883)
- [x] [#1936 Reset editable descendants when `UIViewRoot#resetValues` targets a container](https://github.com/jakartaee/faces/issues/1936)
- [x] [#1940 Add `clearModel` to `f:resetValues` and `f:ajax` with `resetValues` enabled](https://github.com/jakartaee/faces/issues/1940)
- [x] [#1999 Correct the documented default for `StateManager#STATE_SAVING_METHOD_PARAM_NAME` to `server`](https://github.com/jakartaee/faces/issues/1999)
- [x] [#1002 Make `#{component}` refer to the current component during evaluation of `rendered` and during input validation](https://github.com/jakartaee/faces/issues/1002) *(M10)* — [M13](https://github.com/jakartaee/faces/pull/2270) also evaluates `rendered` once per `encodeAll()` call.
- [x] [#2113 Support URL fragments in navigation outcomes, `NavigationCase` and `ViewHandler` URL methods](https://github.com/jakartaee/faces/issues/2113) *(M2)* — M3 added [compatibility with the older overloads](https://github.com/jakartaee/faces/pull/2192).
- [ ] [#2185 Specify how the runtime stores and restores the `UIViewRoot` view scope map](https://github.com/jakartaee/faces/issues/2185) *(Open)* — The [view map](https://github.com/jakartaee/faces/pull/2260) and [`ViewHandler`](https://github.com/jakartaee/faces/pull/2262) proposals remain under review.
- [x] [#2206 Require `ui:repeat` to restore editable values per row and align `rowStatePreserved` with `h:dataTable`](https://github.com/jakartaee/faces/issues/2206) *(M6)*
- [x] [#2214 Clarify row iteration during `UIData` tree visits and the effect of `VisitHint.SKIP_ITERATION`](https://github.com/jakartaee/faces/issues/2214) *(M6)*
- [x] [#2234 Restore the saved component tree, including additions, removals, moves and build-time decisions](https://github.com/jakartaee/faces/issues/2234) *(M7)* — [M14](https://github.com/jakartaee/faces/pull/2281) explicitly includes component IDs among those decisions.

M4 [fixed `UIViewRoot.restoreViewScopeState()`](https://github.com/jakartaee/faces/pull/2212) so it restores the view map independently of the component tree. M14 [specified when to save a serializable collection or map as a whole](https://github.com/jakartaee/faces/pull/2272). M15 [corrected EL evaluation and parameter ordering in bookmarkable URLs](https://github.com/jakartaee/faces/commit/8fb1a03e277aa46c523b6f217ee96df3a55da2bb).

### Components, rendering, resources, and validation behavior

- [x] [#583 Render empty markup for `h:message` and `h:messages` with an explicit ID when there are no messages](https://github.com/jakartaee/faces/issues/583)
- [x] [#908 Clarify how `h:outputStylesheet` encodes the resource request path](https://github.com/jakartaee/faces/issues/908)
- [x] [#1278 Use `UIInput.isEmpty()` for required-value checks in `validateValue()`](https://github.com/jakartaee/faces/issues/1278)
- [x] [#1366 Allow path separators in the resource name](https://github.com/jakartaee/faces/issues/1366)
- [x] [#1415 Repair the VDL documentation link to “General Notes on Encoding”](https://github.com/jakartaee/faces/issues/1415)
- [x] [#1791 Honor `var` on `f:selectItems` for `SelectItem` and `Map` values](https://github.com/jakartaee/faces/issues/1791)
- [x] [#1875 Add `UISelectItems#getVar` and `setVar`](https://github.com/jakartaee/faces/issues/1875)
- [x] [#2014 Clarify the `group` attribute of `h:selectOneRadio`](https://github.com/jakartaee/faces/issues/2014)
- [x] [#2025 Add `placeholder` to `h:inputText` and `h:inputTextarea`](https://github.com/jakartaee/faces/issues/2025) — [M14](https://github.com/jakartaee/faces/pull/2291) extended it to `h:inputSecret`. The broader [HTML5 proposal](https://github.com/jakartaee/faces/issues/2290) remains open.
- [x] [#2029 Correct the `ByteConverter` error message to show the range −128 to 127](https://github.com/jakartaee/faces/issues/2029)
- [x] [#2032 Allow pass-through attributes on facets](https://github.com/jakartaee/faces/issues/2032) — [M14](https://github.com/jakartaee/faces/pull/2285) separated `f:facet` attributes from the child component’s attributes and added `FacetHandler.getPassThroughAttributes(UIComponent)`.
- [x] [#2041 Make `BeanValidator` validate the value after EL coercion to the property type](https://github.com/jakartaee/faces/issues/2041)
- [x] [#772 Define how `f:selectItems` handles a `Map`](https://github.com/jakartaee/faces/issues/772) *(M14)* — `var` exposes the current `Map.Entry`. Its key supplies the default label and its value supplies the default item value.
- [x] [#1598 Improve the TypeScript declarations for `faces.js`](https://github.com/jakartaee/faces/issues/1598) *(M3)* — `faces.d.ts` now types Ajax and WebSocket callbacks and supports both global and module use.
- [x] [#2124 Specify Unicode whitespace normalization when parsing localized dates, times and numbers in `DateTimeConverter` and `NumberConverter`](https://github.com/jakartaee/faces/issues/2124) *(M2)*
- [x] [#2173 Allow resource hints such as HTTP 103 Early Hints during Render Response](https://github.com/jakartaee/faces/issues/2173) *(M3)* — The container and implementation choose whether and how to send hints or push resources.
- [x] [#2211 Support `Instant`, `Year`, `YearMonth` and `MonthDay` in `DateTimeConverter` and `f:convertDateTime`](https://github.com/jakartaee/faces/issues/2211) *(M6)*
- [x] [#2219 Specify the automatic `UIPanel` that groups multiple children of `f:facet`](https://github.com/jakartaee/faces/issues/2219) *(M6)*
- [x] [#2227 Correct the `h:doctype` attributes in the VDL and clarify how to render the system identifier](https://github.com/jakartaee/faces/issues/2227) *(M6)*
- [x] [#2242 Allow a query string on a resource name](https://github.com/jakartaee/faces/issues/2242) *(M7)* — The query string is excluded from the resource identifier and appended to the URL.
- [x] [#2243 Include only resources added during the current request in `jakarta.faces.Resource`](https://github.com/jakartaee/faces/issues/2243) *(M13)* — Use the component’s renderer type for named resources and include unnamed resources.
- [x] [#2284 Define where checkbox, radio, select item and column pass-through attributes render](https://github.com/jakartaee/faces/issues/2284) *(M15)* — In the standard table or list layout, component attributes go on the outer element and item attributes go on each input. Column attributes go on each cell.

The VDL documentation now includes `redisplay` on `h:message` and `h:messages` ([#2258](https://github.com/jakartaee/faces/issues/2258), [M2](https://github.com/jakartaee/faces/commit/41ecd326fd5a69bd8712fb9013db43a530341ab9)). M3 [clarified when `h:panelGroup` renders a wrapper](https://github.com/jakartaee/faces/pull/2186) and M5 [added tests](https://github.com/jakartaee/faces/pull/2217). Whether `layout` alone should force a wrapper remains open in [#2182](https://github.com/jakartaee/faces/issues/2182).

### Security, configuration, compatibility, and specification/documentation fixes

- [x] [#1112 Specify when `FacesContext` is available and released during application startup and shutdown](https://github.com/jakartaee/faces/issues/1112)
- [x] [#1201 Require `HttpOnly` on the cookie that stores the Flash key](https://github.com/jakartaee/faces/issues/1201)
- [x] [#1457 Correct the factory element name in section 11.4.6 to `search-expression-context-factory`](https://github.com/jakartaee/faces/issues/1457)
- [x] [#1460 Correct the `Locale.forLanguageTag` reference in section 2.5.2.1](https://github.com/jakartaee/faces/issues/1460)
- [x] [#2097 Add the `EXCEPTION_TYPES_TO_IGNORE_IN_LOGGING` context parameter](https://github.com/jakartaee/faces/issues/2097)
- [x] [#2105 Deprecate the legacy `java.sun.com` and `xmlns.jcp.org` XML namespaces](https://github.com/jakartaee/faces/issues/2105) — Faces 5.0 still supports them.
- [x] [#2288 Document `id` and `binding` on `ui:repeat` and `ui:debug`](https://github.com/jakartaee/faces/issues/2288) *(M14)*
- [x] [#2293 Mark `var` and `value` as optional on `ui:repeat` in the VDL documentation](https://github.com/jakartaee/faces/issues/2293) *(M14)*
- [x] [#2298 Align the `UIInput.UPDATE_MESSAGE_ID` Javadoc with `updateModel()`](https://github.com/jakartaee/faces/issues/2298) *(M15)* — The message ID applies to every failed model update, including exceptions that carry a message.

### TCK changes in 5.0

* M3 migrated the [legacy JavaTest and Ant suite](https://github.com/jakartaee/faces/pull/2145) to Maven and JUnit 5, including the [API tests](https://github.com/jakartaee/faces/pull/2150).
* The [distribution](https://github.com/jakartaee/faces/blob/5.0-M16/tck-dist/src/main/assembly/assembly.xml) retains the Maven source modules. Updating the [TCK user guide](https://github.com/jakartaee/faces/issues/2254) from 4.0.3 remains open.
* Selenium continues to request Chrome 139 by default through `chromedriver.version`. M3 introduced a [shared GlassFish pool](https://github.com/jakartaee/faces/pull/2165) for parallel tests. M13 added [per-browser logs](https://github.com/jakartaee/faces/commit/9c42e947db6d6cae3f60b3b5fcc0c282c69f4584) and M14 [reused Chrome across test classes in a module](https://github.com/jakartaee/faces/pull/2294).
* M2 made Selenium timeouts configurable with `ee.jakarta.tck.faces.timeout` ([#2138](https://github.com/jakartaee/faces/issues/2138)). M3 made localized date and time tests tolerate differences in JDK locale data ([#2187](https://github.com/jakartaee/faces/issues/2187)).
* The TCK restored missing Mojarra integration tests in [M3](https://github.com/jakartaee/faces/pull/2181), [M4](https://github.com/jakartaee/faces/pull/2215) and [M6](https://github.com/jakartaee/faces/pull/2224). M13 [expanded view state coverage](https://github.com/jakartaee/faces/pull/2266).
* The [M16 validation run](https://github.com/eclipse-ee4j/mojarra/blob/tck-status/tck-validation-api-5.0-M16.json) recorded **6,594 passing tests** on GlassFish 9.0.0-M4 with Mojarra and the 5.0-M16 TCK. This was a release dry run.

### Minimum Java SE Version

**Java SE 21 or higher**

# Details

* [Jakarta Faces 5.0 Release Record](https://projects.eclipse.org/projects/ee4j.faces/releases/5.0)


* [Jakarta Faces 5.0 M16 Specification Document](./jakarta-faces-5.0-M16.pdf) (PDF)
* [Jakarta Faces 5.0 M16 Specification Document](./jakarta-faces-5.0-M16.html) (HTML)
* [Jakarta Faces 5.0 M16 Javadoc](./apidocs)
* [Jakarta Faces 5.0 M16 Tsdoc](./tsdoc)
* [Jakarta Faces 5.0 M16 Renderkitdoc](./renderkitdoc)
* [Jakarta Faces 5.0 M16 VDLDoc](./vdldoc)
* Maven coordinates
  * [jakarta.faces:jakarta.faces-api:jar:5.0-M16](https://central.sonatype.com/artifact/jakarta.faces/jakarta.faces-api/5.0.0-M16)

* Schemas
  * [web-facesconfig_5_0.xsd](./xsd/web-facesconfig_5_0.xsd)
  * [web-facelettaglibrary_5_0.xsd](./xsd/web-facelettaglibrary_5_0.xsd)

# Compatible Implementations

* [Mojarra 5.0.0-M16](https://central.sonatype.com/artifact/org.glassfish.mojarra/mojarra/5.0.0-M16) implements Jakarta Faces 5.0 M16.

# Ballots

## Release Review

The Specification Committee Ballot is TBD.

## Plan Review

The Specification Committee Ballot concluded successfully on 2025-04-09 with the following results.

| Representative                                 | Representative for: | Vote |
|------------------------------------------------|---------------------|------|
| Kenji Kazumura                                 | Fujitsu             |  +1  |
| Emilly Jiang, Tom Watson                       | IBM                 |  +1  |
| Ed Bratt, Dmitry Kornilov                      | Oracle              |  +1  |
| Andrew Pielage, Petr Aubrecht                  | Payara              |  +1  |
| David Blevins, Jean-Louis Monteiro             | Tomitribe           |  +1  |
| Ivar Grimstad                                  | EE4J PMC            |  +1  |
| Marcelo Ancelmo, Abraham Marin-Perez           | Participant Members |  +1  |
| Werner Keil                                    | Committer Members   |  +1  |
| Jun Qian                                       | Enterprise Members  |  +1  |
| Zhai Luchao                                    | Enterprise Members  |  +1  |
|                                                | **Total**           |**10**|

| Non-binding votes                              |                     | Vote |
|------------------------------------------------|---------------------|------|
| Angelo Rubini                                  | Community           |  +1  |
|                                                | **Total**           | **1**|

The ballot was run in the [jakarta.ee-spec mailing list](https://www.eclipse.org/lists/jakarta.ee-spec/msg03718.html)
