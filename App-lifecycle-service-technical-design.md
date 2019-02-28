### Requirement
1. Application artifact upload and docker image build.
2. User could deploy application into kubernetes cluster with customized parameter such as replica, exposing publicly.
3. User could bind an app with specific azure service as resource.
4. User could check deployment history and revert to any version.

### Design goal
1. Scalable and stateless. Easily to be replicated.
2. Audit everything. Each update should be tracked. This is essential for troubleshooting and future billing.
3. Highly available.

### Key concepts

1. **Namespace**. One logical cluster consisting microservice infrastructure service and user service. 
2. **App**. A long running application.
3. **Build**. A build of an app which contains build artifact such as docker image
3. **Job**. A one time task.
3. **Binding**. Binding one app or job with specific azure service as resource.
4. **Deployment**. One deployment into kubernetes cluster, which has all configuration metadata.

### Scenarios

- User can push Jar as `App` into AKS
    - Upload Jar into blob service as azure storage blob url
    - Create a `build` which uses base docker image and Jar url as persistent volume
    - Create an `app` which contains the `build` created in previous step
    - Start this `app` by creating a new `deploy` and doing real deployment into AKS. 
- User can check app status, which contains `build` and `deployment` info.
- User can check env variables of app
- User can update new Jar of an `App`
- User can roll back to history version of deployment if not only build is different
    - Check history deployment of an app. This contains all deployment metadata.
    - Redeploy specified version and update current deployment of app
- User can change current build into previous build
    - Update current build of app.
    - Retrigger the deployment
- User can bind azure service with app
    - Create an binding
    - Check env variables injected by service binding
    - Service binding env variable won't be recorded by deployment history
- User can refresh service binding env variables when connection key changed
    - Update configmap which contains these env variables
    - Delete all pods to let AKS recreate them
- User can update their micro-services in different approaches
    - Rolling deployment
    - Blue-Green deployment
    - Canary release
    - A/B testing

### Key Tradeoffs
1. One Service for all namespaces vs for each namespace.
   * **One for all**. Share one database. Easy to manage and do whole db statistics. Less concurrent db connections. But could have performance bottleneck when data keep increasing. Suffering from noisy neighbors who has a huge number of apps and deployments. 
   * **One for each**. Each namespace has its own table. Need some cooperation mechanism when do db schema change or whole statistics such billing.
2. Real deletion vs safe deletion vs lazy deletion.
3. Table join vs duplicate some column.

### Consideration for choosing database

| Criteria | Our senario | MySql | Table Storage |
| -- | -- | -- | -- |
| Storage size | Small. Only metadata | Small | Suitable for big storage size |
| Fixed schema vs flexible schema | Fixed relation schema | Relation | Key/Value |
| Atomicity and concurrency control | Atomic update and auto-increment id| mutliple level locks and auto-increment | Optimistic lock. Retry |
| Consistency | Strong consistency. User want to see changes immediately | 4 Isolation level | |
| Engineering effort/learning curve |  | Low. Full support by Spring Data JPA | High.|
| Cost | Small storage size and medium read and write rates | Pay hourly | Pay by storage size and request rates |
| Maturity and communicty support | | Most popular and used | Only for some azure users, lack enough doc |
| Data safety such as backup and point-in-time recovery | Frequent auto backup | Supported by cloud provider | no way to roll back |
| Highly available | SLA 99.99% | Master-salve replication and auto failover | Rely on storage SLA |

## API

### App
Apps are top-level objects that link together and contain configuration information for your packages, builds, deployments and more.

#### Operations

| Operation | Method | URL | Description |
| -- | -- | -- | -- 
| Get an app | GET | /apps/{name} | |
| Get env variables of an app | GET | /apps/{name}/env | |
  
#### Properties
| Name | Type | Description |
| -- | -- | --- |
| Name | String | PK. Name of apps |
| State | Enum | `Started`, `Stopped` |
| CreatedAt | datetime | The time with zone when the object was created.
| UpdatedAt | datetime | The time with zone when the object was last updated.
| Current_build | Build | FK |
| Current_deploy | Deployment | FK |

### Build

A build contains build artifact such as docker image and build status to help retrigger the physical building process.

#### Operations

| Operation | Method | URL | Description |
| -- | -- | -- | -- 
| Get current build of an app | GET | /apps/{name}/current-build | |
| Trigger current build of an app | POST | /apps/{name}/current-build | Useful when build failed |
| Get all builds of an app | GET | /apps/{name}/builds | |
| Update current build of an app | PUT | /apps/{name}/current-build/{buildId} | |
| Get a build | GET | /builds/{id} | |
| Create a build | POST | /builds/ | |
| Update a build | PUT | /builds/{id} | |
| Delete a build | DELETE | /builds/{id} | |

#### Properties
| Name | Type | Description |
| -- | -- | --- |
| Id | int | PK. Build id |
| AppName | string | FK. |
| Source | string | Jar file path or git repo |
| DockerImage | string | docker image |
| Registry_credentials | String | | 
| State | Enum | `Building`, `Failed`, `Success` |
| Message | string | Error message when build failed | 
| CreatedAt | datetime | The time with zone when the object was created.
| UpdatedAt | datetime | The time with zone when the object was last updated.

### Deploy

One physical deployment into kubernetes cluster, which contains all metadata such as k8 s service, k8s deployment, configmap and all other config. These metadata are enough to rollback to any history deployment.

#### Operations

| Operation | Method | URL | Description |
| -- | -- | -- | -- 
| Get current deployment of an app | GET | /apps/{name}/current-deploy | |
| Get all deployment of an app | GET | /apps/{name}/deploys | |
| Roll back deployment to previous version | POST | /apps/{name}/deploys/roll-back | Roll back only change the deployment, not including env variables, service bindings and current build |
| Roll back deployment into a specific version | POST | /apps/{name}/deploys/{deployID} | |

#### Properties
| Name | Type | Description |
| -- | -- | --- |
| Id | int | PK. Build id |
| AppName | string | FK. |
| DockerImage | string | docker image |
| Registry_credentials | String | | 
| Replicas | int | Number of instance | 
| Env_variables | string | All env variables including user-provided and service binding injected |
| Public | bool | Weather expose this deployment publicly |
| Type | Enum | `Normal`, `Sidecar` | 
| Message | string | Error message when build failed | 
| CreatedAt | datetime | The time with zone when the object was created.
| UpdatedAt | datetime | The time with zone when the object was last updated.

### Service Binding

Service bindings are relations between a service instance and an app; to use a service instance with an app, you must first bind them together.

#### Operations

| Operation | Method | URL | Description |
| -- | -- | -- | -- 
| Get all service bindings of an app | GET | /apps/{name}/service-bindings | |
| Get service binding of specific type under an app | GET | /apps/{name}/service-bindings/{type} | |
| Get service binding of specific type and name under an app | GET | /apps/{name}/service-bindings/{type}/{name} | |
| Create a service binding | PUT | /apps/{name}/service-bindings/{type}/{name} | Only one service of each type could be binding now |
| Delete a service binding | DELETE | /apps/{name}/service-bindings/{type}/{name} | |

#### Properties
| Name | Type | Description |
| -- | -- | --- |
| AppName | string |  |
| ServiceType | enum | Examples are `REDIS`,`SERVICE_BUS` |
| ServiceName | string | Name of azure service | 
| Data | string | Data for using this service such as credentials |
| State | enum | `ServiceNotFound`, `Disable` |
| CreatedAt | datetime | The time with zone when the object was created. |
| UpdatedAt | datetime | The time with zone when the object was last updated. |