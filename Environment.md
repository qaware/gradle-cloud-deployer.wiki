== EnvironmentExtension creation
To create an EnvironmentExtension use the following methods:

[cols="1a,1a,3a"]
|===
| Method name | Returns | Description

| marathon
| EnvironmentExtension
| Creates an EnvironmentExtension for Marathon.

| kubernetes
| EnvironmentExtension
| Creates an EnvironmentExtension for Kubernetes.
|===

== EnvironmentExtension properties
An EnvironmentExtension defines the following properties:

[cols="1a,1a,1a,1a,3a"]
|===
| Property name | Type | Required | Default value | Description

| `id`
| String
| TRUE
| -
| The id of the environment.

| `baseUrl`
| String
| TRUE
| -
| The base url of the environment.

| `strategy`
| String
| FALSE
| "REPLACE"
| The strategy which is used for deployment/deletion.

| `files`
| List<File>
| TRUE
| -
| The list of configuration files that is used for deployment/deletion.

| `ssl`
| SSLExtension
| FALSE
| -
| Defines the ssl options.

| `auth`
| AuthExtension
| FALSE
| -
| Defines the auth options.
|===

== EnvironmentExtension special properties
Depending on the environment type some special properties exist.

=== Kubernetes
A EnvironmentExtension for *Kubernetes* defines the following additional properties.

[cols="1a,1a,1a,1a,3a"]
|===
| Property name | Type | Required | Default value | Description

| `namespace`
| String
| TRUE
| -
| The Kubernetes namespace which is used for deployment. 