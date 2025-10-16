# Table of contents

* [OpenAPI Basic Information](README.md)
* [API Sign](api-sign/README.md)
  * [Shell](api-sign/shell.md)
  * [Java](api-sign/java.md)
* [Spot API](spot-api/README.md)
  * ```yaml
    type: builtin:openapi
    props:
      models: true
    dependencies:
      spec:
        ref:
          kind: openapi
          spec: spot-api
    ```
* [Spot API](spot-api-1/README.md)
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
