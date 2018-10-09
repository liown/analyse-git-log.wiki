swagger: '2.0'
info:
  description: Cloud Deploy Environment Service API with Swagger
  version: 2.1.82
  title: Cloud Deploy Environment API
  contact:
    name: ywx239268
    email: yangjiewen@huawei.com
schemes:
 - https
consumes:
  - application/json;charset=UTF-8
produces:
  - application/json;charset=UTF-8
basePath: /
commonHeader:
  - name: x-auth-token
    description: token
  - name: x-user-owner
    description: x-user-owner
  - name: x-user-name
    description: x-user-name  
tags:
  - name: CloudDeployStatistics
    description: Cloud Deploy Statistics Controller
  - name: CloudDeployConfigMap
    description: API for kubernetes. Many applications require configuration via some combination of config files, command line arguments, and environment variables. These configuration artifacts should be decoupled from image content in order to keep containerized applications portable. The ConfigMap API resource provides mechanisms to inject containers with configuration data while keeping containers agnostic of Kubernetes. ConfigMap can be used to store fine-grained information like individual properties or coarse-grained information like entire config files or JSON blobs.
  - name: CloudDeployPVC
    description: >-
      PersistentVolumeClaim is a user's request for and claim to a persistent
      volume
  - name: CloudDeployTasks
    description: Cloud Deploy task Controller
  - name: CloudDeployEnvTemplate
    description: Cloud Deploy Env Template Controller
  - name: CloudDeployImage
    description: Cloud Deploy Image Controller
  - name: CloudDeployImageV2
    description: Cloud Deploy Image Controller V2
  - name: CloudDeployHostGroup
    description: Cloud Deploy Host Group Controller
  - name: CloudDeployTemplates
    description: Cloud Deploy Templates Controller
  - name: CloudDeployTemplatesV2
    description: Cloud Deploy Templates Controller V2
  - name: CloudDeployInitV2
    description: Cloud Deploy init Controller V2
  - name: CloudDeployStage
    description: Cloud Deploy Stage Controller
  - name: CloudDeployEnv
    description: Cloud Deploy Env Controller
  - name: CloudDeployXEnv
    description: Cloud Deploy Upgraded version Env Controller
  - name: CloudDeployExecution
    description: Cloud Deploy Execution Controller
  - name: CloudDeployXExecution
    description: Cloud Deploy Upgraded version Execution Controller
  - name: CloudDeployLog
    description: Cloud Deploy Log Controller
  - name: CloudDeployAutoscaling
    description: Cloud Deploy Autoscaling Controller
  - name: CloudDeployHost
    description: Cloud Deploy Host Controller
  - name: CloudDeployHostV2
    description: Cloud Deploy Host Controller V2
  - name: CloudDeployAZ
    description: Cloud Deploy AZ Controller
  - name: Health
    description: Health Controller
  - name: Registry
    description: Registry Controller
  - name: SyncDatas
    description: Sync Controller
  - name: CloudDeployVersions
    description: Versions API Controller
  - name: CloudDeployStageV2
    description: Cloud Deploy Stage Controller V2
  - name: CloudDeployHostGroupV2
    description: Cloud Deploy Host Group Controller V2
  - name: CloudDeployPlatform
    description: Cloud Deploy Platform Controller V2
  - name: CloudDeploySystems
    description: Cloud Deploy Systems Controller V2
  - name: CloudDeployProxyV2
    description: Cloud Deploy proxy Controller V2
  - name: CloudDeployListener
    description: Cloud Deploy Stage Listener Controller
  - name: ThirdSpecialManager
    description: Third-party Deploy System Specical Interfaces Controlller 
  - name: CloudDeployStageV3
    description: Cloud Deploy Stage Controller V3
