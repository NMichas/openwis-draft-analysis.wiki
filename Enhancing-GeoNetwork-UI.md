# Enhancing GN with custom UIs

## Foreword
[GeoNetwork](https://github.com/geonetwork/core-geonetwork) already provides a guideline to third-parties on how to extend its UI under [Add your own customized user interface](https://github.com/geonetwork/core-geonetwork/wiki/Add-your-own-customized-user-interface). Although the suggested approach is a perfectly valid, we were wondering whether a less coupled alternative exists, one that doesn't require us to keep (close) ties to an upstream repo. On this page we list such an alternative approach based on Maven [WAR overlay plugin](http://maven.apache.org/plugins/maven-war-plugin/overlays.html).

We intend to complete this document in two phases:
* List all possible/wanted integrations for OpenWIS.
* Provide concrete implementation samples for each integration point.

## Architectural Overview
The studied approach is to perform an external build using a WAR overlay since it provides maximum flexibility by allowing the developers to modify any file they require. It involves the following two-step build process:
 1. Build of the original GN project as-is.
 2. In a different maven project, use the generated GN war and overlay the new artifacts on top of it.

## Integration Points
All new or modified functionality will be provided in modules that will have to integrate into the application. The following is a (non-exhaustive) list of integration points, based on what features might be added by the new application modules.

### Server Side

#### Configuration Changes
Certain application configuration files require modification.

#### Introduction of New Functionality
Introduction of new functionality usually simply involves adding or modifying java code.

#### Introduction of New Technology
Potential introduction of a new technology (e.g. cxf-rest) usually comes along with certain configuration files that need to be added/modified apart from the java code.

### Client Side

#### Static Content
Addition of specific static files into the application (e.g. text, images, style-sheets, etc.)

#### Javascript Injection
Injection of new scripts that will execute on specific pages.

#### Introduction of New Angular Components
Injection of scripts and html content that will introduce a new functionality into the application.

#### Extension (enhancement) of an existing Angular Component
Injection of scripts and html content that will modify the functionality of an existing component, while still retaining some of the original functionality.

#### Geonetwork Hooks
In order to allow plug-ins to attach so specific elements more efficiently, it would be useful GN to provide HTML element IDs.  