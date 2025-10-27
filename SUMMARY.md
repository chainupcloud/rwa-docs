# Table of contents

* [OpenAPI Basic Information](README.md)
* [API Sign](api-sign/README.md)
  * [Shell](api-sign/shell.md)
  * [Java](api-sign/java.md)
* [Public API](public-api/README.md)
  * ```yaml
    type: builtin:openapi
    props:
      models: true
    dependencies:
      spec:
        ref:
          kind: openapi
          spec: public-api
    ```
* [Spot API](spot-api/README.md)
  * ```yaml
    type: builtin:openapi
    props:
      models: true
    dependencies:
      spec:
        ref:
          kind: openapi
          spec: spot-api2
    ```