paths:
  /cd-cloud-deploy/v2/services/{serviceId}/instances:
    get:
      tags:
        - CloudDeployXEnv
      summary: queryServiceInstances
      operationId: queryServiceInstances
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: serviceId
          in: path
          description: service id
          required: true
          type: string
        - name: stageName
          in: query
          description: stage name
          required: false
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '201':
          description: Created
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '201':
          description: Created
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v2/system/{id}/regions':
    get:
      tags:
        - CloudDeploySystems
      summary: querySystemRegions
      operationId: querySystemRegions
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: group ids
          required: true
          type: string
        - name: id
          in: path
          description: system id
          required: true
          type: string
        - name: deploySystem
          in: query
          description: deploySystem
          required: true
          type: string
        - name: region
          in: query
          description: region
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v2/system/{id}/regions/{regionId}/clusters':
    get:
      tags:
        - CloudDeploySystems
      summary: querySystemClusters
      operationId: querySystemClusters
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: group ids
          required: true
          type: string
        - name: id
          in: path
          description: system id
          required: true
          type: string
        - name: regionId
          in: path
          description: region id
          required: true
          type: string
        - name: deploySystem
          in: query
          description: deploySystem
          required: true
          type: string
        - name: region
          in: query
          description: region
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v2/statistics/deployment/rate':
    get:
      tags:
        - CloudDeployStatistics
      summary: queryDeploymentRate
      operationId: queryDeploymentRate
      description: Query the last 15 days deployment success rate
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v2/statistics/deployment/counts':
    get:
      tags:
        - CloudDeployStatistics
      summary: queryDeploymentCounts
      operationId: queryDeploymentCounts
      description: Query the number of deployments per day for the last 15 days
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v2/services/{id}/paths':
    get:
      tags:
        - CloudDeployInitV2
      summary: queryServiceDeployPaths
      operationId: queryServiceDeployPaths
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
        - name: id
          in: path
          description: service id
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v2/statistics/services':
    get:
      tags:
        - CloudDeployStatistics
      summary: queryActiveServices
      operationId: queryActiveServices
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: group ids
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found 
  '/cd-cloud-deploy/v2/system/{id}/namespace/{name}/services':
    get:
      tags:
        - CloudDeploySystems
      summary: queryNamespaceServices
      operationId: queryNamespaceServices
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: system id
          required: true
          type: string
        - name: name
          in: path
          description: namespace name
          required: true
          type: string
        - name: deploySystem
          in: query
          description: deploySystem
          required: true
          type: string
        - name: region
          in: query
          description: region
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: group ids
          required: true
          type: string
        - name: clusterType
          in: query
          description: cluster type
          required: false
          type: string
        - name: regionId
          in: query
          description: cdk region id
          required: false
          type: string
        - name: clusterId
          in: query
          description: cluster id
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v2/system/{id}/namespace':
    get:
      tags:
        - CloudDeploySystems
      summary: queryNamespace
      operationId: queryNamespace
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: system id
          required: true
          type: string
        - name: deploySystem
          in: query
          description: deploySystem
          required: true
          type: string
        - name: region
          in: query
          description: region
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: group ids
          required: true
          type: string
        - name: clusterType
          in: query
          description: cluster type
          required: false
          type: string
        - name: clusterId
          in: query
          description: cluster id
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found 
  /cd-cloud-deploy/v2/envs/events/copied:
    post:
      tags:
        - CloudDeployXEnv
      summary: canBeCopied
      operationId: canBeCopied
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - in: body
          name: body
          description: copy body
          required: true
          schema:
            $ref: '#/definitions/CopyBody'
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  /cd-cloud-deploy/v2/envs/events/copy:
    post:
      tags:
        - CloudDeployXEnv
      summary: copyEnvironment
      operationId: copyEnvironment
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - in: body
          name: body
          description: copy body
          required: true
          schema:
            $ref: '#/definitions/CopyBody'
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v2/stages/{id}/loadbalancers':
    get:
      tags:
        - CloudDeployListener
      summary: queryLoadbalancers
      operationId: queryLoadbalancers
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: group ids
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found       
  '/cd-cloud-deploy/v2/stages/{id}/loadbalancers/{loadbalancerId}':
    put:
      tags:
        - CloudDeployListener
      summary: modifyLoadbalancer
      operationId: modifyLoadbalancer
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - name: loadbalancerId
          in: path
          description: loadbalancerId
          required: true
          type: string
        - in: body
          name: body
          description: body
          required: true
          schema:
            $ref: '#/definitions/LoadbalancerBody'
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: group ids
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v2/stages/{id}/loadbalancers/{loadbalancerId}/listeners':
    post:
      tags:
        - CloudDeployListener
      summary: addListener
      operationId: addListener
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - name: loadbalancerId
          in: path
          description: loadbalancerId
          required: true
          type: string
        - in: body
          name: body
          description: body
          required: true
          schema:
            $ref: '#/definitions/ListenerBody'
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: group ids
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v2/stages/{id}/loadbalancers/{loadbalancerId}/listeners/{name}':
    put:
      tags:
        - CloudDeployListener
      summary: modifyListener
      operationId: modifyListener
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - name: loadbalancerId
          in: path
          description: loadbalancerId
          required: true
          type: string
        - name: name
          in: path
          description: listener name
          required: true
          type: string
        - in: body
          name: body
          description: body
          required: true
          schema:
            $ref: '#/definitions/ListenerModifyBody'
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: group ids
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
    delete:
      tags:
        - CloudDeployListener
      summary: removeListener
      operationId: removeListener
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - name: loadbalancerId
          in: path
          description: loadbalancerId
          required: true
          type: string
        - name: name
          in: path
          description: listener name
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: group ids
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  /cd-cloud-deploy/v2/stages/{id}/instances:
    get:
      tags:
        - CloudDeployStageV2
      summary: queryStageInstances
      operationId: queryStageInstancesUsingGET
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  /cd-cloud-deploy/v3/tasks:
    get:
      tags:
        - CloudDeployTasks
      summary: queryTasks
      operationId: queryTasks
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: page
          in: query
          description: page
          required: true
          type: string
        - name: size
          in: query
          description: size
          required: true
          type: string
        - name: keyword
          in: query
          description: keyword
          required: false
          type: string
        - name: status
          in: query
          description: status
          required: false
          type: string
        - name: deploySystem
          in: query
          description: deploySystem
          required: false
          type: string
        - name: sort
          in: query
          description: sort
          required: false
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v2/stages/{id}/configmaps':
    post:
      tags:
        - CloudDeployConfigMap
      summary: addConfigMap
      operationId: addConfigMap
      consumes:
        - application/json
      produces:
        - application/json
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - in: body
          name: body
          description: body
          required: true
          schema:
            $ref: '#/definitions/ConfigMapBody'
        - name: x-auth-groups
          in: header
          description: group id
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '201':
          description: Created
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
    get:
      tags:
        - CloudDeployConfigMap
      summary: queryConfigMaps
      operationId: queryConfigMaps
      consumes:
        - application/json
      produces:
        - application/json
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - name: page
          in: query
          description: page
          required: true
          type: string
        - name: size
          in: query
          description: size
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: group id
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v2/stages/{id}/configmaps/{configMapId}':
    get:
      tags:
        - CloudDeployConfigMap
      summary: queryConfigMap
      operationId: queryConfigMap
      consumes:
        - application/json
      produces:
        - application/json
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - name: configMapId
          in: path
          description: ConfigMapId
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: group id
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
    delete:
      tags:
        - CloudDeployConfigMap
      summary: removeConfigMap
      operationId: removeConfigMap
      consumes:
        - application/json
      produces:
        - application/json
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - name: configMapId
          in: path
          description: ConfigMapId
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: group id
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
    put:
      tags:
        - CloudDeployConfigMap
      summary: modifyConfigMap
      operationId: modifyConfigMap
      consumes:
        - application/json
      produces:
        - application/json
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - name: configMapId
          in: path
          description: ConfigMapId
          required: true
          type: string
        - in: body
          name: body
          description: body
          required: true
          schema:
            $ref: '#/definitions/ConfigMapBody'
        - name: x-auth-groups
          in: header
          description: group id
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v2/executions/{id}/configuration':
    get:
      tags:
        - CloudDeployXExecution
      summary: queryTaskConfiguration
      operationId: queryTaskConfiguration
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: executionId
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v2/executions/{id}/outputs':
    get:
      tags:
        - CloudDeployXExecution
      summary: queryTaskOutPuts
      operationId: queryTaskOutPuts
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: executionId
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v2/executions/{id}/log':
    get:
      tags:
        - CloudDeployXExecution
      summary: queryTaskLog
      operationId: queryTaskLog
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: executionId
          required: true
          type: string
        - name: ip
          in: query
          description: prometheus ip
          required: false
          type: string
        - name: instanceId
          in: query
          description: instanceId
          required: false
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v2/executions/{id}/status':
    get:
      tags:
        - CloudDeployXExecution
      summary: queryExecutionTaskStatus
      operationId: queryExecutionTaskStatus
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: executionId
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v2/executions/{id}':
    get:
      tags:
        - CloudDeployXExecution
      summary: queryTaskBasicInfo
      operationId: queryTaskBasicInfo
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: executionId
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
    post:
      tags:
        - CloudDeployXExecution
      summary: changeTask
      operationId: changeTask
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - in: body
          name: executionBody
          description: executionBody
          required: true
          schema:
            $ref: '#/definitions/EnvExecutionBody'
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: group ids
          required: true
          type: string
        - name: x-user-name
          in: header
          description: user name
          required: false
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '201':
          description: Created
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v2/stages/{id}/rules':
    get:
      tags:
        - CloudDeployStageV2
      summary: getDeployRule
      operationId: getDeployRule
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: stageId
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
    put:
      tags:
        - CloudDeployStageV2
      summary: updateDeployRule
      operationId: updateDeployRule
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: stageId
          required: true
          type: string
        - in: body
          name: DeployRuleRequestBody
          description: DeployRuleRequestBody
          required: true
          schema:
            $ref: '#/definitions/DeployRuleRequestBody'
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v2/artifacts/docker/services/{serviceId}/zones/{zone}/versions':
    get:
      tags:
        - CloudDeployImageV2
      summary: queryDockerVersions
      operationId: queryDockerVersions
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: serviceId
          in: path
          description: service id
          required: true
          type: string
        - name: zone
          in: path
          description: zone
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: group ids
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  /cd-cloud-deploy/v1/persistentvolumeclaims:
    get:
      tags:
        - CloudDeployPVC
      summary: queryPVCs
      operationId: queryPVCs
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: stage
          in: query
          description: stage name
          required: true
          type: string
        - name: region
          in: query
          description: region name
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v2/basic-templates/{deploySystem}':
    get:
      tags:
        - CloudDeployEnvTemplate
      summary: getEnvBasicTemplate
      operationId: getEnvBasicTemplate
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: deploySystem
          in: path
          description: deploySystem
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
    put:
      tags:
        - CloudDeployEnvTemplate
      summary: updateEnvBasicTemplate
      operationId: updateEnvBasicTemplate
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: deploySystem
          in: path
          description: deploySystem
          required: true
          type: string
        - in: body
          name: updateBasicTempateBody
          description: updateBasicTempateBody
          required: true
          schema:
            $ref: '#/definitions/ModifyTemplateBody'
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  /cd-cloud-deploy/v2/basic-templates:
    post:
      tags:
        - CloudDeployEnvTemplate
      summary: createEnvBasicTemplate
      operationId: createEnvBasicTemplate
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - in: body
          name: createBasciTemplateBody
          description: createBasciTemplateBody
          required: true
          schema:
            $ref: '#/definitions/BasicTemplateBody'
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '201':
          description: Created
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  /cd-cloud-deploy/v2/tasks:
    post:
      tags:
        - CloudDeployTasks
      summary: createTask
      operationId: createTask
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - in: body
          name: createTaskBody
          description: createTaskBody
          required: true
          schema:
            $ref: '#/definitions/CreateTaskBody'
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '201':
          description: Created
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v2/tasks/{id}':
    get:
      tags:
        - CloudDeployTasks
      summary: queryTaskDetail
      operationId: queryTaskDetail
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - in: path
          name: id
          description: id
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v2/tasks/{id}/status':
    get:
      tags:
        - CloudDeployTasks
      summary: queryTaskStatus
      operationId: queryTaskStatus
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - in: path
          name: id
          description: id
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
    put:
      tags:
        - CloudDeployTasks
      summary: callbackTaskStatus
      operationId: callbackTaskStatus
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - in: path
          name: id
          description: id
          required: true
          type: string
        - in: body
          name: callBackTaskStatusBody
          description: callBackTaskStatusBody
          required: true
          schema:
            $ref: '#/definitions/CallBackTaskStatusBody'
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v2/tasks/{id}/hosts':
    get:
      tags:
        - CloudDeployTasks
      summary: queryTaskHosts
      operationId: queryTaskHosts
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - in: path
          name: id
          description: id
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
    put:
      tags:
        - CloudDeployTasks
      summary: callbackTaskHosts
      operationId: callbackTaskHosts
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - in: path
          name: id
          description: id
          required: true
          type: string
        - in: body
          name: callbackHostsBody
          description: callbackHostsBody
          required: true
          schema:
            $ref: '#/definitions/CallBackTaskHostsBody'
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v2/tasks/{id}/logs':
    get:
      tags:
        - CloudDeployTasks
      summary: queryTaskLogs
      operationId: queryTaskLogs
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - in: path
          name: id
          description: id
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v2/envs/{id}/change':
    put:
      tags:
        - CloudDeployXEnv
      summary: updateProductInfo
      operationId: updateProductInfo
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - in: path
          name: id
          description: env id
          required: true
          type: string
        - in: body
          name: UpdateEnvProductInfoBody
          description: UpdateEnvProductInfoBody
          required: true
          schema:
            $ref: '#/definitions/UpdateEnvProductInfoBody'
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '201':
          description: Created
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  /cd-cloud-deploy/v2/templates:
    post:
      tags:
        - CloudDeployEnvTemplate
      summary: createEnvTemplate
      operationId: createEnvTemplate
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - in: body
          name: createTempateBody
          description: createTempateBody
          required: true
          schema:
            $ref: '#/definitions/TemplateRequestBody'
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '201':
          description: Created
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
    get:
      tags:
        - CloudDeployEnvTemplate
      summary: getEnvTemplates
      operationId: getEnvTemplates
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: keyword
          in: query
          description: keyword
          required: false
          type: string
        - name: deploySystem
          in: query
          description: deploySystem
          required: false
          type: string
        - name: type
          in: query
          description: type
          required: false
          type: string
        - name: page
          in: query
          description: page
          required: false
          type: string
        - name: size
          in: query
          description: size
          required: false
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v2/templates/{id}':
    post:
      tags:
        - CloudDeployEnvTemplate
      summary: copyEnvTemplate
      operationId: copyEnvTemplate
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - in: body
          name: copyTempateBody
          description: copyTempateBody
          required: true
          schema:
            $ref: '#/definitions/CopyTemplateBody'
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '201':
          description: Created
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
    get:
      tags:
        - CloudDeployEnvTemplate
      summary: getEnvTemplate
      operationId: getEnvTemplate
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
    delete:
      tags:
        - CloudDeployEnvTemplate
      summary: removeEnvTemplate
      operationId: removeEnvTemplate
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
    put:
      tags:
        - CloudDeployEnvTemplate
      summary: updateEnvTemplate
      operationId: updateEnvTemplate
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - in: body
          name: updateTempateBody
          description: updateTempateBody
          required: true
          schema:
            $ref: '#/definitions/ModifyTemplateBody'
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v2/stages/{id}/parameters':
    put:
      tags:
        - CloudDeployStageV2
      summary: updateStageParametersV2
      operationId: updateStageParametersV2
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - in: body
          name: updateParameters
          description: updateParameters
          required: true
          schema:
            $ref: '#/definitions/DeployParametersRequestBody'
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '201':
          description: Created
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
    get:
      tags:
        - CloudDeployStageV2
      summary: queryStageParametersV2
      operationId: queryStageParametersV2
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: stageId
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
    post:
      tags:
        - CloudDeployStageV2
      summary: addStageParametersV2
      operationId: addStageParametersV2
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - name: adddParameters
          in: body
          description: addParameters
          required: true
          schema:
            $ref: '#/definitions/DeployParametersAddRequestBody'
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '201':
          description: Created
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v2/stages/{id}/parameters/{parameterId}':
    delete:
      tags:
        - CloudDeployStageV2
      summary: deleteStageParametersV2
      operationId: deleteStageParametersV2
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - name: parameterId
          in: path
          description: parameterId
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '201':
          description: Created
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v2/driver/{deploySystem}/region/{region}/proxies':
    get:
      tags:
        - CloudDeployProxyV2
      summary: queryProxiesV2
      operationId: queryProxiesV2
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: deploySystem
          in: path
          description: deploySystem
          required: true
          type: string
        - name: region
          in: path
          description: region
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  /cd-cloud-deploy/v2/hosts:
    get:
      tags:
        - CloudDeployHostV2
      summary: queryHostsV2
      operationId: queryHostsV2
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: region
          in: query
          description: region
          required: true
          type: string
        - name: groupName
          in: query
          description: groupName
          required: false
          type: string
        - name: keyword
          in: query
          description: keyword
          required: false
          type: string
        - name: trustStatus
          in: query
          description: trustStatus
          required: false
          type: string
        - name: page
          in: query
          description: page
          required: false
          type: string
        - name: size
          in: query
          description: size
          required: false
          type: string
        - name: az
          in: query
          description: az
          required: false
          type: string
        - name: sort
          in: query
          description: sort
          required: false
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  /cd-cloud-deploy/v2/jenkins/jobs:
    get:
      tags:
        - CloudDeployTemplatesV2
      summary: queryJenkinsJobsV2
      operationId: queryJenkinsJobsV2
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: url
          in: query
          description: url
          required: true
          type: string
        - name: deploySystem
          in: query
          description: deploySystem
          required: false
          type: string
          default: dic
        - name: region
          in: query
          description: region
          required: false
          type: string
        - name: proxyId
          in: query
          description: proxyId
          required: false
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: true
          type: string
        - name: x-user
          in: header
          description: user
          required: false
          type: string
        - name: x-opt
          in: header
          description: pwd
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  /cd-cloud-deploy/v2/statistics:
    get:
      tags:
        - CloudDeployTemplatesV2
      summary: statisticsV2
      operationId: statisticsV2
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  /cd-cloud-deploy/v2/statistics/executions:
    get:
      tags:
        - CloudDeployTemplatesV2
      summary: executionsStatisticsV2
      operationId: executionsStatisticsV2
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: beginTime
          in: query
          description: beginTime
          required: false
          type: string
        - name: endTime
          in: query
          description: endTime
          required: false
          type: string
        - name: groupIds
          in: query
          description: 'Y/N exclude groups, groupId split by ,'
          required: false
          type: string
        - name: exclude
          in: query
          description: exclude
          required: false
          default: 'Y'
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v2/stages/{id}/outputs':
    get:
      tags:
        - CloudDeployStageV2
      summary: queryOutputs
      operationId: queryOutputsUsingGET
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: stageId
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '204':
          description: No Content
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
  '/cd-cloud-deploy/v2/stages/{id}/templates/{templateId}/properties':
    put:
      tags:
        - CloudDeployStageV2
      summary: updateStageTemplatePropertiesV2
      operationId: updateStageTemplatePropertiesV2
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - name: templateId
          in: path
          description: templateId
          required: true
          type: string
        - in: body
          name: updateStageTemplatePropertiesBody
          description: updateStageTemplatePropertiesBody
          required: true
          schema:
            $ref: '#/definitions/updateStageTemplatePropertiesBody'
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '201':
          description: Created
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  /cd-cloud-deploy/v2/formation/templates:
    get:
      tags:
        - CloudDeployTemplatesV2
      summary: queryFormationTemplates
      operationId: queryFormationTemplates
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: keywords
          in: query
          description: keywords
          required: false
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '204':
          description: No Content
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
  '/cd-cloud-deploy/v2/stages/{id}/templates/{templateId}/environments':
    delete:
      tags:
        - CloudDeployStageV2
      summary: releaseStageEnvironmentsV2
      operationId: releaseStageEnvironmentsV2
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - name: templateId
          in: path
          description: templateId
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '204':
          description: No Content
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
  /cd-cloud-deploy/v1/azs:
    get:
      tags:
        - CloudDeployAZ
      summary: queryAZS
      operationId: queryAZSUsingGET
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: region
          in: query
          description: region
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  /cd-cloud-deploy/v2/artifacts/docker:
    get:
      tags:
        - CloudDeployImageV2
      summary: queryArtifactsDockerPackagesV2
      operationId: queryArtifactsDockerPackagesV2
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: group ids
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v2/artifacts/docker/{path}/tags':
    get:
      tags:
        - CloudDeployImageV2
      summary: queryArtifactsDockerVersionsV2
      operationId: queryArtifactsDockerVersionsV2
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: path
          in: path
          description: path
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: group ids
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v2/stages/{id}/templates/{templateId}/instances':
    delete:
      tags:
        - CloudDeployStageV2
      summary: releaseStageInstancesV2
      operationId: releaseStageInstancesV2
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - name: templateId
          in: path
          description: templateId
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '204':
          description: No Content
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
  '/cd-cloud-deploy/v2/stages/{id}/templates/{templateId}':
    get:
      tags:
        - CloudDeployTemplatesV2
      summary: queryTemplateDetail
      operationId: queryTemplateDetail
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - name: templateId
          in: path
          description: templateId
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '201':
          description: Created
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
    put:
      tags:
        - CloudDeployTemplatesV2
      summary: updateCorenetTemplateV2
      operationId: updateCorenetTemplateV2
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - name: templateId
          in: path
          description: templateId
          required: true
          type: string
        - in: body
          name: corenetTemplate
          description: corenetTemplate
          required: true
          schema:
            $ref: '#/definitions/UpdateTemplateBody'
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '201':
          description: Created
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
    delete:
      tags:
        - CloudDeployTemplatesV2
      summary: deleteCorenetTemplateV2
      operationId: deleteCorenetTemplateV2
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - name: templateId
          in: path
          description: templateId
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '204':
          description: No Content
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
  '/cd-cloud-deploy/v2/stages/{id}/templates/{templateId}/config':
    put:
      tags:
        - CloudDeployTemplatesV2
      summary: updateCorenetTemplateConfigV2
      operationId: updateCorenetTemplateConfigV2
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - name: templateId
          in: path
          description: templateId
          required: true
          type: string
        - in: body
          name: corenetTemplateInputs
          description: corenetTemplateInputs
          required: true
          schema:
            $ref: '#/definitions/DeployInputsRequestBody'
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '201':
          description: Created
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v2/stages/{id}/templates':
    get:
      tags:
        - CloudDeployTemplatesV2
      summary: queryCorenetTemplatesV2
      operationId: queryCorenetTemplatesV2
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
    post:
      tags:
        - CloudDeployTemplatesV2
      summary: addCorenetTemplateV2
      operationId: addCorenetTemplateV2
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - in: body
          name: corenetTemplate
          description: corenetTemplate
          required: true
          schema:
            $ref: '#/definitions/CorenetTemplate'
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '201':
          description: Created
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
    put:
      tags:
        - CloudDeployTemplatesV2
      summary: updateTemplateV2
      operationId: updateTemplateV2
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - in: body
          name: updateTemplatesBody
          description: updateTemplatesBody
          required: true
          schema:
            $ref: '#/definitions/updateTemplatesBody'
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '201':
          description: Created
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
    delete:
      tags:
        - CloudDeployTemplatesV2
      summary: removeDynamicTemplate
      operationId: removeDynamicTemplateUsingDelete
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '201':
          description: Created
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  /cd-cloud-deploy/v2/envs/events/change:
    post:
      tags:
        - CloudDeployXEnv
      summary: serviceEventByServiceId
      operationId: serviceEventByServiceId
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - in: body
          name: message
          description: topic message
          required: true
          schema:
            $ref: '#/definitions/ServiceTopic'
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  /cd-cloud-deploy/v2/envs/events/favorite:
    post:
      tags:
        - CloudDeployXEnv
      summary: favoriteEventByServiceId
      operationId: favoriteEventByServiceId
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - in: body
          name: message
          description: topic message
          required: true
          schema:
            $ref: '#/definitions/FavoriteTopic'
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v2/envs/{id}':
    get:
      tags:
        - CloudDeployXEnv
      summary: queryEnvByIdV2
      operationId: queryEnvByIdV2
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
    put:
      tags:
        - CloudDeployXEnv
      summary: updateEnvV2
      operationId: updateEnvV2
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - in: body
          name: updateEnvBodyV2
          description: updateEnvBodyV2
          required: true
          schema:
            $ref: '#/definitions/UpdateEnvBodyV2'
        - name: mock
          in: query
          description: mock
          default: false
          required: false
          type: boolean
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '201':
          description: Created
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v2/artifacts/services/{serviceName}/regions/{region}/versions':
    get:
      tags:
        - CloudDeployImageV2
      summary: queryInstancePackageV2
      operationId: queryInstancePackageV2
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: serviceName
          in: path
          description: serviceName
          required: true
          type: string
        - name: region
          in: path
          description: region
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v2/artifacts/regions/{region}/versions':
    get:
      tags:
        - CloudDeployImageV2
      summary: queryServicePackages
      operationId: queryServicePackagesUsingGet
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: region
          in: path
          description: region
          required: true
          type: string
        - name: serviceId
          in: query
          description: serviceId
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v2/stages/{id}/versions':
    put:
      tags:
        - CloudDeployStageV2
      summary: updateServiceVersionV2
      operationId: updateServiceVersionV2
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - in: body
          name: updateServiceIdsVersion
          description: service id and version list
          required: true
          schema:
            $ref: '#/definitions/UpdateServiceIdsVersion'
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: group id
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '201':
          description: Created
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v2/services/{serviceId}/offering':
    get:
      tags:
        - CloudDeployInitV2
      summary: serviceOfferingV2
      operationId: queryServicesOfferingV2
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
        - name: serviceId
          in: path
          description: service id
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  /cd-cloud-deploy/v2/services:
    get:
      tags:
        - CloudDeployInitV2
      summary: queryServicesV2
      operationId: queryServicesV2
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
        - name: serviceName
          in: query
          description: service name
          required: false
          type: string
        - name: expectAll
          in: query
          description: >-
            when expecAll is true and app in extranet response all
            services,otherwise response group services
          default: false
          required: false
          type: boolean
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  /cd-cloud-deploy/v2/executions:
    get:
      tags:
        - CloudDeployXExecution
      summary: queryAllExecutionHistoryV2
      operationId: queryAllExecutionHistoryV2
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: page
          in: query
          description: page
          required: true
          type: string
        - name: startTime
          in: query
          description: startTime
          required: true
          type: string
        - name: endTime
          in: query
          description: endTime
          required: false
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: false
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: false
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v2/stages/{id}/accounts':
    get:
      tags:
        - CloudDeployStageV2
      summary: queryAccountsV2
      operationId: queryAccountsByStageIdV2
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - name: accountName
          in: query
          description: account name
          required: false
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v2/stages/{id}/groups':
    get:
      tags:
        - CloudDeployHostGroupV2
      summary: queryHostGroupV2ByStageId
      operationId: queryHostGroupV2ByStageId
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: stageid
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  /cd-cloud-deploy/v2/groups:
    get:
      tags:
        - CloudDeployHostGroupV2
      summary: queryHostGroupV2
      operationId: queryHostGroupV2
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: region
          in: query
          description: region
          required: true
          type: string
        - name: id
          in: query
          description: stageid
          required: false
          type: string
        - name: keyword
          in: query
          description: keyword
          required: false
          type: string
        - name: page
          in: query
          description: page
          required: false
          type: string
        - name: size
          in: query
          description: size
          required: false
          type: string
        - name: exactMatch
          in: query
          description: exactMatch
          required: false
          type: string
        - name: trustStatus
          in: query
          description: trustStatus
          required: false
          type: string
        - name: az
          in: query
          description: az
          required: false
          type: string
        - name: sort
          in: query
          description: sort
          required: false
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: group ids
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v2/stages/{id}/actions':
    get:
      tags:
        - CloudDeployStageV2
      summary: queryActionsV2
      operationId: queryActionsV2
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v2/stages/{id}/operations':
    get:
      tags:
        - CloudDeployStageV2
      summary: queryComponentOperations
      operationId: queryComponentOperations
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  /cd-cloud-deploy/v2/versions:
    post:
      tags:
        - CloudDeployVersions
      summary: queryServiceVersionsV2
      operationId: queryServiceVersionsV2
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: body
          in: body
          description: services id array and stageName
          required: true
          schema:
            $ref: '#/definitions/ServiceVersionsRequest'
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: group ids
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  /cd-cloud-deploy/v1/stages:
    post:
      tags:
        - CloudDeployStage
      summary: addResource
      operationId: addResource
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - in: body
          name: addResourceRequestBody
          description: addResourceRequestBody
          required: true
          schema:
            $ref: '#/definitions/AddResourceRequestBody'
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v2/stages/{id}/executions':
    get:
      tags:
        - CloudDeployXExecution
      summary: queryXExecutionStatus
      operationId: queryXExecutionStatus
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - name: executionId
          in: query
          description: executionId
          required: false
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: false
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: false
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
    post:
      tags:
        - CloudDeployXExecution
      summary: deployStageExecutionV2
      operationId: deployStageExecutionV2
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - name: executionId
          in: query
          description: executionId
          required: false
          type: string
        - in: body
          name: executionBody
          description: executionBody
          required: true
          schema:
            $ref: '#/definitions/EnvExecutionBody'
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: group ids
          required: true
          type: string
        - name: x-user-name
          in: header
          description: user name
          required: false
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '201':
          description: Created
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v2/envs/{id}/executions':
    get:
      tags:
        - CloudDeployXExecution
      summary: xqueryExecutions
      operationId: xqueryExecutions
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - name: page
          in: query
          description: page
          required: true
          type: string
        - name: size
          in: query
          description: size
          required: true
          type: string
        - name: name
          in: query
          description: name
          required: false
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: false
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: false
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v2/envs/{id}/statistics':
    get:
      tags:
        - CloudDeployXEnv
      summary: xStatistics
      operationId: xStatistics
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: false
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: false
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v2/envs/{serviceId}/deletion':
    get:
      tags:
        - CloudDeployXEnv
      summary: queryXEnvsDeletion
      operationId: queryXEnvsDeletion
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: serviceId
          in: path
          description: serviceId
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: false
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
        - name: x-auth-groups
          in: header
          description: group ids
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  /cd-cloud-deploy/v2/envs:
    post:
      tags:
        - CloudDeployXEnv
      summary: addXEnvs
      operationId: addXEnvs
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - in: body
          name: xEnvRequestBody
          description: xEnvRequestBody
          required: true
          schema:
            $ref: '#/definitions/XEnvRequestBody'
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: false
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: false
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '201':
          description: Created
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
    get:
      tags:
        - CloudDeployXEnv
      summary: queryXEnvs
      operationId: queryXEnvs
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: favorite
          in: query
          description: favorite
          required: false
          type: string
        - name: keyword
          in: query
          description: keyword
          required: false
          type: string
        - name: stageStr
          in: query
          description: stageStr
          required: false
          type: string
        - name: exactMatch
          in: query
          description: exactMatch
          required: false
          type: string
        - name: serviceId
          in: query
          description: serviceId
          required: false
          type: string
        - name: page
          in: query
          description: page
          required: false
          type: string
        - name: size
          in: query
          description: size
          required: false
          type: string
        - name: deploySystem
          in: query
          description: deploySystem
          required: false
          type: string
        - name: available
          in: query
          description: available
          required: false
          type: string
        - name: workspaceId
          in: query
          description: workspaceId
          required: false
          type: string
        - name: sort
          in: query
          description: sort 
          required: false
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: false
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: false
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
    delete:
      tags:
        - CloudDeployXEnv
      summary: deleteXEnvsByServiceId
      operationId: deleteXEnvsByServiceId
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: serviceId
          in: query
          description: serviceId
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: false
          type: string
        - name: x-auth-groups
          in: header
          description: group ids
          required: false
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '204':
          description: No Content
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
  /cd-cloud-deploy/v2/cloudsop-envs/{envId}:
    get:
      tags:
        - CloudDeployXEnv
      summary: queryCloudsopEnvDetails
      operationId: queryCloudsopEnvDetails
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: region
          in: query
          description: region
          required: false
          type: string
        - name: platId
          in: query
          description: platId
          required: false
          type: string
        - name: envId
          in: path
          description: envId
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
  /cd-cloud-deploy/v2/cloudsop-envs/{envId}:
    get:
      tags:
        - CloudDeployXEnv
      summary: queryCloudsopEnvDetails
      operationId: queryCloudsopEnvDetails
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: region
          in: query
          description: region
          required: false
          type: string
        - name: platId
          in: query
          description: platId
          required: false
          type: string
        - name: envId
          in: path
          description: envId
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  /cd-cloud-deploy/v1/registrys:
    get:
      tags:
        - Registry
      summary: getRegistry
      operationId: getRegistry
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '201':
          description: Created
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
    delete:
      tags:
        - Registry
      summary: removeRegistry
      operationId: removeRegistry
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: body
          in: body
          description: registry body
          required: true
          schema:
            $ref: '#/definitions/RegistryBody'
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '201':
          description: Created
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
    put:
      tags:
        - Registry
      summary: modifyRegistry
      operationId: modifyRegistry
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: body
          in: body
          description: registry body
          required: true
          schema:
            $ref: '#/definitions/RegistryBody'
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '201':
          description: Created
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
    post:
      tags:
        - Registry
      summary: addRegistry
      operationId: addRegistry
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: body
          in: body
          description: registry body
          required: true
          schema:
            $ref: '#/definitions/RegistryBody'
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '201':
          description: Created
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  /cd-cloud-deploy/v1/healthcheck:
    get:
      tags:
        - Health
      summary: health check
      operationId: isAlive
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      responses:
        '200':
          description: OK
          schema:
            type: boolean
        '201':
          description: Created
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  /cd-cloud-deploy/v1/accounts:
    post:
      tags:
        - CloudDeployTemplates
      summary: queryAccounts
      operationId: queryAccounts
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - in: body
          name: accountRequestBody
          description: accountRequestBody
          required: true
          schema:
            type: object
            additionalProperties:
              type: string
        - name: region
          in: query
          description: region
          required: false
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  /cd-cloud-deploy/v1/artifacts/docker:
    get:
      tags:
        - CloudDeployImage
      summary: queryArtifacts
      operationId: queryArtifactsUsingGET
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: region
          in: query
          description: region
          required: false
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  /cd-cloud-deploy/v1/artifacts/docker/path:
    get:
      tags:
        - CloudDeployImage
      summary: queryArtifactDockerPath
      operationId: queryArtifactDockerPathUsingGET
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: region
          in: query
          description: region
          required: false
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v1/artifacts/docker/{name}/tags':
    get:
      tags:
        - CloudDeployImage
      summary: queryArtifactDockerTags
      operationId: queryArtifactDockerTagsUsingGET
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: name
          in: path
          description: name
          required: true
          type: string
        - name: region
          in: query
          description: region
          required: false
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v1/artifacts/services/{serviceName}/regions/{region}/versions':
    get:
      tags:
        - CloudDeployImage
      summary: queryInstancePackage
      operationId: queryInstancePackageUsingGET
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: serviceName
          in: path
          description: serviceName
          required: true
          type: string
        - name: region
          in: path
          description: region
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  /cd-cloud-deploy/v1/blueprints/templates:
    get:
      tags:
        - CloudDeployTemplates
      summary: queryDeploymanTemplate
      operationId: queryDeploymanTemplateUsingGET
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: query
          description: id
          required: false
          type: string
        - name: url
          in: query
          description: url
          required: true
          type: string
        - name: region
          in: query
          description: region
          required: true
          type: string
        - name: deploySystem
          in: query
          description: region
          required: false
          type: string
        - name: username
          in: query
          description: username
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  /cd-cloud-deploy/v1/cloudstage/templates:
    get:
      tags:
        - CloudDeployTemplates
      summary: queryStageTemplates
      operationId: queryStageTemplatesUsingGET
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
        - name: keyword
          in: query
          description: keyword
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  /cd-cloud-deploy/v1/versions:
    post:
      tags:
        - CloudDeployEnv
      summary: queryServiceVersions
      operationId: queryServiceVersions
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: body
          in: body
          description: services name array
          required: true
          schema:
            $ref: '#/definitions/ServiceVersionsRequest'
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  /cd-cloud-deploy/v1/envs:
    get:
      tags:
        - CloudDeployEnv
      summary: queryEnvsByGroupId
      operationId: queryEnvsByGroupIdUsingGET
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: owner
          in: query
          description: owner
          required: false
          type: string
        - name: favorite
          in: query
          description: favorite
          required: false
          type: string
        - name: keyword
          in: query
          description: keyword
          required: false
          type: string
        - name: stageStr
          in: query
          description: stageStr
          required: false
          type: string
        - name: exactMatch
          in: query
          description: exactMatch
          required: false
          type: string
        - name: serviceName
          in: query
          description: serviceName
          required: false
          type: string
        - name: page
          in: query
          description: page
          required: false
          type: string
        - name: size
          in: query
          description: size
          required: false
          type: string
        - name: deploySystem
          in: query
          description: deploySystem
          required: false
          type: string
        - name: sort
          in: query
          description: sort
          required: false
          type: string
        - name: available
          in: query
          description: available
          required: false
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
    post:
      tags:
        - CloudDeployEnv
      summary: addEnvs
      operationId: addEnvsUsingPOST
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - in: body
          name: envRequestBody
          description: envRequestBody
          required: true
          schema:
            $ref: '#/definitions/EnvRequestBody'
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '201':
          description: Created
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
    delete:
      tags:
        - CloudDeployEnv
      summary: removeEnvsByServiceName
      operationId: removeEnvsByServiceNameUsingDELETE
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: serviceName
          in: query
          description: serviceName
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '204':
          description: No Content
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
  /cd-cloud-deploy/v1/envs/correlate:
    get:
      tags:
        - CloudDeployEnv
      summary: queryCloudsopCorrelateEnv
      operationId: queryCloudsopCorrelateEnvUsingGET
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: deploySystem
          in: query
          description: deploy system
          required: true
          type: string
        - name: region
          in: query
          description: region
          required: false
          type: string
        - name: platId
          in: query
          description: platId
          required: false
          type: string
        - name: stage
          in: query
          description: stage
          required: false
          type: string
        - name: keyword
          in: query
          description: keyword
          required: false
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v1/envs/{id}':
    get:
      tags:
        - CloudDeployEnv
      summary: queryEnvById
      operationId: queryEnvByIdUsingGET
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
    delete:
      tags:
        - CloudDeployEnv
      summary: deleteEnv
      operationId: deleteEnvUsingDELETE
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '204':
          description: No Content
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
  '/cd-cloud-deploy/v1/envs/{id}/correlate':
    get:
      tags:
        - CloudDeployEnv
      summary: queryCloudsopCorrelateEnvById
      operationId: queryCloudsopCorrelateEnvByIdUsingGET
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: region
          in: query
          description: region
          required: false
          type: string
        - name: platId
          in: query
          description: platId
          required: false
          type: string
        - name: id
          in: path
          description: id
          required: true
          type: string
        - name: keyword
          in: query
          description: keyword
          required: false
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v1/envs/{id}/favorite':
    post:
      tags:
        - CloudDeployEnv
      summary: addFavoriteEnv
      operationId: addFavoriteEnvUsingPOST
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '201':
          description: Created
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
    delete:
      tags:
        - CloudDeployEnv
      summary: removeFavoriteEnv
      operationId: removeFavoriteEnvUsingDELETE
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '204':
          description: No Content
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
  '/cd-cloud-deploy/v1/envs/{serviceName}/deletion':
    get:
      tags:
        - CloudDeployEnv
      summary: queryEnvsDeletion
      operationId: queryEnvsDeletionUsingGET
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: serviceName
          in: path
          description: serviceName
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  /cd-cloud-deploy/v1/executions:
    get:
      tags:
        - CloudDeployExecution
      summary: queryExecutionHistory
      operationId: queryExecutionHistoryUsingGET
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: envName
          in: query
          description: envName
          required: false
          type: string
        - name: page
          in: query
          description: page
          required: true
          type: string
        - name: startTime
          in: query
          description: startTime
          required: false
          type: string
        - name: endTime
          in: query
          description: endTime
          required: false
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v1/group/{groupId}':
    get:
      tags:
        - CloudDeployTemplates
      summary: queryGroupUsers
      operationId: queryGroupUsersUsingGET
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: groupId
          in: path
          description: groupId
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  /cd-cloud-deploy/v1/groups:
    get:
      tags:
        - CloudDeployHostGroup
      summary: queryHostGroup
      operationId: queryHostGroupUsingGET
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: region
          in: query
          description: region
          required: true
          type: string
        - name: az
          in: query
          description: az
          required: false
          type: string
        - name: id
          in: query
          description: stageid
          required: false
          type: string
        - name: keyword
          in: query
          description: keyword
          required: false
          type: string
        - name: page
          in: query
          description: page
          required: false
          type: string
        - name: size
          in: query
          description: size
          required: false
          type: string
        - name: exactMatch
          in: query
          description: exactMatch
          required: false
          type: string
        - name: trustStatus
          in: query
          description: trustStatus
          required: false
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
    post:
      tags:
        - CloudDeployHostGroup
      summary: addHostGroup
      operationId: addHostGroupUsingPOST
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: region
          in: query
          description: region
          required: true
          type: string
        - name: az
          in: query
          description: az
          required: true
          type: string
        - in: body
          name: hostGroupRequestBody
          description: hostGroupRequestBody
          required: true
          schema:
            $ref: '#/definitions/AnsibleHostGroupRequestBody'
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '201':
          description: Created
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v1/groups/{id}':
    put:
      tags:
        - CloudDeployHostGroup
      summary: updateHostgroups
      operationId: updateHostgroupsUsingPUT
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - in: body
          name: ansibleHostGroupRequestBody
          description: ansibleHostGroupRequestBody
          required: true
          schema:
            $ref: '#/definitions/AnsibleHostGroupRequestBody'
        - name: id
          in: path
          description: id
          required: true
          type: string
        - name: region
          in: query
          description: region
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '201':
          description: Created
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
    delete:
      tags:
        - CloudDeployHostGroup
      summary: deleteHostGroup
      operationId: deleteHostGroupUsingDELETE
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - name: region
          in: query
          description: region
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '204':
          description: No Content
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
  /cd-cloud-deploy/v1/hosts:
    get:
      tags:
        - CloudDeployHost
      summary: queryHosts
      operationId: queryHostsUsingGET
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: region
          in: query
          description: region
          required: true
          type: string
        - name: az
          in: query
          description: az
          required: false
          type: string
        - name: owner
          in: query
          description: owner
          required: false
          type: string
        - name: osName
          in: query
          description: osName
          required: false
          type: string
        - name: osArch
          in: query
          description: osArch
          required: false
          type: string
        - name: osVersion
          in: query
          description: osVersion
          required: false
          type: string
        - name: groupName
          in: query
          description: groupName
          required: false
          type: string
        - name: hostName
          in: query
          description: hostName
          required: false
          type: string
        - name: exactMatch
          in: query
          description: exactMatch
          required: false
          type: string
        - name: hostIp
          in: query
          description: hostIp
          required: false
          type: string
        - name: trustStatus
          in: query
          description: trustStatus
          required: false
          type: string
        - name: page
          in: query
          description: page
          required: false
          type: string
        - name: size
          in: query
          description: size
          required: false
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
    post:
      tags:
        - CloudDeployHost
      summary: addHosts
      operationId: addHostsUsingPOST
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: region
          in: query
          description: region
          required: true
          type: string
        - name: az
          in: query
          description: az
          required: true
          type: string
        - in: body
          name: addHostsRequestBody
          description: addHostsRequestBody
          required: true
          schema:
            $ref: '#/definitions/AddHostsRequestBody'
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '201':
          description: Created
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v1/hosts/{id}':
    put:
      tags:
        - CloudDeployHost
      summary: updateHost
      operationId: updateHostUsingPUT
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - in: body
          name: host
          description: host
          required: true
          schema:
            type: object
            additionalProperties:
              type: object
        - name: id
          in: path
          description: id
          required: true
          type: string
        - name: region
          in: query
          description: region
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '201':
          description: Created
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
    delete:
      tags:
        - CloudDeployHost
      summary: deleteHost
      operationId: deleteHostUsingDELETE
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - name: region
          in: query
          description: region
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '204':
          description: No Content
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
  /cd-cloud-deploy/v1/jenkins/jobs:
    get:
      tags:
        - CloudDeployTemplates
      summary: queryJenkinsJobs
      operationId: queryJenkinsJobsUsingGET
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: url
          in: query
          description: url
          required: true
          type: string
        - name: deploySystem
          in: query
          description: deploySystem
          required: false
          type: string
          default: dic
        - name: region
          in: query
          description: region
          required: false
          type: string
        - name: proxyId
          in: query
          description: proxyId
          required: false
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  /cd-cloud-deploy/v1/packages:
    get:
      tags:
        - CloudDeployTemplates
      summary: queryPackageList
      operationId: queryPackageListUsingGET
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: proxyId
          in: query
          description: proxy id
          required: false
          type: string
        - name: dmkUrl
          in: query
          description: dmkUrl
          required: true
          type: string
        - name: region
          in: query
          description: region
          required: false
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
        - name: dmk-user
          in: header
          description: dmk user
          required: true
          type: string
        - name: dmk-opt
          in: header
          description: dmk pwd
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v1/packages/{packageName}/versions':
    get:
      tags:
        - CloudDeployTemplates
      summary: queryPackageVersions
      operationId: queryPackageVersionsUsingGET
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: proxyId
          in: query
          description: proxy id
          required: false
          type: string
        - name: packageName
          in: path
          description: packageName
          required: true
          type: string
        - name: dmkUrl
          in: query
          description: dmkUrl
          required: true
          type: string
        - name: region
          in: query
          description: region
          required: false
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
        - name: dmk-user
          in: header
          description: dmk user
          required: true
          type: string
        - name: dmk-opt
          in: header
          description: dmk pwd
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  /cd-cloud-deploy/v1/regions:
    get:
      tags:
        - CloudDeployTemplates
      summary: queryRegions
      operationId: queryRegionsUsingGET
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: deploySystem
          in: query
          description: deploySystem
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v1/stage/{resourceId}/executions/{taskId}/callback':
    put:
      tags:
        - CloudDeployExecution
      summary: executionCallback
      operationId: executionCallbackUsingPUT
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: resourceId
          in: path
          description: resourceId
          required: true
          type: string
        - name: taskId
          in: path
          description: taskId
          required: true
          type: string
        - in: body
          name: body
          description: body
          required: true
          schema:
            $ref: '#/definitions/ExecutionCallbackRequestBody'
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '201':
          description: Created
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v1/stages/{id}':
    delete:
      tags:
        - CloudDeployStage
      summary: removeResource
      operationId: removeResource
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '204':
          description: No Content
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
    get:
      tags:
        - CloudDeployStage
      summary: queryStageDetail
      operationId: queryStageDetailUsingGET
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
    put:
      tags:
        - CloudDeployStage
      summary: updateStage
      operationId: updateStageUsingPUT
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - in: body
          name: updateStageBody
          description: updateStageBody
          required: true
          schema:
            $ref: '#/definitions/UpdateStageBody'
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '201':
          description: Created
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v1/stages/{id}/accounts':
    get:
      tags:
        - CloudDeployStage
      summary: queryAccounts
      operationId: queryAccountsByStageId
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v1/stages/{id}/actions':
    get:
      tags:
        - CloudDeployStage
      summary: queryActions
      operationId: queryActionsUsingGET
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v1/stages/{id}/autoscaling':
    get:
      tags:
        - CloudDeployAutoscaling
      summary: queryAutoscaling
      operationId: queryAutoscalingUsingGET
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
    post:
      tags:
        - CloudDeployAutoscaling
      summary: addAutoscaling
      operationId: addAutoscalingUsingPOST
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - in: body
          name: autoscalingBody
          description: autoscalingBody
          required: true
          schema:
            $ref: '#/definitions/AutoscalingRequestBody'
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '201':
          description: Created
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
    delete:
      tags:
        - CloudDeployAutoscaling
      summary: deleteAutoscaling
      operationId: deleteAutoscalingUsingDELETE
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '204':
          description: No Content
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
  '/cd-cloud-deploy/v1/stages/{id}/configs':
    get:
      tags:
        - CloudDeployStage
      summary: queryStageConfigs
      operationId: queryStageConfigsUsingGET
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
    put:
      tags:
        - CloudDeployStage
      summary: updateInputs
      operationId: updateInputsUsingPUT
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - in: body
          name: updateInputs
          description: updateInputs
          required: true
          schema:
            $ref: '#/definitions/DeployInputsRequestBody'
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '201':
          description: Created
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
    post:
      tags:
        - CloudDeployStage
      summary: addInputs
      operationId: addInputsUsingPOST
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - in: body
          name: updateInputs
          description: updateInputs
          required: true
          schema:
            $ref: '#/definitions/DeployInputsRequestBody'
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '201':
          description: Created
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v1/stages/{id}/executions':
    get:
      tags:
        - CloudDeployExecution
      summary: queryExecutionStatus
      operationId: queryExecutionStatusUsingGET
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
    post:
      tags:
        - CloudDeployExecution
      summary: deployStageExecution
      operationId: deployStageExecutionUsingPOST
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - in: body
          name: executionBody
          description: executionBody
          required: true
          schema:
            $ref: '#/definitions/EnvExecutionBody'
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: true
          type: string
        - name: x-user-name
          in: header
          description: user name
          required: false
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '201':
          description: Created
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v1/stages/{id}/executions/history':
    get:
      tags:
        - CloudDeployExecution
      summary: queryExecutions
      operationId: queryExecutionsUsingGET
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - name: page
          in: query
          description: page
          required: false
          type: string
        - name: size
          in: query
          description: size
          required: false
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v1/stages/{id}/executions/{executionId}/rollback':
    post:
      tags:
        - CloudDeployExecution
      summary: rollbackExecution
      operationId: rollbackExecutionUsingPOST
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - name: executionId
          in: path
          description: executionId
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '201':
          description: Created
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v1/stages/{id}/instances':
    get:
      tags:
        - CloudDeployStage
      summary: queryInstances
      operationId: queryInstancesUsingGET
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v1/stages/{id}/instances/{instanceId}':
    get:
      tags:
        - CloudDeployStage
      summary: queryInstanceDetial
      operationId: queryInstanceDetialUsingGET
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - name: instanceId
          in: path
          description: instanceId
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
    delete:
      tags:
        - CloudDeployStage
      summary: deleteInstance
      operationId: deleteInstanceUsingDELETE
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - name: instanceId
          in: path
          description: instanceId
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v1/stages/{id}/cloudeyetemplates':
    get:
      tags:
        - CloudDeployTemplates
      summary: queryCloudeyeTemplates
      operationId: queryCloudeyeTemplatesUsingGET
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - name: templatesName
          in: query
          description: templatesName
          required: false
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  /cd-cloud-deploy/v2/cloudeye/templates:
    get:
      tags:
        - CloudDeployTemplatesV2
      summary: queryCloudeyeTemplatesV2
      operationId: queryCloudeyeTemplatesV2UsingGET
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: region
          in: query
          description: region
          required: false
          type: string
        - name: x-user
          in: header
          description: userName
          required: true
          type: string
        - name: x-opt
          in: header
          description: pwd
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: group ids
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  /cd-cloud-deploy/v2/cloudeye/scopes:
    get:
      tags:
        - CloudDeployTemplatesV2
      summary: queryCloudeyeScopes
      operationId: queryCloudeyeScopesUsingGET
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: region
          in: query
          description: region
          required: false
          type: string
        - name: x-user
          in: header
          description: userName
          required: true
          type: string
        - name: x-opt
          in: header
          description: pwd
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: group ids
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  /cd-cloud-deploy/v3/ocloud/systems/{systemId}/ocloud-zones:
    get:
      tags:
        - ThirdSpecialManager
      summary: getOcloudZones
      operationId: getOcloudZones
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: region
          in: query
          description: region
          required: false
          type: string
        - name: systemId
          in: path
          description: systemId
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: group ids
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  /cd-cloud-deploy/v3/ocloud/systems/{systemId}/ocloud-zones/{zoneName}/services:
    get:
      tags:
        - ThirdSpecialManager
      summary: getOcloudServices
      operationId: getOcloudServices
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: region
          in: query
          description: region
          required: false
          type: string
        - name: systemId
          in: path
          description: systemId
          required: true
          type: string
        - name: zoneName
          in: path
          description: zoneName
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: group ids
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  /cd-cloud-deploy/v2/csm:
    get:
      tags:
        - CloudDeployTemplatesV2
      summary: queryDmkCsm
      operationId: queryDmkCsmUsingGET
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: stageId
          in: query
          description: stage id
          required: false
          type: string
        - name: proxyId
          in: query
          description: proxy id
          required: false
          type: string
        - name: dmkUrl
          in: query
          description: dmkUrl
          required: false
          type: string
        - name: region
          in: query
          description: region
          required: false
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
        - name: dmk-user
          in: header
          description: dmk user
          required: false
          type: string
        - name: dmk-opt
          in: header
          description: dmk pwd
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  /cd-cloud-deploy/v2/assetGroups:
    get:
      tags:
        - CloudDeployTemplatesV2
      summary: queryDmkAssetGroups
      operationId: queryDmkAssetGroupsUsingGET
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: stageId
          in: query
          description: stage id
          required: false
          type: string
        - name: keyWord
          in: query
          description: key word
          required: false
          type: string
        - name: proxyId
          in: query
          description: proxy id
          required: false
          type: string
        - name: dmkUrl
          in: query
          description: dmkUrl
          required: false
          type: string
        - name: region
          in: query
          description: region
          required: false
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
        - name: dmk-user
          in: header
          description: dmk user
          required: false
          type: string
        - name: dmk-opt
          in: header
          description: dmk pwd
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  /cd-cloud-deploy/v2/sshUsers:
    get:
      tags:
        - CloudDeployTemplatesV2
      summary: queryDmkSshUsers
      operationId: queryDmkSshUsersUsingGET
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: stageId
          in: query
          description: stage id
          required: false
          type: string
        - name: assetGroupId
          in: query
          description: asset group id
          required: true
          type: string
        - name: proxyId
          in: query
          description: proxy id
          required: false
          type: string
        - name: dmkUrl
          in: query
          description: dmkUrl
          required: false
          type: string
        - name: region
          in: query
          description: region
          required: false
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
        - name: dmk-user
          in: header
          description: dmk user
          required: false
          type: string
        - name: dmk-opt
          in: header
          description: dmk pwd
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  /cd-cloud-deploy/v2/domains:
    get:
      tags:
        - CloudDeployTemplatesV2
      summary: queryAosDomains
      operationId: queryAosDomainsUsingGET
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: system
          in: query
          description: system
          required: true
          type: string
        - name: region
          in: query
          description: region
          required: false
          type: string
        - name: keyword
          in: query
          description: keyword
          required: false
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: group ids
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  /cd-cloud-deploy/v2/projects:
    get:
      tags:
        - CloudDeployTemplatesV2
      summary: queryAosProjects
      operationId: queryAosProjectsUsingGET
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: system
          in: query
          description: system
          required: true
          type: string
        - name: region
          in: query
          description: region
          required: false
          type: string
        - name: domain
          in: query
          description: domainName
          required: true
          type: string
        - name: domainId
          in: query
          description: domainId
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: group ids
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v1/stages/{id}/inventory':
    post:
      tags:
        - CloudDeployStage
      summary: addStageInventory
      operationId: addStageInventoryUsingPOST
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - in: body
          name: inventory
          description: inventory
          required: true
          schema:
            type: object
            additionalProperties:
              type: object
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '201':
          description: Created
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
    get:
      tags:
        - CloudDeployStage
      summary: queryCloudeyeHosts
      operationId: queryCloudeyeHostsUsingGET
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - name: page
          in: query
          description: page
          required: false
          type: string
        - name: size
          in: query
          description: size
          required: false
          type: string
        - name: keyword
          in: query
          description: keyword
          required: false
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v1/stages/{id}/inventory/{hostId}':
    delete:
      tags:
        - CloudDeployStage
      summary: deleteStageInventory
      operationId: deleteStageInventoryUsingDELETE
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - name: hostId
          in: path
          description: hostId
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '204':
          description: No Content
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
  '/cd-cloud-deploy/v1/stages/{id}/jobs':
    get:
      tags:
        - CloudDeployTemplates
      summary: queryDmkJobs
      operationId: queryDmkJobsUsingGET
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - name: page
          in: query
          description: page
          required: true
          type: string
        - name: action
          in: query
          description: action
          required: false
          type: string
        - name: executor
          in: query
          description: executor
          required: false
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v1/stages/{id}/loadbalancer/{name}':
    put:
      tags:
        - CloudDeployStage
      summary: updateLoadBalancer
      operationId: updateLoadBalancerUsingPUT
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - name: name
          in: path
          description: name
          required: true
          type: string
        - in: body
          name: updateLbRequest
          description: updateLbRequest
          required: true
          schema:
            $ref: '#/definitions/UpdateLbRequest'
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '201':
          description: Created
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v1/stages/{id}/loadbalancer/{name}/ports':
    post:
      tags:
        - CloudDeployStage
      summary: addLoadBalancerPort
      operationId: addLoadBalancerPortUsingPOST
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - name: name
          in: path
          description: name
          required: true
          type: string
        - in: body
          name: updateLbRequest
          description: updateLbRequest
          required: true
          schema:
            $ref: '#/definitions/UpdateLbRequest'
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '201':
          description: Created
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v1/stages/{id}/loadbalancer/{name}/ports/{portName}':
    delete:
      tags:
        - CloudDeployStage
      summary: deleteLoadBalancerPort
      operationId: deleteLoadBalancerPortUsingDELETE
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - name: name
          in: path
          description: loadbalancerName
          required: true
          type: string
        - name: portName
          in: path
          description: portName
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '204':
          description: No Content
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
  '/cd-cloud-deploy/v1/stages/{id}/loadbalancers':
    get:
      tags:
        - CloudDeployStage
      summary: queryStageLoadBalancers
      operationId: queryStageLoadBalancersUsingGET
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v1/stages/{id}/logs':
    get:
      tags:
        - CloudDeployLog
      summary: queryStageLog
      operationId: queryStageLogUsingGET
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - name: executionId
          in: query
          description: executionId
          required: false
          type: string
        - name: instanceId
          in: query
          description: instanceId
          required: false
          type: string
        - name: ip
          in: query
          description: prometheus ip
          required: false
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v1/stages/{id}/replicas':
    get:
      tags:
        - CloudDeployStage
      summary: queryInstanceCount
      operationId: queryInstanceCountUsingGET
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v1/stages/{id}/template/{templateName}':
    get:
      tags:
        - CloudDeployStage
      summary: queryStageTemplate
      operationId: queryStageTemplateUsingGET
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - name: templateName
          in: path
          description: templateName
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v1/stages/{id}/templates/{templateId}/instances':
    delete:
      tags:
        - CloudDeployStage
      summary: releaseStageInstances
      operationId: releaseStageInstancesUsingDELETE
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - name: templateId
          in: path
          description: templateId
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '204':
          description: No Content
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
  '/cd-cloud-deploy/v1/stages/{id}/users':
    get:
      tags:
        - CloudDeployTemplates
      summary: queryUsers
      operationId: queryUsersUsingGET
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v1/stages/{id}/versions':
    put:
      tags:
        - CloudDeployStage
      summary: updateServiceVersion
      operationId: updateServiceVersionUsingPUT
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - in: body
          name: updateServicesVersion
          description: updateServicesVersion
          required: true
          schema:
            $ref: '#/definitions/UpdateServicesVersion'
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '201':
          description: Created
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v2/stages/{id}/relations':
    get:
      tags:
        - CloudDeployStageV2
      summary: queryRelations
      operationId: queryRelationsUsingGET
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: group ids
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '201':
          description: Created
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
    post:
      tags:
        - CloudDeployStageV2
      summary: addRelation
      operationId: addRelationUsingPOST
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - name: addRelationRequestBody
          in: body
          description: addRelationRequestBody
          required: true
          schema:
            $ref: '#/definitions/Relation'
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: group ids
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '201':
          description: Created
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
    put:
      tags:
        - CloudDeployStageV2
      summary: modifyRelation
      operationId: modifyRelationUsingPUT
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - name: relationId
          in: query
          description: relationId
          required: true
          type: string
        - name: modifyRelationRequestBody
          in: body
          description: modifyRelationRequestBody
          required: true
          schema:
            $ref: '#/definitions/Relation'
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: group ids
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '201':
          description: Created
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
    delete:
      tags:
        - CloudDeployStageV2
      summary: deleteRelation
      operationId: deleteRelationUsingDELETE
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - name: relationId
          in: query
          description: relationId
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: group ids
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '201':
          description: Created
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found

  '/cd-cloud-deploy/v2/stages/{id}/packages':
    get:
      tags:
        - CloudDeployStageV2
      summary: queryPackages
      operationId: queryPackagesUsingGET
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: id
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: group ids
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '201':
          description: Created
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
    put:
      tags:
        - CloudDeployStageV2
      summary: updatePackages
      operationId: updatePackagesUsingPUT
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: stageId
          required: true
          type: string
        - in: body
          name: updatePackages
          description: updatePackages
          required: true
          schema:
            $ref: '#/definitions/UpdatePackagesBody'
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: group ids
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '201':
          description: Created
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  /cd-cloud-deploy/v1/statistics:
    get:
      tags:
        - CloudDeployTemplates
      summary: statistics
      operationId: statisticsUsingGET
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v1/driver/{system}/envs':
    get:
      tags:
        - CloudDeployTemplates
      summary: driverEnvs
      operationId: queryDriverEnvs
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
        - name: system
          in: path
          description: system
          required: true
          type: string
        - name: offering
          in: query
          description: offering
          required: true
          type: string
        - name: dfEnvironment
          in: query
          description: dfEnvironment
          required: false
          type: string
        - name: region
          in: query
          description: region
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  /cd-cloud-deploy/v1/solutions:
    get:
      tags:
        - CloudDeployTemplates
      summary: dfSolutions
      operationId: querySolutions
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
        - name: creator
          in: query
          description: creator
          required: true
          type: string
        - name: offering
          in: query
          description: offering
          required: true
          type: string
        - name: dfEnvironment
          in: query
          description: dfEnvironment
          required: true
          type: string
        - name: solution
          in: query
          description: solution
          required: false
          type: string
        - name: region
          in: query
          description: region
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  /cd-cloud-deploy/v1/stacks:
    get:
      tags:
        - CloudDeployTemplates
      summary: queryAosStacks
      operationId: queryAosStacksUsingGET
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: system
          in: query
          description: system
          required: true
          type: string
        - name: region
          in: query
          description: region
          required: false
          type: string
        - name: domain
          in: query
          description: domainName
          required: true
          type: string
        - name: project
          in: query
          description: projectName
          required: true
          type: string
        - name: projectId
          in: query
          description: projectId
          required: false
          type: string
        - name: x-domain-opt
          in: header
          description: opt
          required: false
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-user-owner
          in: header
          description: group id
          required: true
          type: string
        - name: x-user-owner-name
          in: header
          description: group name
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v2/driver/{deploySystem}/region/{region}/platforms':
    get:
      tags:
        - CloudDeployPlatform
      summary: queryDeployPlatfroms
      operationId: queryDeployPlatfromsUsingGET
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: deploySystem
          in: path
          description: deploy system
          required: true
          type: string
        - name: region
          in: path
          description: region
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: group ids
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  /cd-cloud-deploy/v2/systems:
    get:
      tags:
        - CloudDeploySystems
      summary: querySystems
      operationId: querySystemsUsingGet
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: deploySystem
          in: query
          description: deploySystem
          required: true
          type: string
        - name: region
          in: query
          description: region
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: true
          type: string
        - name: x-user
          in: header
          description: user
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v2/systems/{id}/components':
    get:
      tags:
        - CloudDeploySystems
      summary: queryComponents
      operationId: queryComponentsUsingGet
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: systemId
          required: true
          type: string
        - name: deploySystem
          in: query
          description: deploySystem
          required: true
          type: string
        - name: region
          in: query
          description: region
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v2/systems/{id}/cloudtree':
    get:
      tags:
        - CloudDeploySystems
      summary: queryCloudTree
      operationId: queryCloudTreeUsingGet
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: systemId
          required: true
          type: string
        - name: deploySystem
          in: query
          description: deploySystem
          required: true
          type: string
        - name: region
          in: query
          description: region
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v2/systems/{id}/components/{componentName}/deployconfigs':
    get:
      tags:
        - CloudDeploySystems
      summary: queryComponentConfigs
      operationId: queryComponentConfigsUsingGet
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: systemId
          required: true
          type: string
        - name: componentName
          in: path
          description: componentName
          required: true
          type: string
        - name: componentRegion
          in: query
          description: componentRegion
          required: true
          type: string
        - name: deploySystem
          in: query
          description: deploySystem
          required: true
          type: string
        - name: region
          in: query
          description: region
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: true
          type: string
        - name: x-user
          in: header
          description: user
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v2/systems/{id}/deployconfigs/{configId}':
    get:
      tags:
        - CloudDeploySystems
      summary: queryComponentConfigDetail
      operationId: queryComponentConfigDetailUsingGet
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: systemId
          required: true
          type: string
        - name: configId
          in: path
          description: configId
          required: true
          type: string
        - name: deploySystem
          in: query
          description: deploySystem
          required: true
          type: string
        - name: region
          in: query
          description: region
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: true
          type: string
        - name: x-user
          in: header
          description: user
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
    put:
      tags:
        - CloudDeploySystems
      summary: updateComponentConfigDetail
      operationId: updateComponentConfigDetailUsingPUT
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: systemId
          required: true
          type: string
        - name: configId
          in: path
          description: configId
          required: true
          type: string
        - name: deploySystem
          in: query
          description: deploySystem
          required: true
          type: string
        - name: region
          in: query
          description: region
          required: true
          type: string
        - in: body
          name: updateInputs
          description: updateInputs
          required: true
          schema:
            $ref: '#/definitions/DeployInputsRequestBody'
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: true
          type: string
        - name: x-user
          in: header
          description: user
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v2/systems/{id}/deployconfigs':
    post:
      tags:
        - CloudDeploySystems
      summary: addComponentConfigDetail
      operationId: addComponentConfigDetailUsingPOST
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: systemId
          required: true
          type: string
        - name: deploySystem
          in: query
          description: deploySystem
          required: true
          type: string
        - name: region
          in: query
          description: region
          required: true
          type: string
        - in: body
          name: addInputs
          description: addInputs
          required: true
          schema:
            $ref: '#/definitions/DeployInputsRequestBody'
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: true
          type: string
        - name: x-user
          in: header
          description: user
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v2/systems/{id}/components/{componentName}/onlineConfig':
    get:
      tags:
        - CloudDeploySystems
      summary: queryComponentOnlineConfig
      operationId: queryComponentOnlineConfigUsingGet
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: systemId
          required: true
          type: string
        - name: componentName
          in: path
          description: componentName
          required: true
          type: string
        - name: componentRegion
          in: query
          description: componentRegion
          required: true
          type: string
        - name: tag
          in: query
          description: tag
          required: true
          type: string
        - name: deploySystem
          in: query
          description: deploySystem
          required: true
          type: string
        - name: region
          in: query
          description: region
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: true
          type: string
        - name: x-user
          in: header
          description: user
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-deploy/v2/systems/{id}/components/{componentName}/deployMachines':
    get:
      tags:
        - CloudDeploySystems
      summary: queryComponentMachines
      operationId: queryComponentMachinesUsingGet
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: systemId
          required: true
          type: string
        - name: componentName
          in: path
          description: componentName
          required: true
          type: string
        - name: componentRegion
          in: query
          description: componentRegion
          required: true
          type: string
        - name: deploySystem
          in: query
          description: deploySystem
          required: true
          type: string
        - name: region
          in: query
          description: region
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: true
          type: string
        - name: x-user
          in: header
          description: user
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  /cd-cloud-deploy/v3/stages/{id}/deploy-params:
    get:
      tags:
        - CloudDeployStageV3
      summary: getDeployParams
      operationId: getDeployParams
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: stageId
          required: true
          type: string
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
    put:
      tags:
        - CloudDeployStageV3
      summary: updateDeployParams
      operationId: updateDeployParams
      consumes:
        - application/json;charset=UTF-8
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: id
          in: path
          description: stageId
          required: true
          type: string
        - name: deployParamsUpdateBody
          in: body
          description: deploy params update body
          required: true
          schema:
            $ref: '#/definitions/DeployParamsUpdateBody'
        - name: x-auth-token
          in: header
          description: token
          required: true
          type: string
        - name: x-auth-groups
          in: header
          description: groups
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/CommonResponse'
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
        '404':
          description: Not Found
  '/cd-cloud-msg/v1/events/topics/{topic}':
    delete:
      tags:
        - message-controller
      summary: deleteTopic
      operationId: deleteTopicUsingDELETE
      consumes:
        - application/json
      produces:
        - application/json;charset=UTF-8
      parameters:
        - name: topic
          in: path
          description: topic
          required: true
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/Response'
        '204':
          description: No Content
        '401':
          description: Unauthorized
        '403':
          description: Forbidden
  '/PipelineService/v2/pipeline/start':
    post:
      tags:
        - pipelineTm_V2
      summary: 流水线数据启动Post接口
      operationId: startV2UsingPOST_1
      consumes:
        - application/json
      produces:
        - '*/*'
      parameters:
        - in: body
          name: message
          description: message
          required: true
          schema:
            type: string
      responses:
        '200':
          description: OK
          schema:
            type: string
  '/v2/pipelinecache/pipelineDetail':
    get:
      tags:
        - pipelineTm_V2
      summary: 根据流水线名字获取流水线最新详情
      description: |
        根据流水线名字获取流水线最新详情
      operationId: getPipelineDetailV2UsingGET
      consumes:
        - application/json
      produces:
        - application/json
      parameters:
        - name: x-user-name
          in: header
          description: x-user-name
          required: false
          type: string
        - name: pipelineId
          in: query
          description: pipelineId
          required: true
          type: string
        - name: jobId
          in: query
          description: jobId
          required: false
          type: string
        - name: jobName
          in: query
          description: jobName
          required: false
          type: string
        - name: versionId
          in: query
          description: versionId
          required: false
          type: string
      responses:
        '200':
          description: OK
          schema:
            $ref: '#/definitions/GetResponse'
definitions:
  DeployParamsUpdateBody:
    properties:
      data:
        type: object
  EnvRequestBody:
    properties:
      alias:
        type: string
      deploySystem:
        type: string
      description:
        type: string
      from:
        type: string
      name:
        type: string
      serviceName:
        type: string
      serviceType:
        type: string
      services:
        type: array
        items:
          $ref: '#/definitions/Multiservice'
      stages:
        type: array
        items:
          $ref: '#/definitions/StageRequestBody'
  XEnvRequestBody:
    properties:
      alias:
        type: string
      deploySystem:
        type: string
      description:
        type: string
      from:
        type: string
      name:
        type: string
      serviceId:
        type: string
      serviceName:
        type: string
      serviceType:
        type: string
      cdProjectId:
        type: string
      workspaceId:
        type: string
      services:
        type: array
        items:
          $ref: '#/definitions/Multiservice'
      stages:
        type: array
        items:
          $ref: '#/definitions/StageRequestBody'
  AnsibleHostGroupRequestBody:
    properties:
      description:
        type: string
      groupName:
        type: string
  CorenetTemplate:
    properties:
      instanceNum:
        type: integer
        format: int32
      templateName:
        type: string
  UpdateTemplateBody:
    properties:
      instanceNum:
        type: integer
        format: int32
  DeployInputsRequestBody:
    properties:
      inputs:
        type: array
        items:
          $ref: '#/definitions/SingleInput'
      packages:
        type: array
        items:
          type: object
          additionalProperties:
            type: string
  DeployParametersRequestBody:
    properties:
      inputs:
        type: array
        items:
          $ref: '#/definitions/SingleInput'
      parameter:
        $ref: '#/definitions/UpdateParameter'
  DeployParametersAddRequestBody:
    properties:
      parameter:
        $ref: '#/definitions/AddParameter'
  UpdateServicesVersion:
    properties:
      versions:
        type: array
        items:
          $ref: '#/definitions/ServicesVersion'
  UpdateServiceIdsVersion:
    properties:
      versions:
        type: array
        items:
          $ref: '#/definitions/ServiceIdsVersion'
  Multiservice:
    properties:
      name:
        type: string
      version:
        type: string
  EnvExecutionBody:
    properties:
      parameters:
        type: object
      versions:
        type: array
        items:
          $ref: '#/definitions/ServiceIdsVersion'       
      workflow:
        type: string
  StageRequestBody:
    properties:
      driver:
        type: object
      message:
        type: string
      name:
        type: string
      region:
        type: string
  ExecutionCallbackRequestBody:
    properties:
      record:
        type: object
      outputs:
        type: array
        items:
          type: string
  AutoscalingRequestBody:
    properties:
      maxReplicas:
        type: string
      minReplicas:
        type: string
      targetCPUPercent:
        type: string
  UpdateStageBody:
    properties:
      driver:
        type: object
      region:
        type: string
  UpdateLbRequest:
    properties:
      nodePort:
        type: string
      port:
        type: string
      targetPort:
        type: string
      name:
        type: string
      protocol:
        type: string
  AddHostsRequestBody:
    properties:
      hosts:
        type: array
        items:
          type: object
          additionalProperties:
            type: string
  UpdatePackagesBody:
    properties:
      packagesInfo:
        type: array
        items:
          $ref: '#/definitions/PackageInfo'
  PackageInfo:
    properties:
      serviceName:
        type: string
      serviceVersion:
        type: string
      serviceId:
        type: string
      packageName:
        type: string
      packageUrl:
        type: string
      md5:
        type: string
      metadataUrl:
        type: string
      sha256:
        type: string
  SingleInput:
    properties:
      key:
        type: string
      value:
        type: object
  AddParameter:
    properties:
      key:
        type: string
      value:
        type: string
      dataType:
        type: string
  UpdateParameter:
    properties:
      id:
        type: string
      key:
        type: string
      value:
        type: string
      dataType:
        type: string
  UpdateEnvBodyV2:
    properties:
      alias:
        type: string
      creator:
        type: string
      description:
        type: string
      groupId:
        type: string
      serviceName:
        type: string
      serviceId:
        type: string
  CommonResponse:
    properties:
      data:
        type: object
      message:
        type: string
      statusCode:
        type: string
  ServicesVersion:
    properties:
      serviceName:
        type: string
      serviceVersion:
        type: string
  ServiceIdsVersion:
    properties:
      serviceId:
        type: string
      serviceName:
        type: string
      serviceVersion:
        type: string
      ftpUrl:
        type: string
  ServiceVersionsRequest:
    properties:
      services:
        type: array
        items:
          type: string
      stage:
        type: string
      filterId:
        type: string
  RegistryBody:
    properties:
      driver:
        type: string
      region:
        type: string
      url:
        type: string
  AddResourceRequestBody:
    properties:
      envId:
        type: string
      name:
        type: string
      region:
        type: string
      az:
        type: string
  Relation:
    properties:
      serviceName:
        type: string
      inputKey:
        type: string
      packageType:
        type: string
  updateStageTemplatePropertiesBody:
    properties:
      properties:
        type: object
  updateTemplatesBody:
    properties:
      templates:
        type: array
        items:
          $ref: '#/definitions/CorenetTemplate'
  Message:
    properties:
      operation:
        type: string
      favoriteId:
        type: string
      favoriter:
        type: string
      serviceId:
        type: string
  FavoriteTopic:
    properties:
      topic:
        type: string
      eventId:
        type: string
      createTime:
        type: string
      message:
        $ref: '#/definitions/Message'
  ServiceTopic:
    properties:
      topic:
        type: string
      eventId:
        type: string
      createTime:
        type: string
      message:
        type: object
        additionalProperties:
          type: string
  TemplateRequestBody:
    properties:
      name:
        type: string
      template:
        type: string
      type:
        type: string
      deploySystem:
        type: string
  ModifyTemplateBody:
    properties:
      template:
        type: string
  CopyTemplateBody:
    properties:
      name:
        type: string
  UpdateEnvProductInfoBody:
    properties:
      workspaceId:
        type: string
      groupId:
        type: string
  Params:
    properties:
      deployParameters:
        type: object
  TaskPackageBody:
    properties:
      serviceName:
        type: string
      serviceVersion:
        type: string
      packageUrl:
        type: string
      metadataUrl:
        type: string
      ftpUrl:
        type: string
  TaskHostBody:
    properties:
      hostname:
        type: string
      hostIp:
        type: string
      user:
        type: string
      pwd:
        type: string
      port:
        type: string
  CreateTaskBody:
    properties:
      name:
        type: string
      deploySystem:
        type: string
      region:
        type: string
      operation:
        type: string
      config:
        type: object
      packages:
        type: array
        items:
          $ref: '#/definitions/TaskPackageBody'
      parameters:
        $ref: '#/definitions/Params'
      hosts:
        type: array
        items:
          $ref: '#/definitions/TaskHostBody'
  CallBackHostBody:
    properties:
      hostIp:
        type: string
      status:
        type: string
  CallBackTaskStatusBody:
    properties:
      startTime:
        type: string
      endTime:
        type: string
      step:
        type: string
      status:
        type: string
      message:
        type: string
  CallBackTaskHostsBody:
    properties:
      hosts:
        type: array
        items:
          $ref: '#/definitions/CallBackHostBody'
  BasicTemplateBody:
    properties:
      template:
        type: string
      deploySystem:
        type: string
  Response:
    type: object
    properties:
      status:
        type: string
        enum:
          - OK
          - ERROR
  DeployRuleRequestBody:
    properties:
      deployRuleModel:
        type: string
      deployBatch:
        type: string
  ConfigMapBody:
    properties:
      key:
        type: string
      value:
        type: string
      type:
        type: string
  GetResponse:
    type: object
    required:
      - result
    properties:
      result:
        type: string
      message:
        type: string
      entity:
        type: object
  LoadbalancerBody:
    properties:
      domain:
        type: string
      type:
        type: string
  ListenerBody:
    properties:
      name:
        type: string
      path:
        type: string
      port:
        type: string
      targetPort:
        type: string
  ListenerModifyBody:
    properties:
      path:
        type: string
      port:
        type: string
      targetPort:
        type: string
  CopyBody:
    properties:
      serviceId:
        type: string
      name:
        type: string
      stages:
        type: array
        items:
          type: string
  XStageRequestBody:
    allOf:
    - $ref: '#/definitions/StageRequestBody'
    - type: object
      properties: 
        id:
          description: stage id
          type: string
  XDockerEnvRequestBody:
    properties:
      alias:
        type: string
      deploySystem:
        type: string
      description:
        type: string
      from:
        type: string
      name:
        type: string
      serviceId:
        type: string
      serviceName:
        type: string
      serviceType:
        type: string
      cdProjectId:
        type: string
      workspaceId:
        type: string
      services:
        type: array
        items:
          $ref: '#/definitions/Multiservice'
      envId:
        description: env id
        type: string
      stages:
        type: array
        items:
          $ref: '#/definitions/XStageRequestBody'